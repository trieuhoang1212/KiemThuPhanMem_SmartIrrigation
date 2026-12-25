# Sprint 2 - Danh sách Tasks (`docs/week2/tasks`)

> **Mục tiêu Tuần 2:** Chia đều **22 endpoint Backend** cho **cả 5 thành viên** (`SP2-T01` → `SP2-T05`) thực hiện đọc code route, add Postman, viết Testcase, chạy kiểm thử và commit trên branch riêng.

---

## Bảng theo dõi Task Sprint 2

| Task ID | Reporter | Assignee | Nội dung chi tiết | Status | Start date | Due date | GitHub Branch / Commit | Comment | Testcase Key & Thực thi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SP2-T01** | Nguyễn Hoàng Triều | Nguyễn Hoàng Triều (Leader) | Add Postman & viết Testcase cụm **Health & Garden Config (4 endpoints)**: `GET /api/health`, `GET /api/config`, `GET /api/devices/:deviceId/config`, `GET /api/devices/:deviceId/config/changes` *(+ review & gộp chung)*. | `Done` | 2026-12-21 | 2026-12-23 | `feat/SP2-T01-postman-health-config` (`1b9a1e6`) | Đã đọc `server.ts`, `router.ts`, `config.ts`, `config-view.ts`, `zone-settings-repository.ts`; đã gộp toàn bộ 5 nhánh (`SP2-T01` → `SP2-T05`) về `SP2` tối `2026-12-25`. | [SP2-T01-testcases.md](./SP2-T01-testcases.md): `TC-SP2-T01-01` .. `TC-SP2-T01-08` (`8/8 Pass`, ngày `2026-12-23`) |
| **SP2-T02** | Nguyễn Hoàng Triều | Nguyễn Trọng Đăng | Add Postman & viết Testcase cụm **Soil, Rain & Advice (5 endpoints)**: `PUT .../config/soil`, `PUT .../config/rain`, `GET .../config/advice`, `POST .../config/advice/apply`, `GET .../config/zones/:zoneId/advice`. | `In Progress` | 2026-12-21 | 2026-12-23 | `feat/SP2-T02-postman-soil-advice` (`0f81104`) | Nộp đúng hạn `2026-12-23` và đã gộp về `SP2` (`postman/collections/`); còn thiếu case Pass/Fail, `pm.test`, body `"soil": "loamy"` & `"threshold": null` sai validate. | `TC-SP2-T02-01` .. `TC-SP2-T02-05` *(Chưa có testcase/kết quả)* |
| **SP2-T03** | Nguyễn Hoàng Triều | Nguyễn Quốc Huy | Add Postman & viết Testcase cụm **Quản lý Zone & Ảnh (3 endpoints)**: `PUT /api/devices/:deviceId/config/zones/:zoneId`, `POST .../photo`, `DELETE .../photo`. | `Done` | 2026-12-21 | 2026-12-23 | `feat/SP2-T03-postman-zones` (`465f37c`) | Nộp đúng hạn `2026-12-23` và đã merge về `SP2`, đạt chuẩn đầy đủ: `SP2-T03-zones.postman_collection.json` + fixtures ảnh, đã khôi phục `T001`. | [SP2-T03-testcases.md](./SP2-T03-testcases.md): `TC-SP2-T03-01` .. `TC-SP2-T03-05` (`24/24 Pass`, `49/49` assertions ngày `2026-12-23`) |
| **SP2-T04** | Nguyễn Hoàng Triều | Nguyễn Minh Chung | Add Postman & viết Testcase cụm **Telemetry, Tưới & Lệnh bơm (6 endpoints)**: `GET .../telemetry/latest`, `GET .../telemetry/history`, `GET .../watering`, `DELETE .../history`, `GET .../commands`, `POST .../commands`. | `Testing` | 2026-12-21 | 2026-12-23 | `feat/SP2-T04-postman-telemetry-cmd` (`9b80fee`) | Nộp sớm `2026-12-22` và đã merge về `SP2`; thiếu case `200` (`DELETE .../history`), `202` (`POST .../commands`), case lỗi (`GET .../watering`, `GET .../commands`), thiếu `pm.test`. | [SP2-T04-testcases.md](./SP2-T04-testcases.md): `TC-SP2-T04-01` .. `TC-SP2-T04-06` (`9/9 Pass` ngày `2026-12-22`, còn thiếu case) |
| **SP2-T05** | Nguyễn Hoàng Triều | Nguyễn Lê Gia Bảo | Add Postman & viết Testcase cụm **Push Notifications (4 endpoints)**: `GET .../push-tokens`, `POST .../push-tokens`, `DELETE .../push-tokens`, `POST .../notifications/test`. | `In Progress` | 2026-12-21 | 2026-12-24 *(gia hạn)* | `feat/SP2-T05-postman-push` (`8866435`) | Ốm nhập viện từ `2026-12-23`, xin nộp bù `2026-12-24` (`09:38`) và đã merge về `SP2`; có 8 request + `pm.test` + file testcase. | [SP2-T05-push-testcases.md](../testcases/SP2-T05-push-testcases.md): `TC-SP2-T05-01` .. `TC-SP2-T05-04A` *(8/8 Pending — chưa chạy thực tế)* |

