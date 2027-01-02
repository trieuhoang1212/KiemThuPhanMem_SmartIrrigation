# Báo Cáo Thực Thi `SP3-T01` — Health & Garden Config (Functional, Performance & SRS Review)

- **Người thực hiện:** Nguyễn Hoàng Triều (Leader)
- **Nhánh Git:** `feat/SP3-T01-perf-srs-health-config`
- **Ngày hoàn tất:** `2026-12-31`
- **Môi trường kiểm thử:**
  - Backend Express + TypeScript (`src/server.ts`) chạy tại `http://127.0.0.1:3011` (`TC-01..13` và Load Test) và `http://127.0.0.1:3012` (`TC-14` mô phỏng mất MQTT).
  - Cơ sở dữ liệu: **Neon PostgreSQL** thật (`DATABASE_SSL=true`).
  - MQTT Broker: Do public broker `test.mosquitto.org` (`54.36.178.49:1883`) bị `ETIMEDOUT` tại thời điểm chạy kiểm thử, script chạy dùng MQTT v3.1.1 broker cục bộ (`127.0.0.1:18883`) cho trạng thái healthy (`200 OK`) và cổng không tồn tại (`127.0.0.1:19999`) cho trạng thái mất kết nối MQTT (`503 Service Unavailable`).
  - Trình chạy kiểm thử: **Node.js Runner** thực thi trực tiếp các request và script `pm.test(...)` từ file Postman collection JSON (`SP2-T01 - Health & Garden Config.postman_collection.json`, `SP3-T01-health-config-performance.postman_collection.json`) do máy chưa cài Postman CLI/Newman.

---

## 1. Deliverables & Kiểm tra cấu trúc Collection Postman

| Thành phần | Đường dẫn | Kết quả kiểm tra JSON |
| :--- | :--- | :--- |
| Bộ Functional Health & Config (mở rộng từ Tuần 2) | [SP2-T01 - Health & Garden Config.postman_collection.json](../../../postman/collections/SP2-T01%20-%20Health%20&%20Garden%20Config.postman_collection.json) | Hợp lệ — đủ **14 testcases** (`TC-SP3-T01-01` → `TC-SP3-T01-14`), mỗi case có `pm.test(...)`. |
| Bộ Performance Health & Config | [SP3-T01-health-config-performance.postman_collection.json](../../../postman/collections/SP3-T01-health-config-performance.postman_collection.json) | Hợp lệ — **4 endpoints** an toàn chỉ đọc (`PERF-01` → `PERF-04`). |
| Bộ Postman tổng hợp toàn hệ thống | [Smart-Irrigation-All-22-Endpoints.postman_collection.json](../../../postman/collections/Smart-Irrigation-All-22-Endpoints.postman_collection.json) | Hợp lệ — gom đủ **22/22 REST endpoints** theo 5 cụm `SP3-T01` → `SP3-T05`. |

---

## 2. Kết quả kiểm thử chức năng (`14/14 Pass` — `28/28 assertions`)

| Mã TC | Endpoint / Kịch bản | HTTP | Thời gian (ms) | Assertions | Kết quả |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `TC-SP3-T01-01` | `GET /api/health` — DB & MQTT kết nối bình thường | `200` | `68.11` | `2/2` | **Pass** |
| `TC-SP3-T01-02` | `GET /api/config` — Kiểm schema mặc định, 12 `limits`, 6 zone `T001`–`T006` | `200` | `626.20` | `2/2` | **Pass** |
| `TC-SP3-T01-03` | `GET /api/devices/esp32-garden-01/config` — Thiết bị hợp lệ | `200` | `68.03` | `2/2` | **Pass** |
| `TC-SP3-T01-04` | `GET /api/devices/esp32-not-found/config` — Sai `deviceId` | `404` | `2.42` | `2/2` | **Pass** |
| `TC-SP3-T01-05` | `GET /api/devices/esp32-garden-01/config/changes` — Mặc định `limit=50`, sắp xếp `DESC` | `200` | `35.98` | `2/2` | **Pass** |
| `TC-SP3-T01-06` | `GET /.../config/changes?limit=5` — Giới hạn tường minh | `200` | `43.06` | `2/2` | **Pass** |
| `TC-SP3-T01-07` | `GET /.../config/changes?limit=0` — Clamp biên dưới về `1` | `200` | `298.96` | `2/2` | **Pass** |
| `TC-SP3-T01-08` | `GET /.../config/changes?limit=-5` — Số âm clamp về `1` | `200` | `72.30` | `2/2` | **Pass** |
| `TC-SP3-T01-09` | `GET /.../config/changes?limit=9999` — Clamp biên trên về `500` | `200` | `39.65` | `2/2` | **Pass** |
| `TC-SP3-T01-10` | `GET /.../config/changes?limit=abc` — Không phải số fallback `50` | `200` | `45.38` | `2/2` | **Pass** |
| `TC-SP3-T01-11` | `GET /.../config/changes?limit=` — Chuỗi rỗng fallback `50` | `200` | `41.71` | `2/2` | **Pass** |
| `TC-SP3-T01-12` | `GET /api/devices/esp32-not-found/config/changes?limit=10` — Sai `deviceId` | `404` | `1.12` | `2/2` | **Pass** |
| `TC-SP3-T01-13` | `GET /api/unknown-endpoint` — Route fallback không tồn tại | `404` | `1.86` | `2/2` | **Pass** |
| `TC-SP3-T01-14` | `GET /api/health` — Khi MQTT broker mất kết nối | `503` | `37.08` | `2/2` | **Pass** |

