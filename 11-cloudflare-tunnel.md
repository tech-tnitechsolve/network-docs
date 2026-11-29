# 11. CLOUDFLARE TUNNEL — LÀ GÌ, DÙNG ĐỂ LÀM GÌ, KHI NÀO KHÔNG NÊN DÙNG

> Sơ đồ: `diagrams/cloudflare-tunnel.svg`. Số liệu đối chiếu với tài liệu chính thức của Cloudflare (tháng 11/2026) và các bài kiểm chứng độc lập, liệt kê nguồn ở cuối.

---

## 11.1 Hiểu trong 30 giây

**Vấn đề:** Bạn có 1 web/NAS/camera ở nhà. Muốn truy cập từ ngoài thì cách truyền thống là **mở cổng (port-forward)** trên router. Nhưng:
- Nhà mạng VN hay dùng **CGNAT** → bạn không có IP public → mở cổng **không được** (xem file 02).
- Mở cổng = phơi máy ra Internet → bị quét và tấn công.

**Cloudflare Tunnel giải quyết bằng cách đảo chiều kết nối:**
> Một chương trình nhỏ tên `cloudflared` chạy trên máy bạn và **tự gọi RA** mạng Cloudflare (outbound). Người ngoài truy cập `app.ban.com` → vào Cloudflare → Cloudflare đẩy request **ngược theo đường ống có sẵn** về máy bạn.

So sánh dễ hiểu: thay vì mở cửa nhà cho khách vào (port-forward), bạn **gọi điện cho tổng đài và giữ máy**; khách gọi tổng đài, tổng đài nối máy cho bạn. Cửa nhà vẫn khóa.

Theo tài liệu Cloudflare: `cloudflared` tạo **kết nối chỉ đi ra (outbound-only)**; sau khi nối xong, traffic đi **2 chiều** trong tunnel; bạn có thể **chặn toàn bộ inbound** trên firewall [1].

---

## 11.2 Cách nó vận hành bên trong (đã kiểm chứng)

| Thành phần | Thực tế kỹ thuật |
|---|---|
| **Tunnel** | Một đối tượng lâu dài có **UUID**, là liên kết logic giữa máy bạn và Cloudflare [1] |
| **Connector** (`cloudflared`) | Mỗi tunnel chạy được nhiều tiến trình connector; giới hạn **25 replica/tunnel**, **1.000 tunnel/tài khoản** [2] |
| **Kết nối vật lý** | Mỗi connector giữ **4 kết nối** tới **ít nhất 2 data center** Cloudflare gần nhất [5] |
| **Giao thức** | Mặc định **QUIC trên UDP 7844**, bị chặn UDP thì lùi về **HTTP/2 trên TCP** [5] |
| **DNS** | `app.ban.com` là **CNAME → `<UUID>.cfargotunnel.com`** [5] |
| **TLS** | Kết thúc **tại Cloudflare** — người truy cập bắt tay TLS với Cloudflare, không phải với máy bạn [5] |

👉 Hệ quả của dòng cuối (rất hay bị dạy sai): **Cloudflare đọc được nội dung HTTP đi qua tunnel.** Nó là công cụ *xuất bản dịch vụ an toàn*, **không phải** công cụ *riêng tư* kiểu WireGuard tự host.

---

## 11.3 Ba chế độ dùng — đừng nhầm lẫn

### Chế độ 1 · Quick Tunnel (để test)
```bash
cloudflared tunnel --url http://localhost:8080
# → https://ten-ngau-nhien.trycloudflare.com
```
- Không cần tài khoản, không cần domain.
- **Chỉ để phát triển/test**: giới hạn cứng **200 request đồng thời** (vượt thì trả 429), **không hỗ trợ SSE**, không cam kết uptime, URL mất khi tắt tiến trình [6].

### Chế độ 2 · Named Tunnel + Public Hostname (chạy thật, HTTP/S)
Cần: tài khoản Cloudflare + **domain dùng DNS của Cloudflare**.

Cách nhanh nhất (quản lý trên dashboard, chạy bằng Docker):
```yaml
# docker-compose.yml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    command: tunnel --no-autoupdate run --token ${TUNNEL_TOKEN}
    restart: unless-stopped
    network_mode: host
```
Rồi trên dashboard Zero Trust → Networks → Tunnels → thêm *Public hostname*: `app.ban.com → http://localhost:8080`.

