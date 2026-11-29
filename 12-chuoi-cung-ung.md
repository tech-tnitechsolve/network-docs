# 12. CHUỖI CUNG ỨNG NGÀNH TUNNEL / VPN / PROXY — PHÂN TÍCH SÂU & MÔ HÌNH THEO TỪNG TẦNG

> Sơ đồ chính: `diagrams/supply-chain.svg`. Mọi số liệu ghi nguồn và thời điểm. Những chỗ là **ước tính của tôi** (quy đổi, suy luận) được ghi rõ "ước tính".

---

## 12.1 Vì sao phải nhìn theo chuỗi cung ứng?

Ở file 10 bạn đã thấy câu hỏi cốt lõi là "**ai sở hữu hạ tầng**". Nhìn rộng hơn: một gói VPN $6/tháng hay 1 GB proxy $4 thực chất là **sản phẩm cuối** của một chuỗi gồm nhiều tầng — từ sợi cáp biển tới API trả dữ liệu. Mỗi tầng:
- **mua đầu vào** từ tầng dưới,
- **thêm giá trị** (gom lại, đóng gói, làm dễ dùng, làm sạch, chịu trách nhiệm pháp lý),
- **bán lên** tầng trên với giá cao hơn.

Hiểu chuỗi thì bạn biết: **tiền thật sự đọng ở tầng nào, tầng nào vừa sức startup, tầng nào là bẫy.**

---

## 12.2 Bản đồ 9 tầng (T0 → T8)

| Tầng | Tên | Đầu vào | Đầu ra (bán gì) | Ví dụ |
|---|---|---|---|---|
| T0 | Vật lý | Vốn, giấy phép, đất, điện | Dung lượng cáp, chỗ đặt máy | Nhà mạng, cáp biển, Equinix |
| T1 | Trung chuyển / Peering | Dung lượng cáp | IP transit ($/Mbps), cổng IXP | Tier-1 carrier, VNIX |
| T2 | Tài nguyên định danh | Cấp phát từ RIR | IPv4, ASN, IP "sạch" | APNIC/VNNIC, IPXO, broker |
| T3 | Máy chủ / Cloud | T1 + T2 + phần cứng | VPS, bare metal, egress | AWS, Hetzner, Vultr |
| T4 | Phần mềm / Giao thức | Kỹ sư | Mã nguồn (đa số miễn phí) | WireGuard, cloudflared, frp |
| T5 | Nền tảng / Điều phối | T3 + T4 | Tiện lợi: quản lý, xác thực, NAT traversal | Tailscale, CF Zero Trust, ngrok |
| T6 | Gom nguồn cung dân cư | Băng thông + IP của người dùng | IP dân cư/di động | Honeygain, SDK proxy, ISP proxy |
| T7 | Phân phối / Reseller | Sỉ từ T3/T5/T6 | Thương hiệu + kênh bán | White-label VPN/proxy, affiliate |
| T8 | Ứng dụng / Kết quả | T6/T7 + phần mềm thu thập | Dữ liệu, kết quả (không bán GB) | Scraping API, SERP API, ad-verify |

Ngoài chuỗi chính còn **1 chuỗi song song đối nghịch** — xem 12.6 (bên phòng thủ: phát hiện proxy/VPN, uy tín IP).

---

## 12.3 Dòng giá trị: 1 GB được "nâng giá" thế nào qua các tầng

| Tầng | Giá tham chiếu (2026) | Quy đổi ≈ $/GB | Nguồn |
|---|---|---|---|
| T1 – Transit sỉ 100GbE, hub Mỹ/EU | $0.03–0.08 /Mbps/tháng | **~$0.0001–0.0003** | [1] |
| T1 – Transit 100GbE, Singapore | ~$0.26 /Mbps/tháng | **~$0.0008** | [2] |
| T3 – Egress cloud lớn (AWS/GCP) | $0.09–0.12 /GB | **$0.09–0.12** | file 09 |
| T6 – Trả cho người chia sẻ băng thông | $0.10–0.28 /GB | **$0.10–0.28** | file 09 |
| T6/T7 – Proxy datacenter | $0.35–3 /GB | **$0.35–3** | [5][6] |
| T6/T7 – Proxy dân cư (rotating) | $1–8 /GB phổ biến, gói lẻ tới ~$15 | **$1–8** | [5][6][7] |
| T6/T7 – Proxy di động | $2–30 /GB | **$2–30** | [5][6] |
| T8 – Scraping/SERP API | $0.30–12 /1.000 request | bán theo kết quả | [6] |

