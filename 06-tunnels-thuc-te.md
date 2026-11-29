# 6. TUNNEL THỰC TẾ — SSH, CLOUDFLARE, ngrok, frp

> Phần này dành cho 2 nhu cầu: (1) truy cập an toàn 1 dịch vụ nội bộ, (2) **expose** dịch vụ local ra Internet mà không cần public IP / mở cổng. Khác với VPN (vào cả mạng), đây là **reverse tunnel** (chỉ mở 1 cổng/dịch vụ).

## 6.1 SSH Tunnel (có sẵn, không cần cài thêm)
SSH ngoài truy cập remote còn có thể "tunnel" port. 3 kiểu:

### (a) Local port forwarding `-L` — đưa dịch vụ xa về máy mình
```bash
# Truy cập DB nội bộ (port 3306) của server từ localhost:8080
ssh -L 8080:localhost:3306 user@server
# Giờ mở 127.0.0.1:8080 trên máy mình = DB của server
```
Dùng để: vào admin panel, DB, service chỉ lắng nghe trên localhost của server.

### (b) Remote port forwarding `-R` — đưa dịch vụ local ra server
```bash
# Expose web local:3000 ra server:9000
ssh -R 9000:localhost:3000 user@server
# Người khác truy cập server:9000 = web của bạn
```
> ⚠️ Cần `GatewayPorts yes` trong `sshd_config` của server để người khác truy cập được (không chỉ localhost server).

### (c) Dynamic forwarding `-D` — SOCKS proxy (như 1 VPN nhẹ)
```bash
ssh -D 1080 user@server
# Cấu hình trình duyệt dùng SOCKS proxy 127.0.0.1:1080 → traffic qua server
```
≈ VPN cơ bản (toàn bộ app hỗ trợ SOCKS đi qua tunnel). Không mã hoá mạnh bằng WG nhưng tiện, có sẵn.

## 6.2 Cloudflare Tunnel (khuyên dùng để expose web miễn phí)
- **Outbound-only**: daemon `cloudflared` trên máy bạn chủ động kết nối RA Cloudflare → **không cần mở cổng, không cần public IP, qua được CGNAT**.
- Tự động HTTPS + DDoS protection miễn phí.
```bash
# Test nhanh (không cần tài khoản)
cloudflared tunnel --url http://localhost:8080
# → ra 1 link *.trycloudflare.com tạm thời

# Dùng domain của bạn (bền vững)
cloudflared tunnel login
cloudflared tunnel create my-tunnel
cloudflared tunnel route dns my-tunnel app.example.com
cloudflared tunnel run --url http://localhost:8080 my-tunnel
```
- Bảo vệ bằng **Cloudflare Access** (yêu cầu login Google/Microsoft/OTP trước khi vào).
> ⚠️ **SAI LẦM:** "Cloudflare Tunnel là VPN vào LAN." → Không. Nó chỉ expose dịch vụ HTTP(S) (và TCP có client phụ). Muốn vào cả LAN → Tailscale/WireGuard.

## 6.3 ngrok (demo/webhook nhanh)
```bash
ngrok http 8080        # ra 1 public URL tạm
ngrok tcp 22           # expose SSH
```
- Nhược điểm (đã đối chiếu 2026): **không hỗ trợ UDP**, URL free thay đổi mỗi lần, trả phí cho URL cố định. Phù hợp test nhanh, webhook dev.

## 6.4 frp (tự host, mã nguồn mở, full control)
- Bạn chạy 1 `frps` trên VPS có public IP, và `frpc` trên máy nội bộ. Hỗ trợ TCP/UDP/HTTP/HTTPS.
```ini
# frpc.toml (máy local)
[[proxies]]
name = "web"
type = "http"
localPort = 8080
customDomains = ["app.example.com"]
```
> Chọn frp khi: muốn tự chủ hoàn toàn, cần UDP, không muốn phụ thuộc Cloudflare/ngrok.

## 6.5 Bảng chọn nhanh
| Nhu cầu | Chọn |
|---------|------|
| Vào DB/admin nội bộ an toàn | SSH `-L` |
| Proxy nhẹ qua 1 server | SSH `-D` |
| Expose web, có domain Cloudflare, miễn phí | Cloudflare Tunnel |
| Demo/webhook nhanh | ngrok |
| Tự host, cần UDP, full control | frp / zrok |

> ✅ Xong tunnel thực tế. Tiếp theo: **`07-nang-cao.md`** — Mesh VPN, NAT traversal, MTU, troubleshooting.
