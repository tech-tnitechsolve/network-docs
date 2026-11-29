# 2. QUẢN TRỊ MẠNG CƠ BẢN

> Mục tiêu: Nắm các khối building-block để tự vận hành mạng: định địa chỉ (IP), chia mạng (subnet), NAT, định tuyến (routing), tên miền (DNS), cấp phát (DHCP), và tường lửa (firewall). Đây là "công tắc điện" bạn phải biết trước khi lắp VPN.

## 2.1 Địa chỉ IP (IPv4)
- IPv4 = 32 bit, viết 4 octet (0–255), ví dụ `192.168.1.10`.
- **Public IP:** duy nhất toàn cầu, cấp bởi ISP/RIR. Máy trên Internet định vị nhau qua public IP.
- **Private IP (RFC 1918):** dùng trong mạng nội bộ, KHÔNG định tuyến được ra Internet công cộng.

| Dải private | CIDR | Số IP | Dùng cho |
|-------------|------|-------|----------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | ~16.7M | Doanh nghiệp lớn |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | ~1M | Doanh nghiệp vừa |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | ~65k | Home/SOHO (router thường 192.168.1.0/24) |

> ⚠️ **SAI LẦM:** "Cứ dùng IP 192.168.1.x là đúng." → Chỉ đúng ở nhà. Khi làm VPN site-to-site, 2 đầu không được trùng dải (nếu công ty A và B đều dùng 192.168.1.0/24 sẽ xung đột). Phải quy hoạch dải riêng (VD: A=10.0.1.0/24, B=10.0.2.0/24).

## 2.2 Subnet & CIDR (cực kỳ quan trọng)
CIDR = `IP/Prefix`, prefix = số bit đầu được cố định làm "mạng".

| CIDR | Netmask | Số host usable | Ghi nhớ |
|------|---------|----------------|---------|
| /24 | 255.255.255.0 | 254 | 1 lớp mạng nhỏ (home) |
| /16 | 255.255.0.0 | 65534 | lớn |
| /30 | 255.255.255.252 | 2 | link point-to-point |
| /32 | 255.255.255.255 | 1 | 1 host duy nhất (thường dùng trong WireGuard) |

**Cách tính nhanh:** số host = 2^(32−prefix) − 2 (trừ địa chỉ mạng và broadcast).
- /24 → 2^8 − 2 = 254 host.

**Subnet mask hoạt động thế nào:** AND giữa IP và mask → ra địa chỉ mạng. Cùng mạng → gửi trực tiếp (L2); khác mạng → gửi qua gateway (router).

```mermaid
flowchart LR
    PC[192.168.1.10/24] -->|cùng /24?| Q{Đích cùng mạng?}
    Q -->|Có| L2[Gửi trực tiếp qua Switch, dùng ARP tìm MAC]
    Q -->|Không| GW[192.168.1.1 Gateway/Router]
    GW --> Net[Ra Internet / mạng khác]
```

## 2.3 NAT (Network Address Translation)
- Cho phép nhiều máy private chia sẻ 1 public IP để ra Internet.
- **SNAT/MASQUERADE:** đổi src IP private → public khi ra ngoài (dùng ở router nhà bạn).
- **DNAT (Port Forwarding):** đổi dst IP public:port → internal IP:port (để mở dịch vụ từ ngoài vào, VD mở cổng WireGuard).
- **CGNAT (Carrier-Grade NAT):** ISP dùng chung IP công cộng cho nhiều khách → bạn **không có public IP thực sự**, không thể mở cổng từ ngoài vào. (Gặp khi làm VPN server tại nhà → phải dùng giải pháp như Tailscale/Cloudflare Tunnel).

> ⚠️ **SAI LẦM:** "Mở port trên router là xong." → Nếu ISP dùng CGNAT, mở port vô dụng vì bạn không có public IP. Kiểm tra: so sánh IP hiển thị trên router WAN với IP do whatismyip.com trả về. Khác nhau = CGNAT.