**Cách quy đổi (ước tính của tôi):** 1 Mbps chạy liên tục 1 tháng ≈ 0,125 MB/s × 2.592.000 s ≈ **324 GB**. Vậy $0.08/Mbps ÷ 324 ≈ $0.00025/GB. Thực tế đường truyền không chạy đầy 100% (thường tính phí theo đỉnh 95th percentile), nên giá thực/GB có thể **cao hơn 2–5 lần** — vẫn chỉ ở mức **phần nghìn đô/GB**.

### 3 kết luận rút ra (đây là "logic" thật của ngành)
1. **Băng thông thuần là hàng hóa cực rẻ và tiếp tục rẻ đi** — transit 100GbE giảm ~17%/năm (2023–2026) [1]. Ai bán "băng thông thuần" sẽ bị ép giá liên tục.
2. **Từ T1 (~$0.0003) lên cloud egress (~$0.09) là ~300 lần** → đó là phí cho *tiện lợi + độ tin cậy* của cloud. Đây là lý do VPS giá rẻ kèm nhiều TB/tháng rẻ hơn cloud lớn rất nhiều cho dịch vụ VPN.
3. **Từ egress (~$0.09) lên proxy dân cư ($1–8) là thêm 10–80 lần** → đó là giá của **định danh** (IP trông như người thật) — **không phải** giá băng thông. Và lên T8 thì người ta trả cho **kết quả** chứ không quan tâm GB.

> 🔑 **Quy luật cốt lõi:** *Băng thông rẻ — thứ khan hiếm mới đắt.* Thứ khan hiếm trong ngành này gồm: **định danh** (IPv4, IP dân cư), **tiện lợi** (nền tảng làm phức tạp thành 1 click), **niềm tin** (pháp lý, IP sạch, không log), và **kết quả** (dữ liệu sạch giao tận tay).

---

## 12.4 Phân tích từng tầng + MÔ HÌNH KINH DOANH tương ứng

Thang đánh giá cho startup nhỏ (1–5 người, vốn ít): 🟢 phù hợp · 🟡 có điều kiện · 🔴 không phù hợp.

### T0 · Vật lý — 🔴
- **Bản chất:** cáp, trạm, DC. Vốn hàng trăm triệu USD, giấy phép viễn thông.
- **Mô hình:** cho thuê dung lượng dài hạn (IRU), colocation.
- **Kết luận:** không dành cho startup. Chỉ cần hiểu để biết vì sao giá ở VN/Đông Nam Á cao hơn hub Singapore.

### T1 · Transit / Peering — 🔴 (🟡 nếu có ASN)
- **Bản chất:** bán "đường lên Internet" theo Mbps. Giá đang giảm mạnh: 100GbE thấp nhất ~$0.03/Mbps ở hub cạnh tranh; Mỹ/EU trung vị ~$0.08 [1]; Singapore ~$0.26, Hong Kong ~$0.25, Tokyo ~$0.28 [2].
- **Mô hình:** carrier bán transit; IXP bán cổng peering.
- **Startup có thể làm gì:** gần như không. Nhưng khi lớn (T3/T5 của riêng bạn), **tự có ASN + peering tại IXP** là cách giảm chi phí băng thông mạnh nhất — đây là "vũ khí" của Cloudflare (xem file 11, mục 11.7).

