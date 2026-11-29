# 📘 TỔNG QUAN & LỘ TRÌNH HỌC: TẦNG MẠNG → QUẢN TRỊ MẠNG → VPN / TUNNEL → XÂY TOOL MẠNG

Bộ tài liệu này được thiết kế theo nguyên tắc **"tinh gọn nhưng đầy đủ nguyên lý cốt lõi"**, ưu tiên kiến thức chuẩn (RFC, chuẩn công nghiệp) đã được đối chiếu, tránh các "hội thoại sai lệch" hay truyền miệng không có căn cứ.

> 🎯 Mục tiêu cuối: Bạn hiểu rõ dữ liệu đi qua mạng như thế nào → tự dựng được VPN/Tunnel riêng → có nền tảng để đóng gói thành công cụ/dịch vụ mạng khởi nghiệp.

---

## 🗺️ Lộ trình học (đọc theo thứ tự)

| STT | File | Nội dung | Trình độ |
|-----|------|----------|----------|
| 0 | `00-index.md` | Bạn đang đọc: lộ trình + tư duy hệ thống | — |
| 1 | `01-osl-tcpip.md` | Mô hình OSI 7 lớp & TCP/IP, encapsulation, đơn vị dữ liệu | Cơ bản |
| 2 | `02-network-admin.md` | IP, subnet (CIDR), NAT, routing, DNS, DHCP, firewall, ports | Cơ bản–TB |
| 3 | `03-vpn-tunnel-tong-quan.md` | VPN là gì, Tunnel là gì, phân loại, bảng so sánh, khi nào dùng gì | Cơ bản |
| 4 | `04-wireguard.md` | WireGuard: setup A→Z, site-to-site, bảo mật, tuning | Trung bình–Nâng cao |
| 5 | `05-openvpn.md` | OpenVPN: PKI, tun/tap, cấu hình server/client | Trung bình |
| 6 | `06-tunnels-thuc-te.md` | SSH tunnel, Cloudflare Tunnel, ngrok, frp (reverse tunnel) | Trung bình |
| 7 | `07-nang-cao.md` | Mesh VPN (Tailscale/Headscale), NAT traversal, MTU/MSS, kill switch, troubleshooting | Nâng cao |
| 8 | `08-tool-khoi-nghiep.md` | Cơ chế tạo tool/dịch vụ mạng để khởi nghiệp (ZTNA, SaaS, stack) | Khởi nghiệp |

---

## 🧠 Tư duy cốt lõi (đọc trước khi vào chi tiết)

1. **Mọi thứ trên mạng đều là "gói tin" (packet) được đóng gói từng lớp.**
   - Ứng dụng → đóng thành phân đoạn (segment) → đóng thành gói (packet) → đóng thành khung (frame) → truyền thành bit trên dây/sóng.
   - Quá trình này gọi là **encapsulation**; khi đến nơi nó **decapsulation** ngược lại.

2. **VPN = mã hoá + tunnel (đường hầm).**
   - *Tunnel* là kỹ thuật "bọc" gói tin này vào gói tin khác (encapsulation) để đưa qua mạng công cộng.
   - *VPN* dùng tunnel + mã hoá để tạo mạng riêng ảo an toàn trên hạ tầng công cộng.

3. **Hiểu đúng "địa chỉ" và "cổng":**
   - **IP** = địa chỉ nhà (xác định máy).
   - **Port** = số phòng trong nhà (xác định ứng dụng/service).
   - **MAC** = địa chỉ vật lý của card mạng (chỉ có nghĩa trong 1 phân đoạn LAN).

4. **Quản trị mạng = kiểm soát 3 việc:** Ai được vào (firewall/ACL), Đi đường nào (routing), Tên gì thành IP (DNS).

5. **Nguyên tắc vàng bảo mật:** Mặc định từ chối (default-deny), mã hoá đầu cuối (end-to-end), không tin mạng (zero-trust).

---

## 📐 Sơ đồ minh hoạ có sẵn
- `diagrams/osi-tcpip.svg` — sơ đồ 7 lớp OSI + ánh xạ TCP/IP
- `diagrams/vpn-flow.svg` — luồng dữ liệu qua tunnel VPN
- `diagrams/topology.svg` — các mô hình topology VPN (remote-access / site-to-site / mesh)

> 💡 Mẹo: Mở file `.svg` hoặc `.md` trong trình xem để xem sơ đồ. Các file `.md` cũng chứa sơ đồ Mermaid (xem tốt trên GitHub / VS Code).

---

## ✅ Cách dùng bộ tài liệu
- Đọc tuần tự 1→8. Mỗi file có **nguyên lý → thực hành → lệnh mẫu → cảnh báo sai lầm thường gặp**.
- Phần "⚠️ SAI LẦM PHỔ BIẾN" trong mỗi bài giúp bạn không học nhầm.
- Sau khi xong phần 4–7, bạn có thể tự dựng VPN/Tunnel thật. Phần 8 hướng dẫn đóng gói thành sản phẩm.

Bắt đầu từ **`01-osl-tcpip.md`**.