---

## Tổng hợp rà soát & Gộp nhánh Sprint 2 (cập nhật tối thứ 6 `2026-12-25`)

- **Mốc deadline phần Endpoint & Postman:** hết ngày **`2026-12-23`** (tổng kết tối thứ 6 **`2026-12-25`** để báo cáo thứ 7 **`2026-12-26`**).
- **Tổng hợp từng thành viên (đã merge toàn bộ vào nhánh `SP2`):**
  1. **`SP2-T01` (Nguyễn Hoàng Triều — Leader):** Hoàn thành đúng hạn `2026-12-23` (`8/8 Pass` tại [SP2-T01-testcases.md](./SP2-T01-testcases.md)), commit `1b9a1e6`.
  2. **`SP2-T02` (Nguyễn Trọng Đăng):** Đẩy `0f81104` đúng hạn (`2026-12-23 13:21`, đã chuẩn hóa vào `postman/collections/` khi merge) nhưng **chưa đạt**: mới có 5 request đơn lẻ, body `"soil": "loamy"` và `"threshold": null` sai validate Backend, thiếu case thành công/lỗi, thiếu `pm.test` và chưa có kết quả chạy.
  3. **`SP2-T03` (Nguyễn Quốc Huy):** Đẩy `465f37c` đúng hạn (`2026-12-23 17:01`), **đạt đầy đủ** (`24/24 Pass`, `49/49` assertions tại [SP2-T03-testcases.md](./SP2-T03-testcases.md), đủ fixtures ảnh).
  4. **`SP2-T04` (Nguyễn Minh Chung):** Đẩy `9b80fee` sớm 1 ngày (`2026-12-22 21:05`), đạt `9/9 Pass` ([SP2-T04-testcases.md](./SP2-T04-testcases.md)), cần bổ sung case `200` (`DELETE .../history`), `202` (`POST .../commands`), case lỗi (`GET .../watering`, `GET .../commands`) và `pm.test`.
  5. **`SP2-T05` (Nguyễn Lê Gia Bảo):** Bị **ốm nhập viện từ `2026-12-23`**, xin phép Leader **nộp bù `2026-12-24`** (`8866435` lúc `09:38`, trễ 1 ngày có phép). Đã có 8 request + `pm.test` + [SP2-T05-push-testcases.md](../testcases/SP2-T05-push-testcases.md), nhưng 8 testcase đang `Pending` *(chưa chạy thực tế trên Backend)*.
- **Hạn chế Tuần 2 (tối thứ 6 `2026-12-25`):** Không tổ chức họp nhóm chung được (chưa hẹn được lịch họp chung cuối thứ 6); do đó chưa kiểm chứng được các thành viên đã nắm rõ hết những gì mình làm khi nhận task hay chưa. Chi tiết xem [weekly-meeting.md](../reports/weekly-meeting.md) và [sprint-report.md](../reports/sprint-report.md).