### T2 · Tài nguyên định danh (IPv4, ASN) — 🟡
- **Bản chất:** IPv4 đã cạn ở các RIR; hiện mua bán/thuê trên thị trường thứ cấp.
- **Số liệu 2026:** mua ~**$20–25/IP** cho khối /24 (≈ $5.000–6.400/khối 256 IP); thuê **$0.35–0.59/IP/tháng** [3][4]. Giá mua **đã giảm mạnh** so với 2025 (~-43% so cùng kỳ tháng 3) [4].
- **Mô hình kinh doanh trong tầng này:**
  - **Môi giới/chợ thuê IP** (kiểu IPXO): lấy phí giao dịch.
  - **Dịch vụ ASN + LOA + RPKI** cho doanh nghiệp nhỏ muốn có IP riêng.
  - **Theo dõi uy tín IP** (IP có bị blacklist không) — bán cho bên thuê IP.
  - **ISP proxy**: thuê IPv4 dải "dân cư/ISP" + đặt server riêng → bán $1–5/IP/tháng [6]. Theo số trên, chênh lệch so với giá thuê IP **~3–10 lần** (ước tính). Nguồn cung **không** dính thiết bị người dùng → sạch hơn proxy P2P [8].
- **Rủi ro:** cần vốn, hiểu quy trình RIR; IP bị lạm dụng → mất uy tín → mất giá trị.

### T3 · Máy chủ / Cloud — 🟡
- **Bản chất:** server đặt VPN/relay. Chi phí lớn nhất của một dịch vụ VPN là **băng thông ra (egress)**.
- **Mô hình:** cho thuê VPS; **reseller VPS** (mua sỉ, bán lẻ kèm cài sẵn VPN — rất phổ biến ở VN).
- **Lựa chọn khôn ngoan:** cloud lớn ($0.09–0.12/GB egress) hợp cho control plane; **dữ liệu nặng nên chạy trên VPS/bare metal kèm băng thông gói** để giảm chi phí/GB nhiều lần.
- **Startup:** "VPS cài sẵn WireGuard/Outline 1-click + hỗ trợ tiếng Việt" là mô hình nhỏ, chạy được, nhưng margin mỏng và cạnh tranh giá.

### T4 · Phần mềm / Giao thức — 🟢 (nếu làm open-core)
- **Bản chất:** hầu hết công nghệ lõi **miễn phí** (WireGuard, frp, Headscale…). Không ai trả tiền cho giao thức.
- **Mô hình:** **open-core** (bản miễn phí + bản doanh nghiệp có SSO, audit log, quản trị), hỗ trợ trả phí, tư vấn triển khai. Tailscale đi đường này: client mã nguồn mở, kiếm tiền ở nền tảng điều phối.
- **Startup:** viết công cụ mã nguồn mở giải quyết 1 nỗi đau rõ ràng (VD: dashboard quản lý WireGuard đa server) → lấy cộng đồng → bán bản Pro/Cloud.

### T5 · Nền tảng / Điều phối — 🟢 (tầng đẹp nhất cho dân kỹ thuật)
- **Bản chất:** bán **sự tiện lợi** — biến WireGuard/tunnel phức tạp thành 1 click: quản lý khóa, NAT traversal, ACL, đăng nhập SSO, nhật ký.
- **Mô hình:** thuê bao theo user/thiết bị/tunnel. Tham chiếu: Cloudflare Zero Trust miễn phí 50 user, trả phí từ ~$7/user/tháng (file 11).
- **Vì sao hấp dẫn:** chi phí biên thấp (control plane không mang nhiều dữ liệu nếu kết nối P2P), doanh thu định kỳ, rủi ro pháp lý thấp, dùng đúng kỹ năng file 04–07.
- **Ngách khả thi ở VN/Đông Nam Á:**
  - Tunnel có **UDP/TCP public** cho game server, camera, IoT (khoảng trống Cloudflare bỏ ngỏ).
  - **ZTNA/VPN quản trị cho SME** bằng tiếng Việt, thanh toán nội địa, dữ liệu/relay đặt tại VN.
  - **Kết nối chi nhánh** (site-to-site) cho chuỗi cửa hàng, phòng khám → bán theo điểm.
- **Rủi ro:** đối đầu ông lớn có gói miễn phí → phải chọn ngách mà họ không phục vụ tốt.

### T6 · Gom nguồn cung dân cư — 🔴 (🟡 nếu đi đường ISP proxy)
- **Bản chất:** IP dân cư không ai "sở hữu" để bán sỉ → phải lấy từ **thiết bị người dùng**. Ba nguồn [8][9]:

