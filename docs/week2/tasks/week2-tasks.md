# Sprint 2 - Danh sách Tasks (`docs/week2/tasks`)

> **Mục tiêu Tuần 2:** Chia đều **22 endpoint Backend** cho **cả 5 thành viên** (`SP2-T01` → `SP2-T05`) thực hiện đọc code route, add Postman, viết Testcase, chạy kiểm thử và commit trên branch riêng.

---

## Bảng theo dõi Task Sprint 2

| Task ID | Reporter | Assignee | Nội dung chi tiết | Status | Start date | Due date | GitHub Branch / Commit | Comment | Testcase Key & Thực thi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SP2-T01** | Nguyễn Hoàng Triều | Nguyễn Hoàng Triều (Leader) | Add Postman & viết Testcase cụm **Health & Garden Config (4 endpoints)**: `GET /api/health`, `GET /api/config`, `GET /api/devices/:deviceId/config`, `GET /api/devices/:deviceId/config/changes` *(+ review & gộp chung)*. | `Done` | 2026-12-21 | 2026-12-23 | `feat/SP2-T01-postman-health-config` (`1b9a1e6`) | Đã đọc `server.ts`, `router.ts`, `config.ts`, `config-view.ts`, `zone-settings-repository.ts`; commit Postman collection & env (`1b9a1e6`) và gộp vào `SP2`; chờ `SP2-T02`, `SP2-T04`, `SP2-T05` hoàn tất để gộp chung. | [SP2-T01-testcases.md](./SP2-T01-testcases.md): `TC-SP2-T01-01` .. `TC-SP2-T01-08` (`8/8 Pass`, ngày `2026-12-23`) |
| **SP2-T02** | Nguyễn Hoàng Triều | Nguyễn Trọng Đăng | Add Postman & viết Testcase cụm **Soil, Rain & Advice (5 endpoints)**: `PUT .../config/soil`, `PUT .../config/rain`, `GET .../config/advice`, `POST .../config/advice/apply`, `GET .../config/zones/:zoneId/advice`. | `In Progress` | 2026-12-21 | 2026-12-23 | `feat/SP2-T02-postman-soil-advice` (`0f81104`) | Nộp đúng hạn `2026-12-23` nhưng **chưa đạt**: lưu sai thư mục `Postman/`, mới có 5 request, body `"soil": "loamy"` & `"threshold": null` chưa khớp validate Backend, thiếu `pm.test` & chưa cập nhật docs. | `TC-SP2-T02-01` .. `TC-SP2-T02-05` *(Chưa có testcase/kết quả)* |
| **SP2-T03** | Nguyễn Hoàng Triều | Nguyễn Quốc Huy | Add Postman & viết Testcase cụm **Quản lý Zone & Ảnh (3 endpoints)**: `PUT /api/devices/:deviceId/config/zones/:zoneId`, `POST .../photo`, `DELETE .../photo`. | `Done` | 2026-12-21 | 2026-12-23 | `feat/SP2-T03-postman-zones` (`465f37c`) | Nộp đúng hạn `2026-12-23`, đạt chuẩn đầy đủ: `SP2-T03-zones.postman_collection.json` + fixtures ảnh, đã khôi phục `T001` và cập nhật `docs/week2/`. | `TC-SP2-T03-01` .. `TC-SP2-T03-05` (`24/24 Pass`, `49/49` assertions ngày `2026-12-23`) |
| **SP2-T04** | Nguyễn Hoàng Triều | Nguyễn Minh Chung | Add Postman & viết Testcase cụm **Telemetry, Tưới & Lệnh bơm (6 endpoints)**: `GET .../telemetry/latest`, `GET .../telemetry/history`, `GET .../watering`, `DELETE .../history`, `GET .../commands`, `POST .../commands`. | `Testing` | 2026-12-21 | 2026-12-23 | `feat/SP2-T04-postman-telemetry-cmd` (`9b80fee`) | Nộp sớm `2026-12-22`; thiếu case `200` (`DELETE .../history`), `202` (`POST .../commands`), case lỗi (`GET .../watering`, `GET .../commands`), thiếu `pm.test` và chưa cập nhật `daily-meeting`. | `TC-SP2-T04-01` .. `TC-SP2-T04-06` (`9/9 Pass` ngày `2026-12-22`, còn thiếu case) |
| **SP2-T05** | Nguyễn Hoàng Triều | Nguyễn Lê Gia Bảo | Add Postman & viết Testcase cụm **Push Notifications (4 endpoints)**: `GET .../push-tokens`, `POST .../push-tokens`, `DELETE .../push-tokens`, `POST .../notifications/test`. | `In Progress` | 2026-12-21 | 2026-12-24 *(gia hạn)* | `feat/SP2-T05-postman-push` (`8866435`) | Ốm nhập viện từ `2026-12-23`, xin nộp bù `2026-12-24` (`09:38`). Đã có 8 request + `pm.test` + `SP2-T05-push-testcases.md`; nhánh tách từ `main` (chưa có `docs/week2/`). | `TC-SP2-T05-01` .. `TC-SP2-T05-04A` *(8/8 Pending — chưa chạy thực tế)* |

---

## Tổng hợp rà soát tiến độ sau hạn `2026-12-23` (cập nhật `2026-12-24`)

- **Mốc deadline phần Endpoint & Postman:** hết ngày **`2026-12-23`**.
- **Tổng hợp từng thành viên:**
  1. **`SP2-T01` (Nguyễn Hoàng Triều — Leader):** Hoàn thành đúng hạn `2026-12-23` (`8/8 Pass` tại [SP2-T01-testcases.md](./SP2-T01-testcases.md)), đã commit (`1b9a1e6`) và gộp vào `SP2`.
  2. **`SP2-T02` (Nguyễn Trọng Đăng):** Đẩy commit `0f81104` đúng hạn (`2026-12-23 13:21`) nhưng **chưa đạt**: lưu sai thư mục `Postman/` (`P` hoa), mới có 5 request đơn lẻ, body `"soil": "loamy"` và `"threshold": null` sai validate Backend, thiếu case thành công/lỗi, thiếu `pm.test` và chưa cập nhật `docs/week2/`.
  3. **`SP2-T03` (Nguyễn Quốc Huy):** Đẩy commit `465f37c` đúng hạn (`2026-12-23 17:01`), **đạt đầy đủ** (`24/24 Pass`, `49/49` assertions, đủ fixtures ảnh và đã cập nhật `docs/week2/`), sẵn sàng merge.
  4. **`SP2-T04` (Nguyễn Minh Chung):** Đẩy commit `9b80fee` sớm 1 ngày (`2026-12-22 21:05`), đạt `9/9 Pass` trong bảng nhưng cần bổ sung case `200` (`DELETE .../history`), `202` (`POST .../commands`), case lỗi (`GET .../watering`, `GET .../commands`), `pm.test` và cập nhật `Status` / `daily-meeting`.
  5. **`SP2-T05` (Nguyễn Lê Gia Bảo):** Bị **ốm nhập viện từ `2026-12-23`**, xin phép Leader **nộp bù hôm nay `2026-12-24`** (`8866435` lúc `09:38`, trễ 1 ngày có phép). Đã có 8 request + `pm.test` + `SP2-T05-push-testcases.md`, nhưng 8 testcase đang `Pending` *(chưa chạy thực tế trên Backend)* và nhánh tách từ `main` nên thiếu `docs/week2/`.
