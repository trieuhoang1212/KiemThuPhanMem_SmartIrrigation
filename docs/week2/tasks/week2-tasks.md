# Sprint 2 - Danh sách Tasks (`docs/week2/tasks`)

> **Mục tiêu Tuần 2:** Chia đều **22 endpoint Backend** cho **cả 5 thành viên** (`SP2-T01` → `SP2-T05`) thực hiện đọc code route, add Postman, viết Testcase, chạy kiểm thử và commit trên branch riêng.

---

## Bảng theo dõi Task Sprint 2

| Task ID | Reporter | Assignee | Nội dung chi tiết | Status | Start date | Due date | GitHub Branch / Commit | Comment | Testcase Key & Thực thi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SP2-T01** | Nguyễn Hoàng Triều | Nguyễn Hoàng Triều (Leader) | Add Postman & viết Testcase cụm **Health & Garden Config (4 endpoints)**: `GET /api/health`, `GET /api/config`, `GET /api/devices/:deviceId/config`, `GET /api/devices/:deviceId/config/changes` *(+ review & gộp chung)*. | `To Do` | 2026-12-21 | 2026-12-23 | `feat/SP2-T01-postman-health-config` | Đọc `server.ts`, `config.ts`. Test cả `200`, `404` (sai `deviceId`), `503` (mất DB/MQTT). | `TC-SP2-T01-01` .. `TC-SP2-T01-04` *(Pending)* |
| **SP2-T02** | Nguyễn Hoàng Triều | Nguyễn Trọng Đăng | Add Postman & viết Testcase cụm **Soil, Rain & Advice (5 endpoints)**: `PUT .../config/soil`, `PUT .../config/rain`, `GET .../config/advice`, `POST .../config/advice/apply`, `GET .../config/zones/:zoneId/advice`. | `To Do` | 2026-12-21 | 2026-12-23 | `feat/SP2-T02-postman-soil-advice` | Đọc `config.ts`. Test validate `soil` không hợp lệ (`400`), `threshold` không phải số (`400`), sai `zoneId` (`404`). | `TC-SP2-T02-01` .. `TC-SP2-T02-05` *(Pending)* |
| **SP2-T03** | Nguyễn Hoàng Triều | Nguyễn Quốc Huy | Add Postman & viết Testcase cụm **Quản lý Zone & Ảnh (3 endpoints)**: `PUT /api/devices/:deviceId/config/zones/:zoneId`, `POST .../photo`, `DELETE .../photo`. | `Done` | 2026-12-21 | 2026-12-23 | `feat/SP2-T03-postman-zones` | Đọc `zones.ts`. Test validate `threshold`, `stopThreshold`, `flowLitersPerHour`, `targetLiters`, `name`, `crop`, `group`, `harvestDays`, upload ảnh JPEG/PNG/WebP. | `TC-SP2-T03-01` .. `TC-SP2-T03-05` *(24/24 Pass - 2026-12-23)* |
| **SP2-T04** | Nguyễn Hoàng Triều | Nguyễn Minh Chung | Add Postman & viết Testcase cụm **Telemetry, Tưới & Lệnh bơm (6 endpoints)**: `GET .../telemetry/latest`, `GET .../telemetry/history`, `GET .../watering`, `DELETE .../history`, `GET .../commands`, `POST .../commands`. | `To Do` | 2026-12-21 | 2026-12-23 | `feat/SP2-T04-postman-telemetry-cmd` | Đọc `telemetry.ts`, `commands.ts`. Test `PUMP_ON`/`PUMP_OFF` ở mode `manual` (`202`) và `auto` (`409`), `days` ngoài `1..365` (`400`). | `TC-SP2-T04-01` .. `TC-SP2-T04-06` *(Pending)* |
| **SP2-T05** | Nguyễn Hoàng Triều | Nguyễn Lê Gia Bảo | Add Postman & viết Testcase cụm **Push Notifications (4 endpoints)**: `GET .../push-tokens`, `POST .../push-tokens`, `DELETE .../push-tokens`, `POST .../notifications/test`. | `To Do` | 2026-12-21 | 2026-12-23 | `feat/SP2-T05-postman-push` | Đọc `push.ts`. Test validate Expo push token (`400`), `platform` (`ios`/`android`), chưa đăng ký token (`409`). | `TC-SP2-T05-01` .. `TC-SP2-T05-04` *(Pending)* |

### Kết quả kiểm thử SP2-T03 (2026-12-23)

Chạy bằng Newman trên Backend local (`http://localhost:3001`, DB PostgreSQL & MQTT đều online): **24/24 requests, 49/49 assertions Pass**. Đã sao lưu và khôi phục nguyên trạng dữ liệu gốc của `T001` sau khi chạy test.