| Nguồn | Cách vào mạng | Đồng ý | Tình trạng pháp lý |
|---|---|---|---|
| App chia sẻ băng thông (Honeygain, Grass) | Người dùng tự cài, được trả tiền | Công khai, có trả công | Sạch nhất |
| **SDK trong app miễn phí** (game, tiện ích, app TV) | Nhà phát triển nhúng SDK, nhà proxy trả tiền cho nhà phát triển | Thường 1 lần bấm, dễ bị lướt qua; proxy có thể chạy cả khi đã đóng app | Vùng xám — Google đã gỡ hàng loạt |
| Proxyware / botnet | Mã độc, VPN miễn phí giả, thiết bị TV box cài sẵn | Không | Hình sự, bị truy tố/trừng phạt |

- **Số liệu kiểm chứng:**
  - Spur quét 6.038 app TV LG/Samsung: **~34% có SDK proxy dân cư** (06/2026) [8].
  - Google (01/2026) đánh sập **IPIDEA**: >600 app Android và 3.075 file Windows chứa SDK; hơn **550 nhóm tấn công** dùng exit node của họ chỉ trong 1 tuần; cắt **hàng triệu thiết bị** khỏi mạng [10][11]. Nhiều "thương hiệu độc lập" thực chất **cùng 1 chủ** (360 Proxy, Luna Proxy, 922 Proxy, Radish VPN…) [10].
  - 07/2026 Google tiếp tục xử lý mạng của **NetNut** [9].
  - FBI IC3 (03/2026) cảnh báo nhiều chủ thiết bị không biết IP mình đang bị dùng [12].
- **Thực trạng giá:** cạnh tranh ép giá proxy dân cư xuống **$1/GB hoặc thấp hơn** ở nhóm giá rẻ [6][7] → biên lợi nhuận >90% kiểu file 09 chỉ còn ở phân khúc cao cấp. *(Đính chính so với bản trước: dải $15–30/GB là của proxy di động/gói lẻ, không phải giá phổ biến 2026 của proxy dân cư.)*
- **Kết luận cho bạn:** đừng vào T6 bằng SDK hay P2P thô. Nếu muốn ở gần tầng này → **ISP proxy** (IP thuê hợp pháp + server riêng, T2+T3) là đường sạch.

### T7 · Phân phối / Reseller — 🟢
- **Bản chất:** không làm hạ tầng; mua sỉ, gắn thương hiệu, bán cho cộng đồng mình có.
- **Mô hình:** white-label VPN/proxy, đại lý, affiliate.
- **Ưu:** vốn thấp, ra thị trường nhanh; nếu đã có cộng đồng thì chi phí kéo khách gần 0 (file 09/10).
- **⚠️ Rủi ro ẩn chết người:** bạn **không biết nguồn hàng**. Google xác nhận nhiều thương hiệu proxy là **white-label** lại mạng có vấn đề, người mua không thể biết exit node của họ là thiết bị bị nhiễm [8][9]. Khi nguồn bị đánh sập → hàng của bạn biến mất trong 1 đêm, và uy tín thương hiệu của bạn chịu trận.
- **Quy tắc:** chỉ resell nhà cung cấp **công khai nguồn IP** (tên app/SDK, màn hình đồng ý, có KYC khách hàng).

### T8 · Ứng dụng / Kết quả — 🟢 (giá trị cao nhất)
- **Bản chất:** khách không muốn mua GB, họ muốn **dữ liệu**: giá đối thủ trên Shopee/Lazada, thứ hạng Google, quảng cáo có hiển thị đúng không…
- **Mô hình:** tính theo request/kết quả (SERP/scraper API ~$0.30–12/1.000 request [6]), hoặc thuê bao dashboard.
- **Vì sao đẹp:** bạn mua proxy (T6/T7) như nguyên liệu và bán **kết quả đã xử lý**; khách trả theo giá trị, không so giá GB.
- **Ngách VN:** theo dõi giá TMĐT, theo dõi thứ hạng tìm kiếm tiếng Việt, kiểm tra quảng cáo theo tỉnh/thành. **Lưu ý pháp lý:** tôn trọng điều khoản website, không thu dữ liệu cá nhân (Nghị định 13/2023 về bảo vệ dữ liệu cá nhân) — nên hỏi luật sư trước khi bán.

