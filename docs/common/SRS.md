# Đặc Tả Yêu Cầu Phần Mềm (SRS) — Smart Irrigation System IoT

- **Phiên bản:** `v0.1` *(Bản nháp tổng quan hệ thống — Sprint 1, `2026-12-19`)*
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Nguồn đối chiếu Tuần 1:** `Smart-Irrigation-System-IoT/README.md`, `Code/Backend/README.md`, `Code/Frontend/README.md`

---

## 1. Giới thiệu & Mục tiêu sản phẩm
- **Tên hệ thống:** Smart Irrigation System *(Hệ thống tưới cây tự động, tự chủ tại thiết bị)*.
- **Mục tiêu:** Cho phép **ESP32 / Wokwi** tự đọc cảm biến môi trường (độ ẩm đất 6 khu vực `T001`–`T006`, nhiệt độ/độ ẩm không khí DHT22, cảm biến mưa) và tự động đóng/ngắt tưới theo ngưỡng lưu trên thiết bị; đồng thời cung cấp **Web Dashboard (Next.js)** và **Mobile App (Expo)** để người dùng theo dõi, cấu hình và điều khiển từ xa.

---

## 2. Kiến trúc hệ thống tổng quan
Hệ thống gồm 4 khối thành phần chính và 2 dịch vụ mở rộng:
1. **Thiết bị IoT (`ESP32 / Wokwi`):** Đọc 6 cảm biến đất, cảm biến mưa, DHT22, mực nước bồn chứa; điều khiển relay/servo bơm và màn hình LCD.
2. **Message Broker (`Mosquitto MQTT`):** Kênh truyền bất đồng bộ 2 chiều giữa ESP32 và Backend (`status` / `cmd`).
3. **Backend Server (`Node.js 22 + Express + TypeScript + WebSocket`):** Tiếp nhận telemetry từ MQTT, lưu trữ vào **PostgreSQL (Neon)**, cung cấp REST API và WebSocket realtime cho Web/Mobile.
4. **Client UI (`Web Dashboard Next.js` & `Mobile App Expo`):** Hiển thị trạng thái realtime, biểu đồ lịch sử, chỉnh ngưỡng từng zone và gửi lệnh điều khiển.
5. **Dịch vụ ngoài tùy chọn:** **Cloudinary** (lưu ảnh cây trồng theo khu vực) và **Firebase FCM / Expo Push** (thông báo đẩy).

---

## 3. Yêu cầu chức năng mức tổng quan (Epic / High-level FR)

| Mã Epic | Nhóm chức năng | Mô tả yêu cầu người dùng |
| :--- | :--- | :--- |
| **FR-01** | **Trạng thái hệ thống & Cấu hình vườn** | Kiểm tra tình trạng hoạt động của Backend/Database/MQTT; xem cấu hình tổng thể của thiết bị và 6 khu vực `T001`–`T006`. |
| **FR-02** | **Quản lý loại đất, ngưỡng mưa & gợi ý tưới** | Chọn loại đất của vườn, cài đặt ngưỡng mưa tự ngắt và tính toán ngưỡng tưới gợi ý phù hợp từng loại cây. |
| **FR-03** | **Quản lý Khu vực (`T001`–`T006`), hồ sơ cây & ảnh** | Tùy chỉnh ngưỡng bật/tắt tưới, lưu lượng/lượng nước mục tiêu, thông tin cây trồng và ảnh đại diện của từng khu vực. |
| **FR-04** | **Giám sát Telemetry, lịch sử tưới & điều khiển bơm** | Xem dữ liệu cảm biến theo thời gian thực (`2 giây/mẫu`), tra cứu biểu đồ lịch sử, thống kê tưới trong ngày và bật/tắt bơm hoặc đổi chế độ Auto/Manual. |
| **FR-05** | **Cảnh báo & Thông báo đẩy (Push Notifications)** | Đăng ký thiết bị nhận thông báo khi bồn cạn, trời mưa, nắng gắt, mất kết nối hoặc hoàn tất tưới. |

---

## 4. Yêu cầu phi chức năng ban đầu (NFR — Baseline Tuần 1)
1. **Tính sẵn sàng & Offline-first:** Mất Internet/MQTT, ESP32 vẫn tự tưới theo ngưỡng lưu trong NVS.
2. **Thời gian thực:** Nhịp cập nhật telemetry mỗi `2 giây/mẫu` qua MQTT + WebSocket.
3. **Khả năng cài đặt & vận hành nhóm:** Mã nguồn Frontend và Backend phải cài đặt và khởi chạy được trên máy cá nhân của toàn bộ thành viên nhóm (`5/5` máy trong Tuần 1).

---

## 5. Phạm vi hoàn thành trong Sprint 1 (`2026-12-14` → `2026-12-19`)
- Hoàn tất tổng hợp mô tả tổng quan hệ thống, sơ đồ kiến trúc 4 khối và 5 nhóm chức năng chính (`FR-01` → `FR-05`) làm cơ sở đọc hiểu sản phẩm cho Tuần 1.
- Xác nhận `5/5` thành viên đã pull code từ repo và cài đặt, khởi chạy thành công môi trường phát triển trên máy cá nhân.
