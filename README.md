# Enterprise Branch Network & Centralized Wireless Deployment

Dự án mô phỏng hệ thống mạng doanh nghiệp đa chi nhánh tích hợp kết nối Internet, đường truyền WAN, phân hoạch VLAN, dịch vụ mạng lõi và quản lý Wi-Fi tập trung trên **Cisco Packet Tracer**.

## 1. Tổng quan Kiến trúc

Hệ thống mô phỏng một mạng doanh nghiệp hoàn chỉnh gồm 4 phân vùng chính:
- **Khối Internet:** `Server-Internet`, `Router-ISP`, `Cloud-PT`, `Cable Modem-PT` (mô phỏng đường truyền ISP cấp phát DHCP và định tuyến ra ngoài qua `NAT Overload`).
- **Trụ sở chính (HQ):** `R-Edge` đóng vai trò Router biên (`Router-on-a-Stick`, `DHCP Server`, `NAT`, `ACL`) kết nối xuống `SW-Core`.
- **Chi nhánh (Branch):** `R-Branch` và `PC-Branch` kết nối về trụ sở qua đường truyền `Serial DCE` sử dụng `Static Routing`.
- **Hệ thống Wireless tập trung:** `WLC-3504` quản lý `LAP-PT` thông qua giao thức `CAPWAP`, phát đồng thời 2 SSID riêng biệt cho nhân viên và khách.

![Topology Diagram](./Enterprise Branch Network & Centralized Wireless Deployment.png)

---

## 2. Quy hoạch IP & VLAN

| VLAN | Tên | Dải mạng | Gateway | Mục đích / Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| **10** | `CORP` | `192.168.10.0/24` | `192.168.10.1` | Mạng nội bộ nhân viên (`PC-NV`, `Corp-WiFi`) |
| **20** | `GUEST` | `192.168.20.0/24` | `192.168.20.1` | Mạng khách (`Guest-WiFi`), bị chặn truy cập VLAN 10 và 99 |
| **99** | `MGMT` | `192.168.99.0/24` | `192.168.99.1` | Quản trị thiết bị (`WLC-3504`: `.2`, `LAP-PT`: `.11`), Native VLAN |
| **-** | `WAN ISP` | `203.113.10.0/24` | `203.113.10.1` | Kết nối `R-Edge` (`g0/1`) ra `Router-ISP` |
| **-** | `WAN Branch` | `10.0.0.0/30` | `10.0.0.1` | Đường truyền Serial giữa `R-Edge` và `R-Branch` |
| **-** | `Branch LAN` | `192.168.50.0/24` | `192.168.50.1` | Mạng nội bộ chi nhánh (`PC-Branch`) |

---

## 3. Các công nghệ & Cơ chế vận hành

- **Định tuyến & NAT:**
  - `Router-on-a-Stick` trên `R-Edge` (`g0/0.10`, `g0/0.20`, `g0/0.99`) định tuyến giữa các VLAN nội bộ.
  - `Static Routing` kết nối hai chiều giữa mạng trụ sở chính (HQ) và mạng chi nhánh (Branch).
  - `NAT Overload (PAT)` trên cổng WAN `g0/1` cho phép toàn bộ thiết bị trong các VLAN truy cập Internet.
- **Chuyển mạch (Switching):**
  - Cấu hình `802.1Q Trunking` với `Native VLAN 99` trên các cổng nối `R-Edge`, `WLC-3504` và `LAP-PT` để tách biệt lưu lượng dữ liệu và quản trị.
- **Dịch vụ mạng lõi:**
  - `DHCP Server` trên `R-Edge` cấp IP tự động cho các VLAN (loại trừ dải `.1` – `.10` cho IP tĩnh).
  - Tích hợp `Option 43` (`option 43 ip 192.168.99.2`) giúp `LAP-PT` tự động tìm và đăng ký với `WLC-3504`.
- **Wireless tập trung (`WLC-3504`):**
  - Quản trị tập trung qua giao diện web `https://192.168.99.2`.
  - Tạo Interface riêng cho VLAN 10 và VLAN 20 trên Controller.
  - Phát 2 SSID: `Corp-WiFi` (VLAN 10) và `Guest-WiFi` (VLAN 20), bảo mật **WPA2-Personal**.
- **Bảo mật:**
  - Áp dụng `Extended ACL` (`BLOCK_GUEST`) trên sub-interface `g0/0.20` nhằm cô lập hoàn toàn mạng khách khỏi VLAN 10 và VLAN 99.

---

## 4. Kết quả kiểm thử

- [x] `PC-NV`, `Laptop-PT` (`Corp-WiFi`) nhận IP `192.168.10.x` và truy cập Internet thành công.
- [x] `Smartphone-PT` (`Guest-WiFi`) nhận IP `192.168.20.x`, vào được Internet nhưng bị chặn ping tới `192.168.10.0/24` và `192.168.99.0/24`.
- [x] `R-Edge` ping thông tới `WLC-3504` (`192.168.99.2`), `LAP-PT` (`192.168.99.11`) và `PC-Branch` (`192.168.50.x`).
- [x] Truy cập thành công giao diện quản trị web của `WLC-3504` tại `https://192.168.99.2`.