| Testcase | API / tình huống | Mong đợi | Thực tế | Kết quả | Ghi chú |
| :--- | :--- | ---: | ---: | :--- | :--- |
| TC-SP2-T03-01A | `PUT .../zones/T001` — cập nhật đầy đủ hợp lệ | 200 | 200 | Pass | Trả setting, profile và 4 cờ MQTT (`boolean`) |
| TC-SP2-T03-01B | `PUT .../zones/T001` — `threshold: 95` | 200 | 200 | Pass | Kẹp `threshold=90`, tự nâng `stopThreshold=100` |
| TC-SP2-T03-01C | `PUT .../zones/zone-1` — sai `zoneId` | 404 | 404 | Pass | `Zone not found` (`zoneId` hợp lệ: `T001`..`T006`) |
| TC-SP2-T03-01D | `PUT /api/devices/no-such-device/.../T001` | 404 | 404 | Pass | `Device not found` |
| TC-SP2-T03-02A | `PUT .../zones/T001` — body rỗng `{}` | 400 | 400 | Pass | `No configuration fields provided` |
| TC-SP2-T03-02B | `PUT .../zones/T001` — `threshold: "abc"` | 400 | 400 | Pass | `threshold must be a number` |
| TC-SP2-T03-02C | `PUT .../zones/T001` — `threshold: 60, stopThreshold: 65` | 400 | 400 | Pass | `stopThreshold must be between 70 and 100 ...` |
| TC-SP2-T03-02D | `PUT .../zones/T001` — `flowLitersPerHour: 48.5` | 400 | 400 | Pass | `flowLitersPerHour must be an integer` |
| TC-SP2-T03-02E | `PUT .../zones/T001` — `targetLiters: 25` | 400 | 400 | Pass | `targetLiters must be between 0.1 and 20` |
| TC-SP2-T03-02F | `PUT .../zones/T001` — `flowLitersPerHour: 200, targetLiters: 0.1` | 400 | 400 | Pass | `run time between 10 and 600 seconds` (1.8s < 10s) |
| TC-SP2-T03-03A | `PUT .../zones/T001` — `name: "   "` | 400 | 400 | Pass | `name must be 1-60 characters` |
| TC-SP2-T03-03B | `PUT .../zones/T001` — `crop` dài 161 ký tự | 400 | 400 | Pass | `crop must be at most 160 characters` |
| TC-SP2-T03-03C | `PUT .../zones/T001` — `group: "Cây không hợp lệ"` | 400 | 400 | Pass | `group is not supported` |
| TC-SP2-T03-03D | `PUT .../zones/T001` — `harvestDays: 400` | 400 | 400 | Pass | `harvestDays must be an integer from 1 to 365` |
| TC-SP2-T03-03E | `PUT .../zones/T001` — `plantedAt: -1` | 400 | 400 | Pass | `plantedAt must be a timestamp or null` |
| TC-SP2-T03-04A | `POST .../zones/T001/photo` — upload PNG | 200 | 200 | Pass | Trả `photoUrl` đuôi `.png` |
| TC-SP2-T03-04B | `POST .../zones/T001/photo` — upload JPEG | 200 | 200 | Pass | Trả `photoUrl` đuôi `.jpg` (xóa ảnh cũ) |
| TC-SP2-T03-04C | `POST .../zones/T001/photo` — upload WebP | 200 | 200 | Pass | Trả `photoUrl` đuôi `.webp` (xóa ảnh cũ) |
| TC-SP2-T03-04D | `POST .../zones/T001/photo` — `image/gif` | 400 | 400 | Pass | `Photo must be a JPEG, PNG or WebP image` |
| TC-SP2-T03-04E | `POST .../zones/T001/photo` — `image/png` rỗng | 400 | 400 | Pass | `Photo must be a JPEG, PNG or WebP image` |
| TC-SP2-T03-04F | `POST .../zones/zone-1/photo` — sai `zoneId` | 404 | 404 | Pass | `Zone not found` |
| TC-SP2-T03-05A | `DELETE .../zones/T001/photo` — xóa ảnh thành công | 200 | 200 | Pass | `photoUrl: null`, file trong `data/uploads/` đã xóa |
| TC-SP2-T03-05B | `DELETE .../zones/zone-1/photo` — sai `zoneId` | 404 | 404 | Pass | `Zone not found` |
| TC-SP2-T03-05C | `DELETE /api/devices/no-such-device/.../T001/photo` | 404 | 404 | Pass | `Device not found` |
