# Đặc Tả Yêu Cầu Phần Mềm (SRS) — Smart Irrigation System IoT

- **Phiên bản:** `v0.2` *(Đặc tả 22 API Endpoints & Luồng nghiệp vụ phục vụ kiểm thử Postman — Sprint 2, `2026-12-26`)*
- **Kế thừa từ:** `SRS v0.1` *(Sprint 1 — Kiến trúc tổng quan & Yêu cầu nghiệp vụ mức Epic)*
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Nguồn đối chiếu Tuần 2:** `Smart-Irrigation-System-IoT/README.md`, `Code/Backend/src/http/routes/*`, `postman/collections/SP2-T01..05`

---

## 1. Tổng quan & Kiến trúc hệ thống
- **Mục tiêu sản phẩm:** Hệ thống tưới cây tự động cho **6 khu vực (`T001`–`T006`)**:
  - **ESP32 / Wokwi** đọc cảm biến độ ẩm đất, nhiệt độ/độ ẩm (DHT22), cảm biến mưa và điều khiển relay/servo tưới độc lập.
  - **Backend Express + TypeScript** giao tiếp với ESP32 qua **Mosquitto MQTT** (`smart-irrigation/.../status` và `.../cmd`), lưu lịch sử và cấu hình tại **PostgreSQL (Neon)**, đồng thời phục vụ **Web Dashboard (Next.js)** & **Mobile App (Expo)** qua **REST API (`/api/...`)** và **WebSocket (`/realtime`)**.
  - **Dịch vụ ngoài tùy chọn:** **Cloudinary** (lưu ảnh zone, dự phòng local `data/uploads`) và **Expo Push / Firebase FCM** (thông báo đẩy).

---

## 2. Yêu cầu chức năng (22 REST API Endpoints — Phân cụm theo `SP2-T01` → `SP2-T05`)

### FR-01: Trạng thái hệ thống & Cấu hình chung (`SP2-T01` — 4 API)
1. `GET /api/health`: Kiểm tra trạng thái kết nối Database (`SELECT 1`) và MQTT (`gateway.connected`). Trả `200` khi sẵn sàng (`ok: true`), hoặc `503` khi mất DB/MQTT; kèm số `devices`, `onlineDevices`, `realtimeClients`.
2. `GET /api/config`: Trả cấu hình vườn mặc định (`esp32-garden-01`), loại đất, ngưỡng mưa, giới hạn thông số (`limits`) và danh sách 6 khu vực (`T001`–`T006`).
3. `GET /api/devices/:deviceId/config`: Trả cấu hình theo `deviceId`; nếu sai `deviceId` trả `404 { "error": "Device not found" }`.
4. `GET /api/devices/:deviceId/config/changes?limit=`: Trả danh sách lịch sử thay đổi ngưỡng tưới của thiết bị, hỗ trợ giới hạn số bản ghi qua `limit`.

### FR-02: Cấu hình đất, Ngưỡng mưa & Gợi ý tưới (`SP2-T02` — 5 API)
1. `PUT /api/devices/:deviceId/config/soil`: Cập nhật loại đất của vườn (`"Đất phù sa"`, `"Đất đỏ bazan"`, `"Đất cát"`); nhập sai trả `400`.
2. `PUT /api/devices/:deviceId/config/rain`: Cập nhật ngưỡng mưa (`40`–`100`); dữ liệu không phải số trả `400`; lưu DB và gửi lệnh `SET_RAIN_THRESHOLD_<value>` qua MQTT.
3. `GET /api/devices/:deviceId/config/advice`: Tính toán và trả về gợi ý ngưỡng tưới cho cả 6 khu vực theo loại đất, nhóm cây, giai đoạn phát triển và telemetry gần nhất.
4. `POST /api/devices/:deviceId/config/advice/apply`: Áp dụng ngưỡng tưới gợi ý cho cả 6 khu vực và đồng bộ xuống thiết bị qua MQTT.
5. `GET /api/devices/:deviceId/config/zones/:zoneId/advice`: Trả về gợi ý tưới cho 1 khu vực (`T001`–`T006`); sai `zoneId` trả `404`.