---

## 3. Kết quả kiểm thử hiệu năng (Performance Load Test — `5 VUs` & `10 VUs`)

Chạy tuần tự qua 4 endpoints của [SP3-T01-health-config-performance.postman_collection.json](../../../postman/collections/SP3-T01-health-config-performance.postman_collection.json) trong `60 giây` cho mỗi cấu hình VUs:

### 3.1. Tổng quan theo mức tải

| Mức tải | Thời gian (s) | Tổng Requests | Throughput (req/s) | Errors | Error % | Min (ms) | Avg (ms) | P50 (ms) | P90 (ms) | P95 (ms) | P99 (ms) | Max (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **5 VUs** | `60.02` | `5,325` | `88.71` | `0` | `0%` | `26.16` | `56.35` | `41.98` | `69.99` | `95.02` | `333.09` | `1,247.40` |
| **10 VUs** | `60.08` | `7,769` | `129.31` | `0` | `0%` | `27.17` | `77.28` | `76.79` | `97.23` | `105.74` | `124.99` | `334.11` |

### 3.2. Chi tiết từng Endpoint

| Endpoint | 5 VUs Req | 5 VUs Avg (ms) | 5 VUs P95 (ms) | 5 VUs Max (ms) | 10 VUs Req | 10 VUs Avg (ms) | 10 VUs P95 (ms) | 10 VUs Max (ms) | Errors |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `[PERF-01] GET /api/health` | `1,334` | `45.96` | `70.96` | `624.96` | `1,945` | `71.79` | `98.04` | `308.83` | `0` |
| `[PERF-02] GET /api/config` | `1,331` | `64.10` | `181.09` | `650.06` | `1,944` | `80.68` | `108.13` | `334.11` | `0` |
| `[PERF-03] GET /api/devices/:deviceId/config` | `1,330` | `65.37` | `119.09` | `1,247.40` | `1,942` | `82.59` | `113.99` | `321.18` | `0` |
| `[PERF-04] GET /api/devices/:deviceId/config/changes?limit=20` | `1,330` | `50.00` | `79.86` | `629.10` | `1,938` | `74.04` | `99.84` | `326.70` | `0` |

**Nhận xét:**
- Hệ thống đạt `0%` lỗi trên toàn bộ `13,094` requests (tổng hợp cả 2 profile `5 VUs` và `10 VUs`).
- Khi tăng gấp đôi tải từ `5 VUs` lên `10 VUs`, Throughput tăng từ `88.71 req/s` lên `129.31 req/s` (`+45.8%`), P95 ổn định quanh `95–106 ms` trên kết nối Neon PostgreSQL từ xa.

---

## 4. Kết quả Rà soát SRS (`Kiến trúc + NFR + FR-01`)

Đối chiếu trực tiếp [SRS.md](../../common/SRS.md) với mã nguồn Backend (`server.ts`, `config.ts`, `retention.ts`, `realtime/*`, `http/router.ts`, `http/routes/config.ts`, `http/config-view.ts`, `http/query.ts`, `zone-settings-repository.ts`):

| Hạng mục SRS | Trạng thái trước rà soát | Phát hiện chi tiết từ Code & Hành động đã cập nhật vào `SRS.md v1.1` |
| :--- | :---: | :--- |
| **1. Kiến trúc & Mục 3 NFR** | `Thiếu` *(một số chi tiết kỹ thuật)* → **Đã cập nhật `Khớp`** | 1) `retention.ts`: `pruneHistory` chạy lúc khởi động và lặp mỗi `24h`, chỉ dọn `telemetry_samples` (cascade `telemetry_zone_samples`), `command_log`, `zone_setting_changes`, `watering_runs`; **giữ nguyên** `push_tokens`, `zone_settings`, `zone_profiles`, `garden_settings`, `latest_telemetry`.<br>2) `config.ts`: `DB_RETENTION_DAYS` phải là số nguyên dương `> 0` (`requiredNumber`), nếu không server từ chối khởi động.<br>3) `server.ts`: `/uploads` phục vụ với `maxAge: "7d", immutable: true`; khi raw body vượt `4mb` thì error handler trả `413 { error: "Internal server error" }` (không phải `"Payload too large"`).<br>4) `realtime/sync.ts`: `SYNC_COOLDOWN_MS = 10_000` (10s) chống spam MQTT resync theo nhịp telemetry `2s`. |
| **2. FR-01: Health & Garden Config** *(4 API)* | `Thiếu` *(chi tiết field & biên clamp)* → **Đã cập nhật `Khớp`** | 1) `http/config-view.ts`: `zones[].crop` bị ghi đè bởi `zone_profiles.description` khi có hồ sơ; các trường `plantedAt`, `harvestDays`, `notes` là optional (chỉ xuất hiện khi có bản ghi trong `zone_profiles`).<br>2) `http/query.ts` & `zone-settings-repository.ts`: `GET /config/changes?limit=` không trả `400` cho `limit=0` hay `-5` mà clamp vào `[1, 500]` (`0`/`-5` → `1`); non-numeric/rỗng fallback về `50`. Bảng `zone_setting_changes` chỉ ghi log thay đổi `threshold` và `stopThreshold`. |
