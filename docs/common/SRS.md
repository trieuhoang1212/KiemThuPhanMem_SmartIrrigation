# Đặc Tả Yêu Cầu Phần Mềm (SRS) — Smart Irrigation System IoT

- **Phiên bản:** `v1.1` *(Đã rà soát Kiến trúc, NFR & FR-01 trong `SP3-T01` — `2026-12-31`)*
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Nguồn đối chiếu:** `Smart-Irrigation-System-IoT/README.md`, `Code/Backend/src/*`, `Code/Frontend/README.md`

---

## 1. Tổng quan & Kiến trúc hệ thống

- **Mục tiêu sản phẩm:** Hệ thống tưới cây tự động 6 khu vực (`T001`–`T006`), ESP32 đọc cảm biến và điều khiển tưới độc lập; Backend Express cung cấp REST API + WebSocket realtime và lưu PostgreSQL (Neon); Web (Next.js) và Mobile (Expo) dùng để giám sát, cấu hình và điều khiển từ xa.
- **Luồng thành phần chính:**
  - `ESP32 / Wokwi` ↔ `Mosquitto MQTT` (`smart-irrigation/.../status` và `.../cmd`) ↔ `Backend Express` ↔ `PostgreSQL (Neon)`
  - `Backend Express` ↔ `Web Dashboard` & `Mobile App` qua **REST (`/api/...`)** và **WebSocket (`/realtime`)**
  - Dịch vụ ngoài tùy chọn: **Cloudinary** (lưu ảnh zone; thiếu cấu hình thì lưu local `data/uploads`, phục vụ qua `/uploads` với `maxAge: 7d, immutable`).
  - **Đồng bộ & Dọn dữ liệu định kỳ:** `realtime/sync.ts` áp dụng `SYNC_COOLDOWN_MS = 10_000` (10 giây/khóa) để tránh lặp lệnh đồng bộ MQTT khi telemetry về mỗi 2 giây; `retention.ts` chạy `pruneHistory` lúc khởi động và lặp mỗi 24 giờ.

---

## 2. Yêu cầu chức năng (Functional Requirements — 22 API Endpoints)

### FR-01: Trạng thái hệ thống & Cấu hình chung (`SP3-T01`)
1. `GET /api/health` (`src/server.ts`): Kiểm tra `SELECT 1` trên PostgreSQL và trạng thái kết nối MQTT (`gateway.connected`). Trả `200` khi cả hai sẵn sàng (`ok: true`), ngược lại trả `503` (`ok: false`). Kèm `devices`, `onlineDevices`, `realtimeClients` (ẩn thông tin nhạy cảm DB URL).
2. `GET /api/config` (`src/http/routes/config.ts`, `src/http/config-view.ts`): Trả cấu hình thiết bị mặc định (`DEFAULT_DEVICE_ID = esp32-garden-01`), `soil`, `rainThreshold`, `limits` (12 trường) và đủ 6 zone `T001`–`T006`. Lưu ý: `zones[].crop` lấy từ `zone_profiles.description` khi có hồ sơ, và `plantedAt`, `harvestDays`, `notes` chỉ xuất hiện khi zone có bản ghi trong `zone_profiles`.
3. `GET /api/devices/:deviceId/config`: Kiểm tra `:deviceId` qua `router.param("deviceId")` (`src/http/router.ts`); sai trả `404 { "error": "Device not found" }`, đúng trả JSON cấu hình thiết bị (`buildDeviceConfig`). Route không khớp khác trả `404 { "error": "Not found" }`.
4. `GET /api/devices/:deviceId/config/changes?limit=`: Trả lịch sử đổi ngưỡng từ `zone_setting_changes` *(chỉ ghi nhận khi `threshold` hoặc `stopThreshold` thay đổi)*, sắp xếp `changed_at DESC`; `limit` không hợp lệ/rỗng (`queryNumber` trả `undefined`) fallback về `50`, còn giá trị số được clamp trong `[1, 500]` (ví dụ `0` hoặc `-5` → `1`, `9999` → `500`, vẫn trả `200`).