Cách tự quản lý bằng file cấu hình:
```yaml
# ~/.cloudflared/config.yml
tunnel: <UUID>
credentials-file: /root/.cloudflared/<UUID>.json
ingress:
  - hostname: app.ban.com
    service: http://localhost:8080
  - hostname: ssh.ban.com
    service: ssh://localhost:22
  - service: http_status:404      # BẮT BUỘC: luật "hứng" cuối cùng
```
```bash
cloudflared tunnel login
cloudflared tunnel create home
cloudflared tunnel route dns home app.ban.com
cloudflared tunnel run home
```

### Chế độ 3 · Private Network + WARP client (thay VPN cho team)
- Khai báo dải mạng LAN (ví dụ `192.168.1.0/24`) vào tunnel.
- Người dùng cài **WARP client** (Cloudflare One client), đăng nhập theo chính sách tổ chức → truy cập IP nội bộ qua TCP/UDP như đang ở trong LAN.
- Kết hợp **Access policy** (ZTNA): ai, thiết bị nào, cách xác thực nào (email OTP, Google, khóa FIDO2) cho từng ứng dụng.
- Gói Zero Trust **miễn phí tới 50 user**; gói trả phí từ khoảng **$7/user/tháng** [3].

> Đây là chỗ bạn hỏi "nó có phải VPN không": **chế độ 2 = không** (chỉ xuất bản dịch vụ). **Chế độ 3 = có, kiểu VPN Zero Trust**, nhưng client bắt buộc cài WARP và tin tưởng Cloudflare.

---

## 11.4 Dùng được để làm gì — 8 trường hợp thực tế

| # | Trường hợp | Chế độ | Ghi chú |
|---|---|---|---|
| 1 | Đưa web/homelab ra Internet khi bị CGNAT | 2 | Lý do phổ biến nhất ở VN |
| 2 | Test webhook (thanh toán, Telegram bot, Zalo OA) từ máy dev | 1 | Quick tunnel là đủ |
| 3 | SSH / RDP qua trình duyệt, có login 2 lớp | 2 + Access | Không cần mở cổng 22 |
| 4 | Bảo vệ server gốc: chặn mọi inbound, chỉ để Cloudflare vào | 2 | Ẩn IP thật, có DDoS/WAF |
| 5 | Thay VPN công ty cho nhóm nhỏ (≤50 người miễn phí) | 3 | Phân quyền từng ứng dụng |
| 6 | Quản lý thiết bị IoT/edge/Raspberry Pi ở nhiều nơi | 2/3 | Thiết bị chỉ cần ra Internet |
| 7 | Demo sản phẩm cho khách ngay từ laptop | 1/2 | |
| 8 | Nền tảng SaaS kết nối vào hạ tầng của khách hàng | Tunnels for Platforms | Khi cần >1.000 tunnel, Cloudflare có chương trình riêng [2] |

---

## 11.5 KHI NÀO KHÔNG NÊN DÙNG (giới hạn có thật)

| Giới hạn | Chi tiết | Dùng thay |
|---|---|---|
| **Không có UDP public** | Không đưa được game server (Minecraft Bedrock), WireGuard, VoIP ra Internet cho người không cài WARP [4] | frp, VPS + WireGuard |
| **TCP thô cho người ngoài** | TCP tùy ý (database, game) chỉ dùng được khi phía truy cập cài WARP/cloudflared [4] | frp, Tailscale |
| **Upload 100 MB** (Free/Pro) | Vượt → lỗi 413. Business 200 MB, Enterprise cao hơn [5] | Bypass bằng hostname DNS-only + reverse proxy |
| **Timeout 125 giây** | Request chờ lâu hơn → lỗi 524 (chỉ Enterprise được tăng) [5] | Job nền + polling |
| **Bắt buộc domain** | Muốn URL cố định phải có domain trên Cloudflare DNS [4] | ngrok, Tailscale Funnel |
| **Riêng tư tuyệt đối** | Cloudflare giải mã TLS ở edge [5] | WireGuard/Headscale tự host |
| **Stream video/file lớn nhiều** | Điều khoản dịch vụ không rõ ràng cho băng thông video lớn trên gói free; Cloudflare hướng tới sản phẩm trả phí như Stream [4][5] | VPS + reverse proxy, Tailscale |
| **Phụ thuộc 1 nhà cung cấp** | Cloudflare sự cố = mọi tunnel sập | Có đường dự phòng |