---

## 12.5 Bảng tổng hợp: tầng → mô hình → độ phù hợp

| Tầng | Mô hình tiêu biểu | Vốn | Biên lợi nhuận | Rào cản/Moat | Rủi ro pháp lý | Startup nhỏ |
|---|---|---|---|---|---|---|
| T0 Vật lý | Cho thuê cáp, DC | Rất lớn | Thấp, ổn định | Giấy phép, vốn | Thấp | 🔴 |
| T1 Transit | Bán Mbps, peering | Lớn | Thấp, giảm dần | Mạng lưới | Thấp | 🔴 |
| T2 Định danh | Chợ IP, ISP proxy, ASN | Vừa–lớn | Khá | Tài sản IP sạch | Vừa | 🟡 |
| T3 Server | Reseller VPS + VPN 1-click | Thấp–vừa | Mỏng | Thấp | Thấp | 🟡 |
| T4 Phần mềm | Open-core, hỗ trợ | Thấp | Cao (nếu bán được) | Cộng đồng | Thấp | 🟢 |
| T5 Nền tảng | SaaS tunnel/ZTNA theo user | Thấp–vừa | Cao | UX, độ tin cậy | Thấp | 🟢 |
| T6 Gom dân cư | App BW, SDK, P2P | Vừa | Cao nhưng bị nén | Quy mô thiết bị | **Cao** | 🔴 |
| T7 Phân phối | White-label, đại lý | Thấp | Vừa | Cộng đồng | Vừa (rủi ro nguồn) | 🟢 |
| T8 Kết quả | Scraping/data API | Thấp–vừa | Cao | Dữ liệu, chất lượng | Vừa | 🟢 |

**Ánh xạ về 5 mô hình ở file 10:** B2C VPN = T3+T5+T7 · B2B Tunnel SaaS = **T5** · P2P Proxy = **T6** · dVPN/DePIN = T5+T6 (dùng token) · White-label = **T7**.

---

## 12.6 Chuỗi song song đối nghịch: bên phòng thủ ("bán cuốc xẻng cho cả hai phe")

Mỗi khi proxy/VPN lớn lên, phía bị truy cập (ngân hàng, TMĐT, SaaS) cần **phát hiện** chúng. Đây là một chuỗi riêng với tiền thật:
- **Dữ liệu uy tín IP / phát hiện proxy-VPN** — ví dụ Spur (đối tác của Google trong vụ IPIDEA) [10].
- **Threat intelligence** về mạng proxy — ví dụ Bitsight (file 09), Lumen Black Lotus Labs [11].
- **Chống gian lận / bot** cho website.

Mô hình: bán API tra cứu IP, bán dữ liệu thuê bao. **Ưu điểm lớn:** bạn đứng về phía hợp pháp, khách là doanh nghiệp, kỹ năng mạng của bạn (file 01–07) dùng trực tiếp để nhận diện lưu lượng tunnel/proxy. Ngách VN: phát hiện proxy/VPN cho ví điện tử, sàn TMĐT, nhà cái quảng cáo trong nước.

---

## 12.7 Vị trí đặt chân khuyến nghị (từ kỹ năng bạn đang học)

```mermaid
flowchart LR
    A["Kỹ năng file 01–07<br/>WireGuard, tunnel, NAT"] --> B["T4: tool mã nguồn mở<br/>tạo uy tín, cộng đồng"]
    B --> C["T5: SaaS ngách<br/>tunnel UDP/TCP, ZTNA SME"]
    C --> D["T2: tự có ASN + IP<br/>giảm giá vốn khi lớn"]
    C --> E["T8 hoặc chuỗi phòng thủ<br/>bán kết quả / phát hiện proxy"]
    A -. tránh .-> F["T6: SDK / P2P proxy<br/>rủi ro pháp lý cao"]
```