### FR-02: Cấu hình đất, Ngưỡng mưa & Gợi ý tưới (`SP3-T02`)
1. `PUT /api/devices/:deviceId/config/soil`: Chỉ chấp nhận `soil` thuộc `["Đất phù sa", "Đất đỏ bazan", "Đất cát"]` (`src/garden-settings-repository.ts`); sai trả `400 { "error": "soil is not supported" }`.
2. `PUT /api/devices/:deviceId/config/rain`: `threshold` phải là số hữu hạn (`typeof threshold === "number" && Number.isFinite(threshold)`), sai trả `400 { "error": "threshold must be a number" }`; lưu DB sau khi clamp `[40, 100]` và publish MQTT `SET_RAIN_THRESHOLD_<value>`.
3. `GET /api/devices/:deviceId/config/advice`: Tính gợi ý ngưỡng tưới cho cả 6 zone dựa trên nhóm cây, loại đất, giai đoạn sinh trưởng và telemetry mới nhất (`<= 30 phút`, `src/zone-advice.ts`).
4. `POST /api/devices/:deviceId/config/advice/apply`: Áp dụng ngưỡng gợi ý (`suggestedThreshold`, `stopThreshold = min(100, threshold + 20)`) cho cả 6 zone vào DB và publish MQTT `SET_THRESHOLD_<zoneId>_<value>`.
5. `GET /api/devices/:deviceId/config/zones/:zoneId/advice`: Trả gợi ý cho 1 zone; `zoneId` ngoài `T001`–`T006` trả `404 { "error": "Zone not found" }`.

### FR-03: Quản lý Khu vực (`T001`–`T006`), Hồ sơ cây & Ảnh (`SP3-T03`)
1. `PUT /api/devices/:deviceId/config/zones/:zoneId` (`src/http/routes/zones.ts`):
   - `zoneId` hợp lệ: `T001`–`T006` (sai trả `404`). Body rỗng không có trường hợp lệ trả `400`.
   - `threshold` (clamp `10..90`), `stopThreshold` (phải nằm trong `[threshold + 10, 100]`).
   - `flowLitersPerHour`: **số nguyên** `1..200`; `targetLiters`: số `0.1..20`. Khi cập nhật thông số nước, `round(targetLiters / flowLitersPerHour * 3600)` bắt buộc thuộc `[10, 600]` giây (kiểm tra trước khi ghi DB).
   - Hồ sơ cây: `name` (`1–60` ký tự), `crop` (`<= 160`), `group` (thuộc `CROP_GROUPS`), `plantedAt` (số `>= 0` hoặc `null`), `harvestDays` (số nguyên `1..365` hoặc `null`), `notes` (`<= 500`).
   - Ghi DB xong sẽ đồng bộ MQTT (`SET_THRESHOLD_`, `SET_STOP_`, `SET_FLOW_`, `SET_TARGET_`).
2. `POST /api/devices/:deviceId/config/zones/:zoneId/photo`: Nhận raw body `image/jpeg`, `image/png`, `image/webp` tối đa `4mb`; rỗng hoặc sai định dạng trả `400`. Lưu Cloudinary hoặc `data/uploads`, xoá ảnh local cũ nếu có.
3. `DELETE /api/devices/:deviceId/config/zones/:zoneId/photo`: Gỡ ảnh ở DB (`photoUrl: null`) và xoá file local / Cloudinary.

### FR-04: Telemetry, Lịch sử tưới, Lệnh điều khiển & Realtime (`SP3-T04`)
1. `GET /api/devices/:deviceId/telemetry/latest` (`src/http/routes/telemetry.ts`): Trả snapshot mới nhất trong RAM; chưa có dữ liệu trả `404 { "error": "Telemetry not available" }`.
2. `GET /api/devices/:deviceId/telemetry/history?from=&to=&zoneId=&limit=&bucketMs=`: `from >= to` trả `400`; `zoneId` sai trả `400`; `bucketMs` tối thiểu `1000` (mặc định `(to - from) / 500`).
3. `GET /api/devices/:deviceId/watering`: Tổng hợp lượt tưới gần nhất và tổng lít / số lần tưới trong ngày hôm nay cho cả 6 zone.
4. `DELETE /api/devices/:deviceId/history?days=`: `days` phải là số nguyên `1..365` (sai trả `400`), xóa dữ liệu cũ hơn `days` ngày.
5. `GET /api/devices/:deviceId/commands?limit=` (`src/http/routes/commands.ts`): Nhật ký lệnh của thiết bị.
6. `POST /api/devices/:deviceId/commands`:
   - Hỗ trợ: `SET_THRESHOLD`, `SET_STOP` (cần `zoneId`, `value`), `PUMP_ON`, `PUMP_OFF` (có hoặc không có `zoneId`), `MODE_AUTO`, `MODE_MANUAL`, `WEATHER_GATE_ON`, `WEATHER_GATE_OFF`.
   - `PUMP_ON` / `PUMP_OFF` khi thiết bị đang ở mode `auto` trả `409 { "error": "Pump control requires manual mode" }`.
   - Lệnh gửi MQTT thành công trả `202` kèm `commandId` và theo dõi xác nhận qua telemetry trong `12 giây` (`timeout` nếu quá hạn). Nếu MQTT lỗi: `SET_THRESHOLD`/`SET_STOP` đã lưu DB vẫn trả `202` (`appliedRemotely: false`), các lệnh khác trả `503`.