---

## 11.6 So sánh nhanh với các lựa chọn khác

| | Cloudflare Tunnel | WireGuard tự host | Tailscale | ngrok | frp (tự host) | VPS + Nginx/Caddy |
|---|---|---|---|---|---|---|
| Mở cổng ở nhà | Không | Có (1 UDP) | Không | Không | Không (cần VPS) | Không ở nhà, có ở VPS |
| Chạy sau CGNAT | Có | Không (trừ khi có VPS trung gian) | Có | Có | Có | Có |
| UDP public | **Không** | Có | Không (nội bộ có) | **Không** | Có | Có |
| Ai thấy dữ liệu | Cloudflare (giải mã TLS) | Chỉ bạn | Mã hóa đầu-cuối WireGuard (relay DERP không đọc được) | ngrok | Chỉ bạn | Chỉ bạn |
| Chi phí | Free (HTTP) | Free + VPS nếu cần | Free gói cá nhân | Free có giới hạn | Tiền VPS | Tiền VPS |
| Hợp nhất cho | Xuất bản web an toàn | Riêng tư, toàn quyền | Mạng mesh thiết bị | Dev/test webhook | Tự chủ, cần UDP | Production tự kiểm soát |

**Quy tắc chọn:**
- Cần **người lạ** truy cập web của bạn → **Cloudflare Tunnel**.
- Cần **chính bạn/team** vào máy và mạng nội bộ → **Tailscale / WireGuard** (hoặc CF chế độ 3).
- Cần **UDP / game / toàn quyền** → **frp hoặc VPS + WireGuard**.
- Cần **riêng tư tối đa** → **tự host** (không qua bên thứ ba giải mã).

---

## 11.7 Góc khởi nghiệp: vì sao Cloudflare cho không?

Đây là bài học chuỗi cung ứng (chi tiết ở file 12):
- Cloudflare **sở hữu tầng hạ tầng** (mạng toàn cầu, peering với hàng nghìn ISP) → chi phí băng thông của họ cực thấp (giá IP transit sỉ ở các hub chỉ vài cent/Mbps/tháng [7]).
- Tunnel miễn phí là **mồi** (loss leader): kéo bạn đưa domain + traffic vào Cloudflare → bán thêm Zero Trust theo user, Argo, gói Business/Enterprise.
- **Bài học cho bạn:** đừng cạnh tranh trực diện "tunnel HTTP miễn phí" với Cloudflare. Hãy đánh vào khoảng trống họ **không** làm: UDP/TCP public, không cần domain, không giải mã dữ liệu, dữ liệu nằm tại VN, hỗ trợ tiếng Việt, gói cho game server… (đây chính là cách các dịch vụ như Localtonet, playit.gg, zrok sống được).

---

### Nguồn
[1] Cloudflare Docs – Cloudflare Tunnel (outbound-only, UUID, connectors): https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
[2] Cloudflare Docs – Account limits (1.000 tunnel/tài khoản, 25 replica/tunnel, Tunnels for Platforms), cập nhật 11/2026: https://developers.cloudflare.com/cloudflare-one/account-limits/
[3] DEV Community – Free VPN with Cloudflare Tunnel & WARP (2026): Zero Trust free 50 user, trả phí từ $7/user: https://dev.to/orthogonalinfo/build-a-free-vpn-with-cloudflare-tunnel-warp-2026-guide-53n7
[4] Localtonet – Cloudflare Tunnel Alternative (không UDP public, TCP cần WARP, 100 MB, cần domain, ToS băng thông lớn) — *lưu ý: bài của đối thủ cạnh tranh, đã đối chiếu chéo với [5]*: https://localtonet.com/blog/cloudflare-tunnel-alternative
[5] space-node – Cloudflare Tunnel vs Reverse Proxy (đối chiếu docs ngày 31/10/2026: 4 kết nối/≥2 DC, QUIC UDP 7844, CNAME cfargotunnel, TLS tại CF, 100 MB, 125 s): https://space-node.net/blog/cloudflare-tunnel-vs-reverse-proxy-vps-2026
[6] tech-insider / wiremaven – Quick Tunnel: 200 request đồng thời, không SSE, không SLA: https://tech-insider.org/ie/cloudflare-tunnel-setup-2026/
[7] TeleGeography – IP Transit Pricing 2026: https://resources.telegeography.com/ip-transit-price-erosion-significant-regional-differences-remain
