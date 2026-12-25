# Daily Meeting Log - Sprint 2 (Week 2)

Mỗi thành viên cập nhật ngắn gọn 3 ý hằng ngày:
1. **Hôm qua làm gì?** *(ghi rõ `Task ID`)*
2. **Hôm nay làm gì?** *(ghi rõ `Task ID`)*
3. **Vướng mắc (Blocker)?**

---

## Ngày 2026-12-21
- **Nguyễn Hoàng Triều (Leader - `SP2-T01`):**
  - Hôm qua: Tổng kết Sprint 1 (`SP1-T01`), họp chốt hạn chế cần đọc sâu code Backend.
  - Hôm nay: Chia đều 22 endpoint cho cả 5 thành viên (`SP2-T01` → `SP2-T05`), tạo branch `feat/SP2-T01-postman-health-config` làm cụm Health & Garden Config.
  - Vướng mắc: Không.
- **Nguyễn Trọng Đăng (`SP2-T02`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T02-postman-soil-advice`, đọc `config.ts` và add 5 endpoint Soil/Rain/Advice vào Postman.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Quốc Huy (`SP2-T03`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T03-postman-zones`, đọc `zones.ts` và add 3 endpoint Zone & Photo vào Postman.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Minh Chung (`SP2-T04`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T04-postman-telemetry-cmd`, đọc `telemetry.ts` & `commands.ts`, add 6 endpoint Telemetry & Commands vào Postman.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Lê Gia Bảo (`SP2-T05`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T05-postman-push`, đọc `push.ts` và add 4 endpoint Push Notifications vào Postman.
  - Vướng mắc: *(cập nhật nếu có)*

## Ngày 2026-12-23
- **Nguyễn Hoàng Triều (Leader - `SP2-T01`):**
  - Hôm qua: Rà soát kế hoạch Sprint 2 và kiểm tra môi trường Backend (`Neon PostgreSQL`, `Mosquitto MQTT`).
  - Hôm nay: Hoàn thành `SP2-T01` trên branch `feat/SP2-T01-postman-health-config` — đọc sâu `server.ts`, `router.ts`, `config.ts`, `config-view.ts`, `zone-settings-repository.ts`; tạo Postman collection/environment và chạy đạt `8/8` testcase (`TC-SP2-T01-01` .. `TC-SP2-T01-08`).
  - Vướng mắc: Không.
- **Nguyễn Trọng Đăng (`SP2-T02`):**
  - Hôm qua: Đọc `config.ts`, `garden-settings-repository.ts` (`SP2-T02`).
  - Hôm nay: Push collection `Postman/collections/SP2-T02 - Soil & Advice.postman_collection.json` (5 request) lên nhánh `feat/SP2-T02-postman-soil-advice` lúc `13:21` (đúng hạn `2026-12-23`).
  - Vướng mắc: Còn thiếu case thành công/lỗi, thiếu `pm.test`, body `"soil": "loamy"` & `"threshold": null` chưa khớp validate Backend, sai tên thư mục `Postman/` và chưa cập nhật `docs/week2/`.
- **Nguyễn Quốc Huy (`SP2-T03`):**
  - Hôm qua: Đọc sâu `zones.ts`, `domain.ts`, `uploads.ts`, `zone-settings-repository.ts`, `zone-profile-repository.ts` (`SP2-T03`).
  - Hôm nay: Hoàn thành đầy đủ `SP2-T03-zones.postman_collection.json` + fixtures ảnh, chạy `24/24` testcase Pass (`49/49` assertions), cập nhật `docs/week2/` và push lên `feat/SP2-T03-postman-zones` lúc `17:01` (đúng hạn `2026-12-23`).
  - Vướng mắc: Không (lưu ý `zoneId` hợp lệ trong code là `T001`..`T006` thay vì `zone-1`).
- **Nguyễn Minh Chung (`SP2-T04`):**
  - Hôm qua: Đã hoàn thành trước hạn từ tối `2026-12-22` (`21:05`) trên nhánh `feat/SP2-T04-postman-telemetry-cmd` (`SP2-T04-telemetry-commands.postman_collection.json` gồm 9 request, ghi `9/9 Pass` trong `week2-tasks.md`).
  - Hôm nay: Hoàn tất phần đã nộp đúng/trước hạn `2026-12-23` (chưa bổ sung thêm log/script mới).
  - Vướng mắc: Collection chưa có `pm.test`, còn thiếu case thành công cho `DELETE .../history` (`200`), `POST .../commands` (`202`), case lỗi cho `GET .../watering` & `GET .../commands`, và chưa cập nhật `Status`/`daily-meeting`.
- **Nguyễn Lê Gia Bảo (`SP2-T05`):**
  - Hôm qua: Bị ốm nhập viện nên không kịp nộp đúng hạn `2026-12-23`.
  - Hôm nay: Xin phép Leader gia hạn sang ngày `2026-12-24` nộp bù (`SP2-T05`).
  - Vướng mắc: Ốm nhập viện từ `2026-12-23` (đã báo Leader và được ghi nhận).

## Ngày 2026-12-24
- **Nguyễn Hoàng Triều (Leader - `SP2-T01`):**
  - Hôm qua: Hoàn thành làm Postman & chạy `8/8` testcase Pass cho `SP2-T01` tại local đúng hạn `2026-12-23`.
  - Hôm nay: Kiểm tra toàn bộ 5 nhánh (`SP2-T01` → `SP2-T05`) sau deadline `2026-12-23`, ghi nhận tình trạng nộp bài (bao gồm lý do Bảo nhập viện nộp bù ngày `2026-12-24`), commit `SP2-T01` (`1b9a1e6`) và tổng hợp vào nhánh `SP2`.
  - Vướng mắc: Chưa thể gộp đủ 22 endpoint ngay do `SP2-T02` thiếu testcase/sửa payload, `SP2-T04` thiếu vài case & `pm.test`, `SP2-T05` đang `Pending` chưa chạy thật.
- **Nguyễn Trọng Đăng (`SP2-T02`):**
  - Hôm qua: Đã push nhánh `feat/SP2-T02-postman-soil-advice` đúng hạn `2026-12-23`.
  - Hôm nay: Chờ bổ sung đủ case Pass/Fail, sửa body `soil` (`"Đất phù sa"`/`"Đất đỏ bazan"`/`"Đất cát"`) & `threshold`, thêm `pm.test`, chuyển về `postman/collections/` và cập nhật kết quả vào `docs/week2/`.
  - Vướng mắc: Cần bổ sung theo review của Leader để đạt DoD Tuần 2.
- **Nguyễn Quốc Huy (`SP2-T03`):**
  - Hôm qua: Đã hoàn thành đầy đủ và đúng hạn `SP2-T03` (`24/24 Pass`).
  - Hôm nay: Đã hoàn tất phần `SP2-T03`, sẵn sàng chờ Leader review & merge.
  - Vướng mắc: Không.
- **Nguyễn Minh Chung (`SP2-T04`):**
  - Hôm qua: Đã đẩy `SP2-T04` từ `2026-12-22` (`9/9 Pass` trong `week2-tasks.md`).
  - Hôm nay: Cần bổ sung thêm case thành công (`DELETE .../history` `200`, `POST .../commands` `202`), case lỗi (`GET .../watering`, `GET .../commands`), thêm `pm.test` và cập nhật `Status` / `daily-meeting`.
  - Vướng mắc: Cần bổ sung nhẹ theo review trước khi merge.
- **Nguyễn Lê Gia Bảo (`SP2-T05`):**
  - Hôm qua: Ốm nhập viện (`2026-12-23`), xin gia hạn sang `2026-12-24`.
  - Hôm nay: Nộp bù lúc `09:38` trên nhánh `feat/SP2-T05-postman-push` (commit `8866435`: collection `SP2-T05-push.postman_collection.json` 8 request + `pm.test`, kèm `SP2-T05-push-testcases.md`).
  - Vướng mắc: Trễ 1 ngày do ốm nhập viện; 8 testcase trong `SP2-T05-push-testcases.md` hiện vẫn `Pending` (chưa chạy thực tế trên Backend/Postman) và branch đang tách từ `main` nên thiếu `docs/week2/`.

## Ngày 2026-12-25 *(Tối thứ 6 — Chốt Sprint 2)*
- **Nguyễn Hoàng Triều (Leader - `SP2-T01`):**
  - Hôm qua: Kiểm tra toàn bộ 5 nhánh sau deadline `2026-12-23`, ghi nhận tình trạng nộp bù của Bảo và các điểm cần bổ sung.
  - Hôm nay: Gộp tất cả 5 nhánh (`SP2-T01` → `SP2-T05`) vào nhánh `SP2` (gom đủ 5 collection / 22 API endpoints vào `postman/collections/`), lập `weekly-meeting.md`, `sprint-report.md` và cập nhật `sprint-report.csv` để báo cáo thầy vào thứ 7 (`2026-12-26`).
  - Vướng mắc: Tối thứ 6 **không tổ chức họp nhóm chung được** (chưa hẹn được lịch họp chung); do đó **chưa biết chắc mọi người đã nắm rõ hết những gì mình làm khi nhận task hay chưa**.
- **Nguyễn Trọng Đăng (`SP2-T02`), Nguyễn Quốc Huy (`SP2-T03`), Nguyễn Minh Chung (`SP2-T04`), Nguyễn Lê Gia Bảo (`SP2-T05`):**
  - Ghi nhận chung: Đã gộp toàn bộ phần đã đẩy trên nhánh từng thành viên về `SP2` (`SP2-T03` đạt `24/24 Pass`; `SP2-T04` `9/9 Pass`; `SP2-T02` và `SP2-T05` vẫn giữ nguyên hiện trạng từ repo ngày `2026-12-23`/`2026-12-24` chưa có commit bổ sung mới và tối thứ 6 chưa họp rà soát trực tiếp được).
