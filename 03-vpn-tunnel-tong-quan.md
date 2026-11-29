# 3. VPN & TUNNEL — TỔNG QUAN & CHỌN CÔNG CỤ

> Mục tiêu: Hiểu rõ VPN và Tunnel là gì, khác nhau ra sao, các loại, và **khi nào dùng công cụ nào**. Đây là "bản đồ" để bạn không lạc trong rừng WireGuard/OpenVPN/Cloudflare/Tailscale/ngrok.

## 3.1 Định nghĩa

### Tunnel (đường hầm) = kỹ thuật
- Bọc (encapsulate) gói tin gốc vào trong gói tin mới, đưa qua mạng công cộng, đến đích thì bóc ra.
- Giống như "cho thư vào phong bì ngoài, gửi qua bưu điện, người nhận mở phong bì lấy thư".
- Tunnel **chưa chắc đã mã hoá** (VD: GRE tunnel không mã hoá). Tunnel là "vỏ bọc", không phải "khóa".

### VPN (Virtual Private Network) = giải pháp
- Dùng **tunnel + mã hoá + xác thực** để tạo một "mạng riêng ảo" an toàn trên hạ tầng công cộng.
- VPN luôn bao gồm tunnel bên dưới, nhưng thêm: mã hoá đầu cuối, xác thực peer, quản lý khóa.

> 🔑 **Công thức:** `VPN = Tunnel (đóng gói) + Encryption (mã hoá) + Authentication (xác thực)`

## 3.2 Các loại VPN

```mermaid
flowchart TD
    VPN[VPN] --> RA[Remote Access: 1 user ↔ mạng]
    VPN --> S2S[Site-to-Site: mạng ↔ mạng]
    VPN --> MESH[Mesh: mọi thiết bị ↔ mọi thiết bị]
```

| Loại | Mục đích | Ví dụ | Công cụ phù hợp |
|------|----------|-------|-----------------|
| **Remote Access** | Người dùng từ xa vào mạng nhà/công ty | WFH, truy cập NAS | WireGuard, OpenVPN, Tailscale |
| **Site-to-Site** | Nối 2 mạng văn phòng lại thành 1 | Chi nhánh HN ↔ HCM | WireGuard, IPsec |
| **Mesh** | Nối nhiều node tự do (full-mesh) | Đội dev nhiều máy | Tailscale/Headscale, Nebula |

## 3.3 Bảng so sánh các công cụ (đã đối chiếu 2025–2026)

| Công cụ | Loại | Mã hoá | Port | Tự host? | UDP? | Điểm mạnh | Điểm yếu |
|---------|------|--------|------|----------|------|-----------|----------|
| **WireGuard** | VPN (remote/S2S) | Hiện đại (Curve25519+ChaCha20) | UDP 51820 (đổi đc) | ✅ dễ | ✅ | Nhanh, đơn giản, audit dễ, mã nguồn nhỏ | Không hỗ trợ TCP (cố ý); quản lý user thô |
| **OpenVPN** | VPN | SSL/TLS (mạnh) | UDP/TCP 1194 (hoặc TCP 443) | ✅ | ✅/❌ | Qua được tường lửa khắt khe (TCP 443), PKI linh hoạt | Cấu hình phức tạp, chậm hơn WG |
| **IPsec/IKEv2** | VPN (S2S, mobile) | Mạnh (chuẩn doanh nghiệp) | UDP 500/4500 | ✅ | ✅ | Chuẩn doanh nghiệp, tích hợp sẵn trên nhiều OS | Cấu hình phức tạp nhất |
| **Tailscale** | Mesh VPN | WireGuard bên dưới | auto (DERP relay) | ❌ (control) / ✅ Headscale | ✅ | Zero-config, NAT traversal, MagicDNS | Control plane là cloud (trừ Headscale) |
| **Cloudflare Tunnel** | Reverse tunnel | TLS (Cloudflare) | outbound-only | ❌ | — | Không cần mở cổng, miễn phí, DDoS protection | Chỉ HTTP(S) chủ yếu; không phải "VPN riêng" |
| **ngrok** | Reverse tunnel | TLS | outbound-only | ❌ | ❌ (chỉ TCP) | Demo nhanh, webhook | Không có UDP; trả phí cho URL ổn định |
| **frp / zrok** | Reverse tunnel | TLS | outbound-only | ✅ (tự host) | ✅ (frp) | Full control, mã nguồn mở | Tự quản server |

