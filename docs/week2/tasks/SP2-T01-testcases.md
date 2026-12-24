# Testcases `SP2-T01` — Health & Garden Config

- **Task ID:** `SP2-T01`
- **Assignee:** Nguyễn Hoàng Triều (Leader)
- **Branch:** `feat/SP2-T01-postman-health-config`
- **Postman Collection:** [SP2-T01 - Health & Garden Config.postman_collection.json](../../../postman/collections/SP2-T01%20-%20Health%20&%20Garden%20Config.postman_collection.json)
- **Postman Environment:** [Smart Irrigation - Local.postman_environment.json](../../../postman/environments/Smart%20Irrigation%20-%20Local.postman_environment.json)
- **Source Backend đã đọc:**
  - `Smart-Irrigation-System-IoT/Code/Backend/src/server.ts` (`GET /api/health`)
  - `Smart-Irrigation-System-IoT/Code/Backend/src/http/router.ts` (validate `:deviceId`)
  - `Smart-Irrigation-System-IoT/Code/Backend/src/http/routes/config.ts` (`/api/config`, `/api/devices/:deviceId/config`, `/api/devices/:deviceId/config/changes`)
  - `Smart-Irrigation-System-IoT/Code/Backend/src/http/config-view.ts` (`buildDeviceConfig`)
  - `Smart-Irrigation-System-IoT/Code/Backend/src/http/query.ts` (`queryNumber`)
  - `Smart-Irrigation-System-IoT/Code/Backend/src/zone-settings-repository.ts` (`listZoneSettingChanges`)

---

## 1. Phân tích logic Backend cốt lõi

1. **`GET /api/health`** (`src/server.ts:53-70`):
   - Chạy `SELECT 1` trên PostgreSQL pool và kiểm tra `gateway.connected` (MQTT).
   - `ok = database && gateway.connected`. Nếu `ok === true` trả HTTP `200`, ngược lại trả HTTP `503`.
   - Payload luôn gồm: `ok`, `mqtt`, `database: { ok, driver: "postgres", url }`, `devices`, `onlineDevices`, `realtimeClients`.
2. **`GET /api/config`** (`src/http/routes/config.ts:19-21`):
   - Gọi `buildDeviceConfig(gardenConfig.deviceId)` với `DEFAULT_DEVICE_ID` (`esp32-garden-01`).
   - Kết hợp `gardenConfig`, `zone_settings`, `zone_profiles`, `garden_settings` (`soil`, `rainThreshold`) và object `limits` (`thresholdMin: 10`, `thresholdMax: 90`, `stopOffset: 20`, `minRunSeconds: 10`, `maxRunSeconds: 600`, `flowMin: 1`, `flowMax: 200`, `targetMin: 0.1`, `targetMax: 20`, `rainMin: 40`, `rainMax: 100`, `rainWarnOffset: 20`) cùng 6 zone `T001`–`T006`.
3. **`GET /api/devices/:deviceId/config`** (`src/http/router.ts:13-19`, `src/http/routes/config.ts:23-25`):
   - `router.param("deviceId")` kiểm tra `value !== gardenConfig.deviceId` → trả ngay `404 { "error": "Device not found" }`.
   - Nếu hợp lệ, trả JSON cấu hình tương tự `/api/config`.
4. **`GET /api/devices/:deviceId/config/changes?limit=`** (`src/http/routes/config.ts:139-145`, `src/zone-settings-repository.ts:249-280`):
   - `:deviceId` sai trả `404 { "error": "Device not found" }`.
   - `limit` đọc qua `queryNumber(request.query.limit)`: rỗng hoặc không phải số (`abc`) → `undefined` → mặc định `50`; nếu là số thì clamp trong `[1, 500]`.
   - Trả `200 { deviceId, changes: [...] }` sắp xếp `changed_at DESC`.

---

## 2. Bảng Testcase & Kết quả thực thi

| Key | Endpoint | Điều kiện / Input | Kết quả mong đợi (Expected) | Kết quả thực tế (Actual) | Trạng thái | Ngày chạy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-SP2-T01-01** | `GET /api/health` | PostgreSQL & MQTT đều kết nối | `200 OK`; `ok: true`, `mqtt: true`, `database.ok: true`, `database.driver: "postgres"`, có `devices`, `onlineDevices`, `realtimeClients` | `200 OK`; `ok: true`, `mqtt: true`, `database.ok: true`, `devices: 1`, `onlineDevices: 0`, `realtimeClients: 0` | `Pass` | `2026-12-23` |
| **TC-SP2-T01-02** | `GET /api/config` | Không tham số | `200 OK`; `deviceId = "esp32-garden-01"`, `soil` hợp lệ, `rainThreshold` trong `[40..100]`, đủ `limits`, đủ 6 zones `T001`–`T006` | `200 OK`; `deviceId: "esp32-garden-01"`, `soil: "Đất cát"`, `rainThreshold: 100`, đủ `limits` & 6 zones `T001`–`T006` | `Pass` | `2026-12-23` |
| **TC-SP2-T01-03** | `GET /api/devices/:deviceId/config` | `deviceId = esp32-garden-01` | `200 OK`; JSON khớp `deviceId = "esp32-garden-01"`, đầy đủ `limits` và 6 zones `T001`–`T006` | `200 OK`; `deviceId: "esp32-garden-01"`, đủ 6 zones `T001`–`T006` và `limits` | `Pass` | `2026-12-23` |
| **TC-SP2-T01-04** | `GET /api/devices/:deviceId/config/changes` | `deviceId = esp32-garden-01`, `limit = 20` | `200 OK`; `{ deviceId: "esp32-garden-01", changes: [...] }` có tối đa 20 phần tử đúng schema | `200 OK`; trả về 9 bản ghi thay đổi (`changes.length = 9 <= 20`) đúng schema | `Pass` | `2026-12-23` |
| **TC-SP2-T01-05** | `GET /api/devices/:deviceId/config` | `deviceId = esp32-not-found` | `404 Not Found`; `{ "error": "Device not found" }` | `404 Not Found`; `{"error":"Device not found"}` | `Pass` | `2026-12-23` |
| **TC-SP2-T01-06** | `GET /api/devices/:deviceId/config/changes` | `deviceId = esp32-garden-01`, `limit = abc` (không phải số) | `200 OK`; fallback về `limit = 50`, trả mảng `changes` hợp lệ (`<= 50` phần tử) | `200 OK`; fallback an toàn, trả về 9 bản ghi (`<= 50`) | `Pass` | `2026-12-23` |
| **TC-SP2-T01-07** | `GET /api/health` | Ngắt kết nối MQTT (`MQTT_URL` không kết nối được) | `503 Service Unavailable`; `ok: false`, `mqtt: false`, vẫn trả đủ cấu trúc JSON | `503 Service Unavailable`; `ok: false`, `mqtt: false`, `database.ok: true` | `Pass` | `2026-12-23` |
| **TC-SP2-T01-08** | `GET /api/devices/:deviceId/config/changes` | `deviceId = esp32-not-found`, `limit = 10` | `404 Not Found`; `{ "error": "Device not found" }` | `404 Not Found`; `{"error":"Device not found"}` | `Pass` | `2026-12-23` |