7. **WebSocket `/realtime`:** Push 3 loại message JSON: `telemetry`, `device-status`, `command-result`; ping heartbeat mỗi `30 giây`.

### FR-05: Cảnh báo bất thường & Push Notifications (`SP3-T05`)
1. `GET /api/devices/:deviceId/push-tokens` (`src/http/routes/push.ts`): Trả `count` và danh sách `platforms` đã đăng ký.
2. `POST /api/devices/:deviceId/push-tokens`: Kiểm tra Expo push token hợp lệ (`Expo.isExpoPushToken`) và `platform` thuộc `ios` | `android` (sai trả `400`), lưu DB và trả `201`.
3. `DELETE /api/devices/:deviceId/push-tokens`: Nhận `token` từ query hoặc body (thiếu trả `400`), xoá token khỏi DB.
4. `POST /api/devices/:deviceId/notifications/test`: Gửi thông báo thử tới các token đã đăng ký; nếu chưa có token trả `409 { "error": "No push tokens registered" }`.
5. **Cảnh báo tự động (`src/alerts.ts`):** Đổi mode Auto/Manual, dự báo/bắt đầu/tạnh mưa, bồn cạn/sắp cạn (`<= 25%`)/đầy (`>= 90%`), nắng gắt (`>= 37°C`), thiếu ẩm/bắt đầu tưới, tưới xong, khóa an toàn (`over`), thiết bị offline (`> 6000ms` không telemetry live)/online lại — có cơ chế cooldown chống spam.

---

## 3. Yêu cầu phi chức năng (NFR)
1. **Hiệu năng (Performance):**
   - Telemetry từ ESP32 gửi nhịp `2 giây/mẫu`; Backend lưu DB `5 giây/mẫu` để tối ưu tải PostgreSQL và hỗ trợ gộp `bucketMs` cho chart dài ngày.
   - Các REST API đọc cấu hình/trạng thái phản hồi nhanh, ổn định dưới tải đồng thời (kiểm thử đo P95 & Error % trong Sprint 3).
2. **Độ tin cậy & Offline-first:**
   - Mất Internet thì ESP32 vẫn tự tưới theo ngưỡng lưu trong NVS; Backend restart vẫn khôi phục `latest_telemetry` và tự đánh dấu `timeout` cho lệnh pending cũ.
3. **An toàn vận hành:**
   - Thời gian tưới mục tiêu giới hạn `10–600 giây` (firmware tự ngắt tối đa `10 phút`, nghỉ cooldown `2 phút`); khoảng cách `stopThreshold - threshold >= 10`; chặn bơm khi bồn cạn hoặc Weather Gate kích hoạt khi mưa.
4. **Bảo mật & Giới hạn dữ liệu:**
   - CORS chỉ cho phép `WEB_ORIGIN` và `localhost`/`127.0.0.1`; JSON body giới hạn `16kb` (JSON lỗi trả `400 { "error": "Invalid JSON body" }`); ảnh upload giới hạn `4mb` (`JPEG/PNG/WebP`, vượt giới hạn trả `413 { "error": "Internal server error" }`) và chống path traversal khi xoá file; `DB_RETENTION_DAYS` bắt buộc là số nguyên dương `> 0` (mặc định `30`), tự dọn lịch sử (`telemetry_samples` cascade `telemetry_zone_samples`, `command_log`, `zone_setting_changes`, `watering_runs`) nhưng giữ nguyên `push_tokens`, `zone_settings`, `zone_profiles`, `garden_settings`, `latest_telemetry`.

---

## 4. Ma trận đối chiếu chung (Kiểm thử Sprint 3)
- Tổng số REST API: **22 endpoints** (chia 5 cụm `SP3-T01` → `SP3-T05`).
- Nhiệm vụ Tuần 3 của từng thành viên: đối chiếu từng mục FR/NFR ở trên với **Code Backend/Frontend thực tế** và **Bộ test Postman (Functional + Performance)** tại [srs-review-checklist.md](../week3/tasks/srs-review-checklist.md).