> ⚠️ **SAI LẦM:** "Cloudflare Tunnel / ngrok là VPN." → Sai. Chúng là **reverse tunnel** (mở 1 dịch vụ ra ngoài), KHÔNG tạo mạng riêng để bạn vào toàn bộ LAN. Muốn vào cả mạng nội bộ → dùng WireGuard/Tailscale. Muốn chỉ expose 1 web app → Cloudflare Tunnel/ngrok là đủ và đơn giản hơn.

## 3.4 Khi nào dùng gì? (Quyết định nhanh)

```mermaid
flowchart TD
    A[Bạn cần gì?] --> B{Toàn bộ mạng LAN hay 1 dịch vụ?}
    B -->|1 dịch vụ web| C{Đã có domain trên Cloudflare?}
    C -->|Có| D[Cloudflare Tunnel]
    C -->|Không| E[ngrok / frp (nhanh) hoặc Cloudflare (miễn phí)]
    B -->|Toàn mạng / nhiều máy| F{Có public IP hay bị CGNAT?}
    F -->|Có public IP, thích tự host| G[WireGuard]
    F -->|CGNAT / lười cấu hình| H[Tailscale (hoặc Headscale tự host)]
    F -->|Tường lửa siêu khắt khe| I[OpenVPN trên TCP 443]
```

### Tóm tắt chọn nhanh
- **Tự host, nhanh, hiệu năng cao, có public IP** → **WireGuard** (phần 4).
- **Qua được mạng công ty/khách sạn chặn, cần trộn vào HTTPS** → **OpenVPN TCP 443** (phần 5).
- **Bị CGNAT, nhiều thiết bị, muốn zero-config** → **Tailscale/Headscale** (phần 7).
- **Chỉ muốn đưa 1 web app ra Internet, không mở cổng** → **Cloudflare Tunnel / ngrok / frp** (phần 6).
- **Nối 2 văn phòng thành 1 mạng** → **WireGuard site-to-site** (phần 4/7).

## 3.5 Các thuật ngữ mã hoá bạn sẽ gặp (không cần thuộc, cần hiểu)
- **Public-key crypto (bất đối xứng):** mỗi bên có khoá công khai (chia sẻ) + khoá riêng (giữ kín). Dùng xác thực & trao đổi. WireGuard dùng **Curve25519**.
- **Symmetric crypto:** khoá chung mã/giải nhanh. WireGuard dùng **ChaCha20-Poly1305** (vừa mã hoá vừa xác thực).
- **Handshake:** hai bên bắt tay, trao đổi khoá, thiết lập kênh. WireGuard dùng **Noise protocol**, rất gọn.
- **Perfect Forward Secrecy (PFS):** khoá phiên bị lộ không làm lộ quá khứ. WireGuard có nhờ đổi khoá định kỳ.

## 3.6 Nguyên tắc an toàn cốt lõi (áp dụng mọi công cụ)
1. **Private key tuyệt đối giữ kín**, chỉ chia sẻ public key.
2. **Default-deny** firewall.
3. **DNS phải qua tunnel** (tránh DNS leak).
4. **Kill switch**: nếu tunnel rớt, cắt mạng (không lọt ra ngoài).
5. **Cập nhật phần mềm** (WG/OpenVPN/Tailscale đều có CVE định kỳ).

> ✅ Xong bản đồ. Giờ đi sâu thực hành: **`04-wireguard.md`** (khuyên dùng làm công cụ chính).
