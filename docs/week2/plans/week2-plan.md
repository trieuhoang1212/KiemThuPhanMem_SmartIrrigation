# Kế Hoạch Sprint 2 - Tuần 2 (`docs/week2/plans`)

- **Thời gian:** Tuần 2 (`2026-12-21` → `2026-12-26`, báo cáo thứ 7)
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Thành viên (5/5 người đều có phần endpoint):**
  1. Nguyễn Hoàng Triều (Leader) — `SP2-T01`
  2. Nguyễn Trọng Đăng — `SP2-T02`
  3. Nguyễn Quốc Huy — `SP2-T03`
  4. Nguyễn Minh Chung — `SP2-T04`
  5. Nguyễn Lê Gia Bảo — `SP2-T05`

---

## 1. Mục tiêu Sprint 2
1. **Đưa toàn bộ Backend & 22 API Endpoint vào Postman:** Chia đều cho **cả 5 thành viên**; mỗi người tự tạo **branch riêng**, add cụm endpoint của mình vào Postman và export collection.
2. **Hiểu sâu cốt lõi code Backend:** Khi làm Postman, mỗi người đọc trực tiếp file route/service tương ứng để nắm rõ logic, điều kiện validate và response trả về (khắc phục hạn chế của Tuần 1).
3. **Thiết kế & Thực thi Testcase API:** Mỗi endpoint đều có testcase đầu vào/đầu ra (`TC-SP2-T0x-xx`), chạy thực tế trên Postman và ghi nhận kết quả `Pass`/`Fail`.
4. **Kiểm soát Commit & Báo cáo:** 5/5 thành viên commit/push đúng chuẩn `[SP2-T0x]` lên GitHub; duy trì Daily Meeting, Weekly Meeting và chốt Report tối thứ 6 (`2026-12-25`).

> Xem hướng dẫn làm từng bước chi tiết cho cả 5 thành viên tại: [huong-dan-postman-tuan2.md](./huong-dan-postman-tuan2.md)

---

## 2. Phân công Endpoint Backend cho 5 thành viên

| Task ID | Người phụ trách (Assignee) | Branch riêng | Phạm vi Endpoint (Tổng: 22) | Thời gian | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SP2-T01** | Nguyễn Hoàng Triều (Leader) | `feat/SP2-T01-postman-health-config` | **Health & Garden Config (4 endpoints):** `GET /api/health`, `GET /api/config`, `GET /api/devices/:deviceId/config`, `GET .../config/changes` *(+ review & gộp chung)* | 2026-12-21 → 2026-12-23 | `Done` |
| **SP2-T02** | Nguyễn Trọng Đăng | `feat/SP2-T02-postman-soil-advice` | **Soil, Rain & Advice (5 endpoints):** `PUT .../config/soil`, `PUT .../config/rain`, `GET .../config/advice`, `POST .../config/advice/apply`, `GET .../config/zones/:zoneId/advice` | 2026-12-21 → 2026-12-23 | `In Progress` |
| **SP2-T03** | Nguyễn Quốc Huy | `feat/SP2-T03-postman-zones` | **Quản lý Zone & Ảnh (3 endpoints):** `PUT .../config/zones/:zoneId`, `POST .../config/zones/:zoneId/photo`, `DELETE .../config/zones/:zoneId/photo` | 2026-12-21 → 2026-12-23 | `Done` |
| **SP2-T04** | Nguyễn Minh Chung | `feat/SP2-T04-postman-telemetry-cmd` | **Telemetry, Tưới & Lệnh bơm (6 endpoints):** `GET .../telemetry/latest`, `GET .../telemetry/history`, `GET .../watering`, `DELETE .../history`, `GET .../commands`, `POST .../commands` | 2026-12-21 → 2026-12-23 | `Testing` |
| **SP2-T05** | Nguyễn Lê Gia Bảo | `feat/SP2-T05-postman-push` | **Push Notifications (4 endpoints):** `GET .../push-tokens`, `POST .../push-tokens`, `DELETE .../push-tokens`, `POST .../notifications/test` *(xin nộp bù 2026-12-24 do ốm nhập viện)* | 2026-12-21 → 2026-12-24 | `In Progress` |

---

## 3. Tiêu chí hoàn thành Tuần 2 (Definition of Done)
- [x] Cả **5/5 thành viên** đều có branch riêng và có commit đẩy lên GitHub đúng format `[SP2-T0x]` (đã gộp cả 5 nhánh về `SP2` ngày `2026-12-25`).
- [x] Đủ 22 endpoint Backend được đưa vào Postman kèm biến môi trường (`baseUrl`, `deviceId`, `zoneId`) trên nhánh `SP2` (`5` collections, `54` requests).
- [ ] Mỗi task có đầy đủ Testcase Key (`TC-SP2-T0x-xx`) và kết quả thực thi (`Pass`/`Fail`) *(đã chạy `Pass` cho `SP2-T01` 8/8, `SP2-T03` 24/24, `SP2-T04` 9/9; còn `SP2-T02` chưa chạy/thiếu case và `SP2-T05` đang `Pending`)*.
- [x] Hoàn thành `daily-meeting.md`, `weekly-meeting.md`, `sprint-report.md` và `sprint-report.csv` tối thứ 6 (`2026-12-25`) để báo cáo thứ 7 *(trong đó `weekly-meeting.md` ghi nhận thực tế tối thứ 6 chưa hẹn được họp nhóm chung)*.
