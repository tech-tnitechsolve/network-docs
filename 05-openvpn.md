# 5. OPENVPN — KHI CẦN LÁCH TƯỜNG LỬA KHẮT KHE

> OpenVPN là VPN "lão làng", dựa trên SSL/TLS. Ưu điểm lớn nhất: **có thể chạy trên TCP 443** (cổng HTTPS) để trộn lẫn vào web bình thường, qua được mạng khách sạn/công ty chặn UDP. Nhược điểm: cấu hình phức tạp hơn WireGuard, chậm hơn chút.

## 5.1 Khi nào dùng OpenVPN thay WireGuard?
- Mạng mà bạn bắt buộc phải dùng (chặn UDP, chỉ cho TCP 443).
- Cần PKI linh hoạt (cấp/revoke user bằng certificate).
- Thiết bị cũ không chạy được WireGuard.
→ Còn lại, WireGuard thường là chọn tốt hơn.

## 5.2 Hai chế độ tunnel
| Chế độ | Mô tả | Dùng khi |
|--------|-------|----------|
| **tun** | Layer 3 (IP) — tunnel qua router | Đa số trường hợp (như WireGuard) |
| **tap** | Layer 2 (Ethernet) — bridge LAN | Cần broadcast, không gian IP chung lớp 2 |

## 5.3 Nguyên lý: PKI (Public Key Infrastructure)
OpenVPN xác thực bằng **certificate** (giống HTTPS):
- **CA (Certificate Authority):** root tự ký, cấp cert cho server & client.
- Server có cert riêng; mỗi client có cert riêng → dễ **revoke** (thu hồi) 1 user mà không ảnh hưởng others.
- Có thể thêm username/password (mTLS + auth).

## 5.4 Cài đặt nhanh bằng `easy-rsa` (chuẩn)
```bash
# Server
sudo apt install openvpn easy-rsa
make-cadir ~/openvpn-ca && cd ~/openvpn-ca
./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa build-server-full server nopass
./easyrsa build-client-full client1 nopass
./easyrsa gen-dh

# Copy file cần thiết vào /etc/openvpn/server/
sudo cp pki/ca.crt pki/issued/server.crt pki/private/server.key pki/dh.pem /etc/openvpn/server/
```

## 5.5 Cấu hình Server (`/etc/openvpn/server.conf`)
```ini
port 1194
proto udp                 # đổi thành "proto tcp" + "port 443" để lách tường lửa
dev tun
ca ca.crt
cert server.crt
key server.key
dh dh.pem
server 10.8.0.0 255.255.255.0
ifconfig-pool-persist ipp.txt
push "redirect-gateway def1 bypass-dhcp"   # đẩy toàn bộ traffic qua VPN
push "dhcp-option DNS 1.1.1.1"             # DNS qua tunnel (tránh leak)
keepalive 10 120
cipher AES-256-GCM
auth SHA256
persist-key
persist-tun
status /var/log/openvpn-status.log
verb 3
```
> Bật IP forward + NAT như WireGuard: `echo 1 > /proc/sys/net/ipv4/ip_forward` và MASQUERADE trên interface ra Internet.

## 5.6 Cấu hình Client (`client1.ovpn`)
```ini
client
dev tun
proto udp
remote <PUBLIC_IP_SERVER> 1194
resolv-retry infinite
nobind
persist-key
persist-tun
remote-cert-tls server
cipher AES-256-GCM
auth SHA256
<ca>
-----BEGIN CERTIFICATE-----
... (dán ca.crt) ...
</ca>
<cert>
... (dán client1.crt) ...
</cert>
<key>
... (dán client1.key) ...
</key>
```

## 5.7 Khởi chạy & kiểm tra
```bash
sudo systemctl start openvpn@server
sudo systemctl enable openvpn@server
# Client: import file .ovpn vào app OpenVPN / hoặc:
sudo openvpn --config client1.ovpn
# Log: tail -f /var/log/openvpn-status.log
```

## 5.8 So sánh nhanh OpenVPN vs WireGuard (đã đối chiếu)
| Tiêu chí | WireGuard | OpenVPN |
|----------|-----------|---------|
| Port mặc định | UDP 51820 | UDP/TCP 1194 (TCP 443 để lách) |
| TCP mode | ❌ (cố ý không có) | ✅ |
| Tốc độ | Nhanh hơn | Tốt nhưng nặng hơn |
| Cấu hình | Cực gọn (ini) | Phức tạp (PKI) |
| Audit | ~4000 dòng, dễ | Lớn hơn, khó audit |
| Qua tường lửa khắt khe | Kém (UDP hay bị chặn) | Tốt (TCP 443) |

> ⚠️ **SAI LẦM:** "Dùng OpenVPN TCP 443 là ẩn hoàn toàn." → Nó trộn vào traffic HTTPS về *cổng*, nhưng DPI (phân tích sâu) vẫn nhận diện được OpenVPN nếu đối phương có công cụ. Để thực sự "tàng hình" cần thêm lớp như obfsproxy/Shadowsocks/V2Ray (ngoài phạm vi cơ bản).

> ✅ Xong VPN truyền thống. Tiếp theo: **`06-tunnels-thuc-te.md`** — các tunnel thực tế (SSH, Cloudflare, ngrok, frp) dùng để expose dịch vụ & truy cập từ xa.