### FR-03: Quản lý Khu vực (`T001`–`T006`), Hồ sơ cây & Ảnh (`SP2-T03` — 3 API)
1. `PUT /api/devices/:deviceId/config/zones/:zoneId`: Cập nhật ngưỡng bật/dừng (`threshold` `10..90`, `stopThreshold >= threshold + 10`), lưu lượng (`flowLitersPerHour` nguyên `1..200`), lượng nước (`targetLiters` `0.1..20`) bảo đảm thời gian tưới mục tiêu `10–600 giây`, và hồ sơ cây (`name`, `crop`, `group`, `plantedAt`, `harvestDays`, `notes`). Body rỗng hoặc sai validation trả `400`; sai `zoneId`/`deviceId` trả `404`.
2. `POST /api/devices/:deviceId/config/zones/:zoneId/photo`: Upload ảnh khu vực định dạng `image/jpeg`, `image/png`, `image/webp` (tối đa `4mb`); sai định dạng hoặc rỗng trả `400`.
3. `DELETE /api/devices/:deviceId/config/zones/:zoneId/photo`: Xóa ảnh khu vực khỏi DB (`photoUrl: null`) và file lưu trữ.

### FR-04: Telemetry, Lịch sử tưới, Lệnh điều khiển & Realtime (`SP2-T04` — 6 API + WebSocket)
1. `GET /api/devices/:deviceId/telemetry/latest`: Lấy bản ghi cảm biến mới nhất của thiết bị; chưa có dữ liệu trả `404`.
2. `GET /api/devices/:deviceId/telemetry/history?from=&to=&zoneId=&limit=&bucketMs=`: Truy vấn lịch sử cảm biến theo khoảng thời gian (`from < to`, sai trả `400`), hỗ trợ gộp `bucketMs >= 1000`.
3. `GET /api/devices/:deviceId/watering`: Thống kê lượt tưới gần nhất và tổng lượng nước / số lần tưới trong ngày cho 6 zone.
4. `DELETE /api/devices/:deviceId/history?days=`: Xóa dữ liệu lịch sử cũ hơn `days` ngày (`1..365`, sai trả `400`).
5. `GET /api/devices/:deviceId/commands?limit=`: Lấy nhật ký lệnh điều khiển đã gửi xuống thiết bị.
6. `POST /api/devices/:deviceId/commands`: Gửi lệnh điều khiển (`SET_THRESHOLD`, `SET_STOP`, `PUMP_ON`, `PUMP_OFF`, `MODE_AUTO`, `MODE_MANUAL`, `WEATHER_GATE_ON`, `WEATHER_GATE_OFF`) qua MQTT (`202 Accepted`); từ chối bật/tắt bơm khi đang ở chế độ `auto` (`409`).
7. **WebSocket `/realtime`:** Đẩy dữ liệu telemetry, trạng thái thiết bị (`device-status`) và kết quả thực thi lệnh (`command-result`) theo thời gian thực.

### FR-05: Cảnh báo bất thường & Push Notifications (`SP2-T05` — 4 API)
1. `GET /api/devices/:deviceId/push-tokens`: Xem số lượng và nền tảng (`ios`/`android`) push token đã đăng ký.
2. `POST /api/devices/:deviceId/push-tokens`: Đăng ký Expo Push Token hợp lệ và `platform` (`ios`/`android`), sai trả `400`, thành công trả `201`.
3. `DELETE /api/devices/:deviceId/push-tokens`: Hủy đăng ký token (qua query hoặc body; thiếu token trả `400`).
4. `POST /api/devices/:deviceId/notifications/test`: Gửi thông báo kiểm thử tới danh sách token đã đăng ký; chưa có token trả `409`.

---

## 3. Yêu cầu phi chức năng cơ bản (NFR — Baseline Tuần 2)
1. **Nhịp dữ liệu & Hiệu năng:** ESP32 gửi telemetry mỗi `2 giây`; Backend hỗ trợ gom `bucketMs` khi xem lịch sử.
2. **Offline-first:** Khi mất mạng, ESP32 tự tưới theo ngưỡng lưu sẵn trên thiết bị.
3. **An toàn vận hành:** Thời gian tưới mục tiêu nằm trong `10–600 giây`; `stopThreshold - threshold >= 10`; khóa bơm khi bồn cạn hoặc trời mưa.
4. **Giới hạn dữ liệu & Bảo mật:** JSON payload giới hạn `16kb`, ảnh upload tối đa `4mb`, kiểm tra tham số đầu vào tại API router.

---

## 4. Ánh xạ Bộ Test Postman Tuần 2 (`SP2-T01` → `SP2-T05`)
- Toàn bộ 22 endpoints trên đã được lập bộ Postman kiểm thử bước đầu trên nhánh `SP2` (`postman/collections/SP2-T01..05`).
- Việc đối chiếu chi tiết từng dòng code Backend/Frontend ↔ SRS và kiểm thử hiệu năng được lên kế hoạch rà soát đầy đủ ở **Sprint 3**.
