# Sprint 2 Report - Báo Cáo Tuần 2 (`docs/week2/reports`)

- **Thời gian:** Tuần 2 (`2026-12-21` → `2026-12-26`, tổng kết tối thứ 6 `2026-12-25` để báo cáo thứ 7)
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Nhánh tổng hợp:** `SP2`
- **Leader:** Nguyễn Hoàng Triều

---

## 1. Tổng kết công việc Tuần 2 (22/22 API Endpoints)

| Task ID | Assignee | Phạm vi & Số Request | Hạn nộp & Thực tế | Status | Branch / Commit | Testcase & Kết quả thực thi |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SP2-T01** | Nguyễn Hoàng Triều | Health & Garden Config (4 endpoints — 8 requests, 8 `pm.test`) | Đúng hạn (`2026-12-23`) | `Done` | `feat/SP2-T01-postman-health-config` (`1b9a1e6`) | [SP2-T01-testcases.md](../tasks/SP2-T01-testcases.md): `TC-SP2-T01-01..08` — **8/8 Pass** |
| **SP2-T02** | Nguyễn Trọng Đăng | Soil, Rain & Advice (5 endpoints — 5 requests, 0 `pm.test`) | Đúng hạn (`2026-12-23`) | `In Progress` | `feat/SP2-T02-postman-soil-advice` (`0f81104`) | **Chưa đạt:** mới có 5 request, body `"soil": "loamy"` & `"threshold": null` sai validate, chưa có `pm.test` & log kết quả |
| **SP2-T03** | Nguyễn Quốc Huy | Quản lý Zone & Ảnh (3 endpoints — 24 requests, 24 `pm.test`) | Đúng hạn (`2026-12-23`) | `Done` | `feat/SP2-T03-postman-zones` (`465f37c`) | [SP2-T03-testcases.md](../tasks/SP2-T03-testcases.md): `TC-SP2-T03-01..05` — **24/24 Pass** (`49/49` assertions) |
| **SP2-T04** | Nguyễn Minh Chung | Telemetry, Tưới & Lệnh bơm (6 endpoints — 9 requests, 0 `pm.test`) | Sớm 1 ngày (`2026-12-22`) | `Testing` | `feat/SP2-T04-postman-telemetry-cmd` (`9b80fee`) | [SP2-T04-testcases.md](../tasks/SP2-T04-testcases.md): `TC-SP2-T04-01..06` — **9/9 Pass** *(còn thiếu case `200`/`202`/lỗi & `pm.test`)* |
| **SP2-T05** | Nguyễn Lê Gia Bảo | Push Notifications (4 endpoints — 8 requests, 8 `pm.test`) | **Trễ 1 ngày có phép** (`2026-12-24` do nhập viện từ `2026-12-23`) | `In Progress` | `feat/SP2-T05-postman-push` (`8866435`) | [SP2-T05-push-testcases.md](../testcases/SP2-T05-push-testcases.md): `TC-SP2-T05-01..04A` — **8/8 Pending** *(chưa chạy thực tế)* |

---

## 2. Tài nguyên Postman đã gộp trên nhánh `SP2`
- **Collections (`postman/collections/`, tổng 54 requests — 40 requests có `pm.test`):**
  - `SP2-T01 - Health & Garden Config.postman_collection.json` (8 requests, 8 `pm.test`)
  - `SP2-T02 - Soil & Advice.postman_collection.json` (5 requests, 0 `pm.test`)
  - `SP2-T03-zones.postman_collection.json` (24 requests, 24 `pm.test`)
  - `SP2-T04-telemetry-commands.postman_collection.json` (9 requests, 0 `pm.test`)
  - `SP2-T05-push.postman_collection.json` (8 requests, 8 `pm.test`)
- **Environment & Fixtures:** `postman/environments/Smart Irrigation - Local.postman_environment.json` và `postman/fixtures/sample-zone.{jpg,png,webp}`.

---

## 3. Đánh giá & Hạn chế cần cải thiện
- **Điểm đạt được:**
  - **5/5 thành viên** đều đã tạo branch riêng, commit đúng quy chuẩn `[SP2-T0x]` lên GitHub và đã được gộp đầy đủ vào nhánh `SP2`.
  - Đủ **22/22 API Backend** đã được đưa vào Postman. Trong đó `SP2-T01` (`8/8 Pass`) và `SP2-T03` (`24/24 Pass`) hoàn thiện đầy đủ quy trình; `SP2-T04` nộp sớm với `9/9 Pass`; `SP2-T05` dù nhập viện vẫn cố gắng nộp bù collection + `pm.test` ngày `2026-12-24`.
- **Hạn chế còn tồn tại:**
  - **Chưa hẹn được buổi họp nhóm chung cuối thứ 6 (`2026-12-25`):** Tối thứ 6 nhóm chưa tổ chức họp chung được để rà soát tổng kết trước khi báo cáo thầy.
  - **Chưa kiểm chứng được mức độ nắm rõ công việc của từng thành viên:** Do chưa họp rà soát trực tiếp nên Leader chưa biết chắc mọi người đã hiểu rõ bản chất code và yêu cầu khi nhận task hay chưa (thể hiện qua việc một số bài còn thiếu `pm.test`, chưa tách đủ case thành công/lỗi, nhập sai kiểu dữ liệu validate như `SP2-T02`, hoặc chưa chạy thực tế như `SP2-T05`).
  - **Chưa hoàn tất 100% testcase chạy thực tế:** Mới có **41/54 requests** có kết quả chạy `Pass` ghi nhận (`SP2-T01`: 8, `SP2-T03`: 24, `SP2-T04`: 9); `SP2-T02` chưa chạy/thiếu testcase và `SP2-T05` vẫn `Pending`.

---

## 4. Kế hoạch khắc phục & Định hướng đầu Tuần 3
1. Hẹn lịch họp nhóm bắt buộc đầu Tuần 3 để rà soát lại kiến thức từng thành viên về cụm code Backend được giao.
2. Hoàn thiện bổ sung các case và `pm.test` còn thiếu (`SP2-T02`, `SP2-T04`) cùng kết quả chạy thực tế `SP2-T05` trên Backend.
3. Chuyển sang kiểm thử các luồng nghiệp vụ chính (Frontend ↔ Backend ↔ MQTT/Wokwi) theo kế hoạch Tuần 3.
