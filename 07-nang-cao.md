# 7. NÂNG CAO — MESH VPN, NAT TRAVERSAL, MTU, TROUBLESHOOTING

> Dành cho ai đã làm được basic và muốn: nối nhiều máy tự do (mesh), vượt qua CGNAT, tối ưu tốc độ, và biết cách "bắt bệnh" mạng.

## 7.1 Mesh VPN — Tailscale / Headscale (Zero-config)
- **Tailscale** = WireGuard nhưng được "che" bởi control plane tự động: bạn chỉ login, nó tự trao đổi khoá, tự tìm đường (P2P) qua **NAT traversal**.
- **MagicDNS**: gọi máy theo tên `laptop.tailnet.ts.net` thay vì nhớ IP.
- **Headscale** = bản tự host của control plane (open source) → không phụ thuộc cloud Tailscale.
```bash
# Client
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
- **Funnel**: expose 1 dịch vụ ra public (chỉ port 443/8443/10000, TLS) — lai giữa VPN và reverse tunnel.
- Khi nào dùng: đội dev nhiều máy, bị CGNAT, lười cấu hình WireGuard thủ công.

> ⚠️ **SAI LẦM:** "Tailscale chậm vì đi qua server họ." → Mặc định Tailscale cố gắng P2P (trực tiếp). Chỉ khi bị tường lửa chặn cứng mới qua **DERP relay** (chậm hơn). Xem `tailscale status` để biết có đang P2P hay relay.

## 7.2 NAT Traversal (vượt NAT/CGNAT)
- Vấn đề: 2 máy sau NAT không thể bắt tay trực tiếp (không biết IP công cộng của nhau, và CGNAT thì không có).
- Giải pháp:
  - **STUN**: hỏi "IP public của tôi là gì" → giúp 2 bên biết địa chỉ để tự kết nối (P2P).
  - **TURN/DERP**: relay trung gian khi P2P bất khả thi (tốn băng thông).
  - **UPnP / NAT-PMP**: tự mở port trên router (nếu router cho phép).
- WireGuard thuần túy **không** tự làm traversal → cần 1 bên có public IP, hoặc dùng Tailscale.

## 7.3 MTU & MSS (nguyên nhân số 1 gây "kết nối được nhưng web lởm/chậm")
- **MTU** = kích thước frame lớn nhất (Ethernet = 1500). WireGuard thêm header ~80 byte → tunnel MTU nên là **1420** (hoặc thấp hơn nếu qua IPv6/VPN lồng nhau).
- Nếu MTU quá lớn: gói bị phân mảnh (fragment) hoặc bị drop → triệu chứng "ping được, mở web rớt giữa chừng".
- **Fix:** set `MTU = 1420` trong `[Interface]`, hoặc clamp MSS:
```bash
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

## 7.4 Split Tunnel vs Full Tunnel
- **Full tunnel** (`AllowedIPs = 0.0.0.0/0`): mọi traffic qua VPN. Riêng tư tối đa, nhưng chậm + tốn băng thông server.
- **Split tunnel** (`AllowedIPs = 10.0.0.0/24, 192.168.1.0/24`): chỉ dải nội bộ qua VPN, web thường đi trực tiếp. Nhanh, tiết kiệm.
> Chọn theo nhu cầu: muốn ẩn danh → full; chỉ cần vào LAN → split.

## 7.5 Monitoring & Logging
```bash
sudo wg                    # trạng thái handshake, transfer
ip -s link show wg0        # thống kê interface
tcpdump -i wg0 -n          # bắt gói trên tunnel (debug)
iperf3 -c <server_wg_ip>   # đo băng thông qua tunnel
```

## 7.6 Quy trình troubleshooting chuẩn (từ dưới lên)
1. **Connectivity lớp mạng:** `ping` public IP server từ client (có mạng không?).
2. **Port mở chưa:** `ss -lunp | grep 51820` trên server; `sudo ufw status`.
3. **Handshake:** `sudo wg` → có "latest handshake"? Nếu không → firewall / sai endpoint / sai key.
4. **Routing:** sau handshake, `ping 10.0.0.1` (IP trong VPN). Được → tunnel OK.
5. **Internet qua VPN:** `curl ifconfig.me` từ client → ra IP của server chưa? Chưa → thiếu MASQUERADE/IP forward.
6. **DNS:** `dig example.com` → dùng DNS nào? Lọt → chưa set DNS qua tunnel.
7. **Tốc độ/web lởm:** chỉnh MTU (7.3).

## 7.7 Bảo mật nâng cao
- **Rotate key định kỳ:** `wg genkey` mới, cập nhật cả 2 peer.
- **Fail2ban** cho SSH (đổi port SSH khỏi 22).
- **Kill switch** (đã ở phần 4.9).
- **Audit:** WireGuard mã nguồn nhỏ → dễ review; cập nhật kernel & package.
- **Zero-trust:** mỗi service có auth riêng, không chỉ dựa vào "đã vào VPN".

> ✅ Bạn đã có đủ kỹ năng tự vận hành VPN/Tunnel từ cơ bản đến nâng cao. Bước tiếp theo: đóng gói thành sản phẩm — **`08-tool-khoi-nghiep.md`**.