## 2.4 Routing (định tuyến)
- Mỗi máy có **bảng định tuyến (routing table)**: quy tắc "để đến mạng X, đi qua gateway Y, ra interface Z".
- `ip route` (Linux) / `route print` (Windows) để xem.
- **Default gateway (0.0.0.0/0):** "đường mặc định" ra Internet.
- Router đọc dst IP, đối chiếu bảng, chuyển tiếp (forward) gói tin.
- Động (OSPF, BGP) vs Tĩnh (static route). Làm VPN bạn chủ yếu dùng **static route** và `AllowedIPs` (WireGuard).

## 2.5 DNS (Domain Name System)
- Dịch tên miền → IP (và ngược lại). Con người nhớ `google.com`, máy cần `142.250.x.x`.
- DNS resolver: `8.8.8.8` (Google), `1.1.1.1` (Cloudflare), `9.9.9.9` (Quad9 bảo mật).
- **DoH/DoT:** DNS qua HTTPS/TLS để chống nghe lén (quan trọng khi làm VPN an toàn).
- Khi VPN bị lọt DNS (DNS leak): truy vấn DNS vẫn đi qua ISP thay vì tunnel → lộ lịch sử duyệt web dù IP đã qua VPN.

> ⚠️ **SAI LẦM:** "Có VPN là ẩn được mọi thứ." → Nếu cấu hình DNS không qua tunnel (DNS leak), ISP vẫn thấy bạn truy cập site nào (dù không thấy nội dung). Phải đẩy DNS qua tunnel.

## 2.6 DHCP
- Tự động cấp IP, subnet mask, gateway, DNS cho thiết bị khi kết nối.
- Giúp bạn không phải gán IP thủ công. Khi làm VPN server, thường **tắt DHCP trên dải VPN** và gán tĩnh để tránh trùng.

## 2.7 Firewall (tường lửa) — then chốt bảo mật
Nguyên tắc: **default-deny** (mặc định chặn, chỉ mở what cần).

**Linux:**
- `iptables` (cũ) / `nftables` (mới, chuẩn).
- `ufw` (Uncomplicated Firewall) = lớp vỏ đơn giản hóa iptables, dễ dùng cho người mới.

```bash
# Ví dụ UFW cơ bản trên VPN server
sudo ufw default deny incoming   # chặn mọi thứ vào
sudo ufw default allow outgoing  # cho phép ra
sudo ufw allow 22/tcp            # SSH (nên đổi port khác 22)
sudo ufw allow 51820/udp         # WireGuard
sudo ufw enable
```

**Stateful vs Stateless:**
- Stateless: chỉ xem từng gói (cổng nguồn/đích).
- Stateful: nhớ "trạng thái" kết nối (ESTABLISHED,RELATED) → cho phép gói trả lời của 1 kết nối đã mở đi qua.

## 2.8 Các lệnh thực chiến (Linux)
```bash
ip a                      # xem IP các interface
ip route                  # xem bảng định tuyến
ping 1.1.1.1              # kiểm tra lớp mạng (ICMP)
traceroute example.com    # xem đường đi qua các hop
ss -tunlp                 # xem port đang lắng nghe (thay netstat)
dig example.com           # truy vấn DNS
curl ifconfig.me          # xem public IP
```

## 2.9 Sơ đồ mạng gia đình điển hình
```
[Internet]
    |
[Modem/ISP] --CGNAT?-- 
    |
[Router WiFi] 192.168.1.1 (gateway, NAT, DHCP)
    |-----------+-----------+-----------+
  PC(.10)    Laptop(.11)   NAS(.20)   Server VPN(.50)
```
- Server VPN cần **IP tĩnh nội bộ** (reserved DHCP) + **port forward UDP 51820** từ router → server.

> ✅ Đến đây bạn đã có đủ nền tảng. Tiếp theo: **`03-vpn-tunnel-tong-quan.md`** — phân biệt VPN/Tunnel và chọn công cụ.