**Lộ trình 3 bước (ước tính thực tế cho 1–3 người):**
1. **Tháng 0–3 · T4:** làm 1 công cụ nhỏ mã nguồn mở (VD: panel quản lý WireGuard đa server, hoặc tunnel UDP tự host đơn giản). Mục tiêu: người dùng thật, phản hồi thật.
2. **Tháng 3–12 · T5:** đóng gói thành dịch vụ có trả phí cho 1 ngách cụ thể mà ông lớn bỏ ngỏ (game server, camera, chi nhánh SME). Tính giá theo thiết bị/tunnel. Kiểm tra unit economics với file 09 (egress, break-even).
3. **Năm 2+ · T2 hoặc T8:** khi có lưu lượng ổn định → xin ASN, thuê/mua IP, peering tại IXP để hạ giá vốn; hoặc mở rộng lên T8/chuỗi phòng thủ để bán theo giá trị.

> ⚖️ **Lưu ý pháp lý VN:** cung cấp dịch vụ hạ tầng mạng/VPN/trung tâm dữ liệu có thể thuộc phạm vi Luật Viễn thông 2023 và các văn bản hướng dẫn; thu thập dữ liệu dính Nghị định 13/2023. Tài liệu này không phải tư vấn pháp lý — hãy hỏi luật sư trước khi thu tiền.

---

### Nguồn (truy cập 11/2026)
[1] TeleGeography – IP Transit Pricing in 2026 (100GbE thấp nhất $0.03/Mbps; trung vị Mỹ/EU $0.08; giảm 17%/năm 2023–2026): https://resources.telegeography.com/ip-transit-price-erosion-significant-regional-differences-remain
[2] TeleGeography – IP Transit Pricing Trends in Asia (SG $0.26, HK $0.25, Tokyo $0.28/Mbps, 09/2026): https://resources.telegeography.com/ip-transit-pricing-trends-asia
[3] RS Computers – IPv4 Price Index 10/2026 (mua ~$25/IP /24; thuê $0.35–0.59/IP/tháng): https://rscomputers-ks.com/ipv4-price-2026-buy-lease-sell/
[4] IPv4Center – Market Report 03/2026 (TB $18.54/IP, -43.5% YoY) và 08/2026 ($20.30/IP): https://ipv4center.com/blog/ipv4-market-report-march-2026 · https://ipv4center.com/blog/ipv4-market-report-august-2026
[5] BuyResidentialProxy – Residential Proxy Cost 2026 (dân cư $3–15/GB, datacenter $0.50–2/GB, mobile $15–30+/GB, ISP $2–6/IP): https://www.buyresidentialproxy.com/residential-proxy-cost/
[6] DataImpulse – Proxy Pricing Guide 2026 (dân cư ~$1–8/GB, ISP $1.50–5/IP, scraper API $0.30–12/1.000 req) — *bài của nhà cung cấp, đối chiếu với [5][7]*: https://dataimpulse.com/blog/proxy-pricing-guide/
[7] Proxidize – Proxy Pricing Index 2026 (giá quảng cáo vs giá thực tế 14 nhà cung cấp): https://proxidize.com/research/proxy-pricing-index-2026/
[8] Stat Proxies – Where Do Residential Proxies Come From? (3 nguồn; Spur: 34% app TV có SDK): https://www.statproxies.com/blog/where-residential-proxies-come-from
[9] Coronium – How Residential Proxies Are Sourced (IPIDEA 01/2026, NetNut 07/2026, white-label): https://www.coronium.io/blog/how-residential-proxies-are-sourced
[10] Help Net Security – Google disrupts IPIDEA (550+ nhóm tấn công, các thương hiệu cùng chủ): https://www.helpnetsecurity.com/2026/01/29/ipidea-proxy-network-disrupted/
[11] SecurityWeek/KPConnect & SC World – IPIDEA: SDK Castar/Earn/Hex/Packet, 600+ app, 3.075 file Windows, ~7.400 server tầng 2: https://www.scworld.com/news/google-disrupts-ipidea-residential-proxy-network-used-in-cybercrime
[12] MobileProxies.org – tóm tắt cảnh báo FBI IC3 03/2026 về SDK proxy: https://mobileproxies.org/blog/how-residential-proxies-are-sourced
