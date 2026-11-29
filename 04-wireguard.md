# 4. WIREGUARD — THỰC HÀNH A→Z

> WireGuard là VPN hiện đại, được khuyên dùng làm "công cụ chính" vì: mã nguồn ~4000 dòng (dễ audit), nhanh, tiêu thụ ít pin (tốt cho mobile), cấu hình cực gọn. Đã đối chiếu chuẩn 2025–2026: **UDP 51820**, **không hỗ trợ TCP** (do vấn đề TCP-over-TCP), client sau NAT cần `PersistentKeepalive = 25`.

## 4.1 Nguyên lý hoạt động (tinh gọn)
- Mỗi peer có 1 cặp khoá (private/public). Cấu hình chỉ liệt kê: địa chỉ trong VPN, khoá công khai của đối tác, và (với client) endpoint + AllowedIPs.
- **Không có "server/client" cứng nhắc**: mọi node là peer. Ta gọi 1 bên là "server" chỉ vì nó lắng nghe cổng và cấp IP.
- **AllowedIPs làm 2 việc cùng lúc:**
  1. Quyết định gói nào được **route qua tunnel** (phía gửi).
  2. Quyết định địa chỉ nguồn nào được **chấp nhận** từ peer đó (phía nhận).
- Mã hoá: Curve25519 (khoá) + ChaCha20-Poly1305 (mã) + BLAKE2s (băm) + Noise handshake.

## 4.2 Chuẩn bị
- 1 VPS/Server có public IP (hoặc máy ở nhà có public IP, không CGNAT). OS: Ubuntu/Debian.
- Cài: `sudo apt update && sudo apt install wireguard`
- Bật IP forwarding trên server:
```bash
echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## 4.3 Tạo khoá
```bash
# Trên server
wg genkey | tee server_privatekey | wg pubkey > server_publickey
# Trên client (có thể gen trên server rồi copy)
wg genkey | tee client_privatekey | wg pubkey > client_publickey
```

## 4.4 Cấu hình Server (`/etc/wireguard/wg0.conf`)
```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <dán server_privatekey vào đây>
# NAT để client đi Internet qua server (chỉ cần nếu muốn client ra web)
PostUp   = iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]  # client
PublicKey = <public key của client>
AllowedIPs = 10.0.0.2/32
# PersistentKeepalive chỉ cần ở phía sau NAT; server thường không cần
```
> ⚠️ Đổi `eth0` thành interface ra Internet thật (dùng `ip a` xem, có thể là `ens3`, `eth0`).

## 4.5 Cấu hình Client (`wg0.conf` trên máy trạm)
```ini
[Interface]
Address = 10.0.0.2/24
PrivateKey = <client_privatekey>
DNS = 1.1.1.1   # đẩy DNS qua tunnel, tránh DNS leak

[Peer]  # server
PublicKey = <public key của server>
Endpoint = <PUBLIC_IP_SERVER>:51820
AllowedIPs = 0.0.0.0/0, ::/0   # toàn bộ traffic qua tunnel
PersistentKeepalive = 25        # BẮT BUỘC nếu client sau NAT/di động
```
> ⚠️ **SAI LẦM 1:** Quên `PersistentKeepalive = 25` ở client sau NAT → tunnel "chết lặng" sau ~1 phút, chỉ kết nối lại khi có gói gửi đi.
> ⚠️ **SAI LẦM 2:** `AllowedIPs = 0.0.0.0/0` mà không set `DNS` → lọt DNS (DNS query đi thẳng qua ISP).
> ⚠️ **SAI LẦM 3:** Mở port TCP 51820 trên router → WireGuard là UDP, mở TCP vô dụng, handshake không bao giờ xong.

## 4.6 Khởi chạy
```bash
# Server
sudo wg-quick up wg0
sudo systemctl enable wg-quick@wg0   # tự bật sau reboot

# Client (Linux)
sudo wg-quick up wg0
# Client (Windows/macOS/Android/iOS): dùng app WireGuard, quét QR / import file .conf

# Kiểm tra handshake
sudo wg          # xem "latest handshake", "transfer" tăng lên = OK
sudo wg show     # tương đương
```

## 4.7 Mở cổng trên router (nếu server ở nhà)
- Forward **UDP 51820** → IP nội bộ của server (đặt IP tĩnh / reserved DHCP).
- Mở firewall: `sudo ufw allow 51820/udp`.
- Kiểm tra listener: `ss -lunp | grep 51820`.

## 4.8 Site-to-Site (nối 2 mạng văn phòng) — nâng cao thiết yếu
Giả sử:
- Site A: mạng `192.168.1.0/24`, gateway A có WG `10.0.0.1`.
- Site B: mạng `192.168.2.0/24`, gateway B có WG `10.0.0.2`.

Peer của A trỏ đến B:
```ini
# Trên gateway A
[Peer]  # gateway B
PublicKey = <B_pub>
Endpoint = <PUBLIC_IP_B>:51820
AllowedIPs = 10.0.0.2/32, 192.168.2.0/24   # cho phép cả dải B qua tunnel
```
Và ngược lại gateway B khai báo dải A. Thêm static route nếu cần để máy trong LAN biết đường qua WG. Giờ máy `192.168.1.10` ping được `192.168.2.10`.

## 4.9 Kill switch (cắt mạng nếu tunnel rớt)
Trên client Linux, chặn mọi outbound trừ WG:
```bash
# Chỉ cho phép traffic ra qua wg0, và SSH/51820 để thiết lập
sudo iptables -I OUTPUT ! -o wg0 -m mark ! --mark $(wg show wg0 fwmark) -j DROP
```
(Thực tế dùng `wg-quick` + `Table = off` kết hợp rule; hoặc đơn giản nhất: script kill-switch bằng nftables.)

## 4.10 Thủ thuật & troubleshooting
| Triệu chứng | Nguyên nhân thường gặp | Xử lý |
|-------------|------------------------|-------|
| Không handshake | Firewall chặn UDP 51820 / sai Endpoint / sai public key | `ss -lunp` trên server; check key; check IP public |
| Handshake OK nhưng không ping | Thiếu FORWARD / MASQUERADE (gateway) | thêm rule NAT + cho phép forward |
| Chỉ 1 chiều traffic | Thiếu route ngược | thêm AllowedIPs + route phía còn lại |
| DNS lọt | Chưa set DNS qua tunnel | thêm `DNS=` và dùng `0.0.0.0/0` |
| Tốc độ chậm | MTU quá lớn gây phân mảnh | chỉnh MTU (xem phần 7) |

> ✅ WireGuard là nền tảng vững nhất để tự host. Tiếp theo: **`05-openvpn.md`** (khi cần lách tường lửa khắt khe) và **`06-tunnels-thuc-te.md`** (SSH/Cloudflare/ngrok/frp).
