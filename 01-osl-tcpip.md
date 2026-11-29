# 1. CÁC TẦNG MẠNG — OSI & TCP/IP

> Mục tiêu: Hiểu dữ liệu được đóng gói và di chuyển qua mạng như thế nào. Đây là nền tảng để hiểu VPN/Tunnel (vì Tunnel bản chất là "đóng gói một gói tin vào gói tin khác").

## 1.1 Tại sao cần mô hình tầng?
Mạng quá phức tạp để làm 1 khối. Người ta chia thành các **lớp (layer)**, mỗi lớp lo 1 việc, giao tiếp với lớp trên/dưới qua **giao diện (interface)** rõ ràng. Lợi ích:
- Chuẩn hóa: mỗi hãng làm 1 lớp, miễn tuân thủ giao diện là nói chuyện được với nhau.
- Dễ debug: lỗi ở lớp nào, sửa lớp đó.

## 1.2 Mô hình OSI 7 lớp (lý thuyết chuẩn — ISO 7498)

Xem sơ đồ: `diagrams/osi-tcpip.svg`

| Lớp | Tên | Chức năng | Đơn vị dữ liệu | Ví dụ giao thức |
|-----|-----|-----------|----------------|-----------------|
| 7 | Application | Giao tiếp trực tiếp với ứng dụng người dùng | **Data/Message** | HTTP, HTTPS, DNS, SMTP, SSH, FTP, DHCP |
| 6 | Presentation | Mã hoá, nén, chuyển đổi định dạng (JSON↔binary, TLS thực tế nằm gần đây) | Data | TLS/SSL, JPEG, gzip |
| 5 | Session | Quản lý phiên (mở/đóng/tái lập phiên) | Data | NetBIOS, RPC, SOCKS |
| 4 | Transport | Truyền tin cậy giữa 2 tiến trình; phân mảnh; điều khiển luồng | **Segment** | TCP, UDP, QUIC, SCTP |
| 3 | Network | Định tuyến, địa chỉ logic (IP), tìm đường đi | **Packet** | IPv4, IPv6, ICMP, BGP, OSPF |
| 2 | Data Link | Truyền frame tin cậy trong 1 LAN; địa chỉ vật lý MAC; phát hiện lỗi | **Frame** | Ethernet, Wi-Fi (802.11), PPP, ARP |
| 1 | Physical | Truyền bit thật sự qua môi trường vật lý | **Bit** | Cáp đồng, cáp quang, sóng radio, cổng RJ45 |

### Nguyên lý "đóng gói" (Encapsulation)
Khi gửi, dữ liệu đi **từ trên xuống**:
```
Ứng dụng (Data)
  → Transport: thêm TCP header  → Segment
    → Network: thêm IP header   → Packet
      → Data Link: thêm Ethernet header + trailer → Frame
        → Physical: chuyển thành tín hiệu điện/sóng → Bit
```
Khi nhận, đi **từ dưới lên**, mỗi lớp bóc header của mình (decapsulation) rồi đẩy lên lớp trên.

```mermaid
flowchart TD
    A[App: Data] --> B[Transport: +TCP header = Segment]
    B --> C[Network: +IP header = Packet]
    C --> D[Data Link: +Ethernet header = Frame]
    D --> E[Physical: Bit trên dây/sóng]
```

## 1.3 Mô hình TCP/IP (thực tế dùng trên Internet)
TCP/IP chỉ có **4 lớp** (một số sách chia 5, tách Physical riêng):

| TCP/IP | Tương đương OSI | Ghi chú |
|--------|-----------------|---------|
| Application | L5+L6+L7 | HTTP, DNS, TLS... |
| Transport | L4 | TCP / UDP |
| Internet | L3 | IP |
| Link / Network Access | L1+L2 | Ethernet, Wi-Fi |

> ⚠️ **SAI LẦM PHỔ BIẾN:** "OSI là cái Internet dùng." → Sai. Internet dùng **TCP/IP**. OSI chỉ là mô hình tham chiếu để học/hệ thống hoá. Khi làm việc thực tế (cấu hình router, VPN), tư duy theo TCP/IP (IP + TCP/UDP + ứng dụng) là đủ và thực dụng hơn.

## 1.4 Hai giao thức vận chuyển (Transport) quan trọng nhất

### TCP — Tin cậy, có kết nối
- Thiết lập kết nối 3 bước (three-way handshake: SYN → SYN-ACK → ACK).
- Đảm bảo: đến đủ, đúng thứ tự, không trùng, phát hiện mất (timeout/retransmit).
- Có điều khiển luồng & tắc nghẽn (flow/congestion control).
- Chậm hơn UDP một chút, nhưng "không rơi gói".
- Dùng cho: Web (HTTP), Email (SMTP), SSH, File transfer (FTP).

### UDP — Nhanh, không tin cậy, không kết nối
- Gửi là xong, không bắt tay, không đảm bảo đến.
- Rất nhẹ, độ trễ thấp.
- Dùng cho: DNS query, video/voice (VoIP, streaming), **VPN (WireGuard/OpenVPN UDP mode)**, game.

> ⚠️ **SAI LẦM:** "UDP là tồi vì hay rơi gói." → Sai góc nhìn. UDP rơi gói *có chủ ý* để lấy độ trễ thấp; ứng dụng tự xử lý độ tin cậy nếu cần (như QUIC, WireGuard tự có mã hoá + chống phát lại).

## 1.5 Cổng (Port) & Socket
- **Port (0–65535):** định danh ứng dụng bên trong 1 máy. Ví dụ: 22=SSH, 53=DNS, 80=HTTP, 443=HTTPS, 51820=WireGuard, 1194=OpenVPN.
- **Socket = (IP : Port)** — điểm cuối giao tiếp. Một kết nối TCP = 4 tuple: (src IP, src port, dst IP, dst port).

## 1.6 Gói tin thực tế (Packet anatomy)
```
[Ethernet header][IP header][TCP/UDP header][Payload dữ liệu][Ethernet trailer]
                    └── src/dst IP     └── src/dst Port
```
- **MTU (Maximum Transmission Unit):** kích thước frame lớn nhất (Ethernet = 1500 byte). Quan trọng khi làm VPN (sẽ có ở phần nâng cao).

## 1.7 Bài tập tự kiểm tra
1. Khi bạn gõ `https://example.com`, gói tin đi qua những lớp nào? (Gợi ý: DNS trước → TCP handshake → TLS → HTTP)
2. Sự khác biệt giữa MAC và IP là gì? (MAC = trong 1 LAN; IP = định tuyến toàn cầu)
3. Tại sao VPN thường chạy trên UDP? (độ trễ thấp, không cần bắt tay nặng)

→ Tiếp theo: **`02-network-admin.md`** (IP, subnet, NAT, routing, DNS, firewall).
