# Kế Hoạch Sprint 3 - Tuần 3 (`docs/week3/plans`)

- **Thời gian:** Tuần 3 (`2026-12-28` → `2027-01-02`, tổng kết tối thứ 6 `2027-01-01` để báo cáo thứ 7 `2027-01-02`)
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Nhánh làm việc chung Tuần 3:** `SP3`
- **Thành viên (5/5 người):**
  1. Nguyễn Hoàng Triều (Leader) — `SP3-T01`
  2. Nguyễn Trọng Đăng — `SP3-T02`
  3. Nguyễn Quốc Huy — `SP3-T03`
  4. Nguyễn Minh Chung — `SP3-T04`
  5. Nguyễn Lê Gia Bảo — `SP3-T05`

---

## 1. Mục tiêu Sprint 3 (Theo yêu cầu giảng viên)
1. **Làm kỹ toàn bộ Postman (22/22 API Endpoints):** Vá dứt điểm các phần còn thiếu ở Tuần 2 (`SP2-T02`, `SP2-T04`, `SP2-T05`), đảm bảo 100% endpoint đều có đủ case thành công (`200/201/202`), case lỗi/validation/biên (`400/404/409/503`) và script `pm.test(...)` tự động chạy thực tế **Pass**.
2. **Kiểm thử hiệu năng bằng Postman (Performance Testing):** Chạy Postman Performance Runner cho cả 5 cụm API với cấu hình tải thống nhất (Virtual Users, Duration, Avg/Min/Max/P95 Response Time, Throughput req/s, Error Rate %), ghi nhận và đánh giá điểm nghẽn (nếu có).
3. **Rà soát toàn bộ SRS:** Đối chiếu toàn diện tài liệu [SRS.md](../../common/SRS.md) ↔ Code Backend/Frontend ↔ Bộ Postman Testcases để phát hiện sai lệch, thiếu sót hoặc rule chưa đồng bộ tại [srs-review-checklist.md](../tasks/srs-review-checklist.md).
4. **Khắc phục hạn chế Tuần 2:** Chốt lịch họp Weekly Meeting cố định vào **tối thứ 6 (`2027-01-01`)** để kiểm tra trực tiếp mức độ hiểu code/nghiệp vụ của từng thành viên.

> Xem hướng dẫn thao tác từng bước cho cả 5 thành viên tại: [huong-dan-postman-performance-srs-tuan3.md](./huong-dan-postman-performance-srs-tuan3.md)

---

## 2. Phân công công việc Tuần 3 (`SP3-T01` → `SP3-T05`)

| Task ID | Người phụ trách (Assignee) | Branch riêng | Phạm vi Kiểm kỹ Postman, Performance & Rà soát SRS | Thời gian | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SP3-T01** | Nguyễn Hoàng Triều (Leader) | `feat/SP3-T01-perf-srs-health-config` | - Kiểm kỹ cụm **Health & Garden Config (4 API)** + gộp bộ Postman tổng 22 API.<br>- Chạy **Postman Performance** cụm Health/Config & tổng hợp số liệu hiệu năng toàn hệ thống.<br>- Dựng & rà soát SRS phần **Kiến trúc, NFR, Health/Config**. | 2026-12-28 → 2026-12-31 | `Done` |
| **SP3-T02** | Nguyễn Trọng Đăng | `feat/SP3-T02-perf-srs-soil-advice` | - **Hoàn thiện lại** cụm **Soil, Rain & Advice (5 API)**: đúng thư mục `postman/collections/`, sửa body `soil` tiếng Việt, tách đủ case Pass/Fail & `pm.test`.<br>- Chạy **Postman Performance** 5 API này.<br>- Rà soát SRS phần **Đất, Ngưỡng mưa `40..100`, Gợi ý tưới**. | 2026-12-28 → 2026-12-31 | `Done` |
| **SP3-T03** | Nguyễn Quốc Huy | `feat/SP3-T03-perf-srs-zones` | - Bổ sung case biên nâng cao cho cụm **Zone & Ảnh (3 API)** (mốc `10s`/`600s`, ảnh sát `4MB`, ký tự biên `name`/`crop`) & khôi phục dữ liệu sau test.<br>- Chạy **Postman Performance** cho `PUT /zones/:zoneId` và `POST/DELETE /photo`.<br>- Rà soát SRS phần **6 Zone, Hồ sơ cây, An toàn `10–600s`, Upload ảnh**. | 2026-12-28 → 2026-12-31 | `Done` |
| **SP3-T04** | Nguyễn Minh Chung | `feat/SP3-T04-perf-srs-telemetry-cmd` | - Bổ sung đủ case thiếu từ Tuần 2 (`200` `DELETE .../history`, `202` `POST .../commands`, lỗi `watering`/`commands`) + `pm.test` cho **6 API Telemetry & Commands**.<br>- Chạy **Postman Performance** trọng tâm `telemetry/history` (`limit`/`bucketMs`) & `commands`.<br>- Rà soát SRS phần **Telemetry 2s/5s, Watering runs, Lệnh & WebSocket `/realtime`**. | 2026-12-28 → 2026-12-31 | `Done` |
| **SP3-T05** | Nguyễn Lê Gia Bảo | `feat/SP3-T05-perf-srs-push` | - **Chạy thực tế toàn bộ 8+ testcase** cụm **Push Notifications (4 API)** (chuyển `Pending` → `Pass`/`Fail`, thêm case `404` sai `deviceId`).<br>- Chạy **Postman Performance** 4 API Push.<br>- Rà soát SRS phần **Cảnh báo tự động (`alerts.ts`) & Expo Push Notifications**. | 2026-12-28 → 2026-12-31 | `Done` |

---

## 3. Tiêu chí hoàn thành Tuần 3 (Definition of Done)
- [x] Cả **5/5 thành viên** tách branch riêng từ `SP3`, commit chuẩn và push lên GitHub đúng hạn hết thứ 5 (`2026-12-31`).
- [x] **22/22 API Endpoints** đều có đủ case thành công + lỗi/biên + `pm.test` và **100% có kết quả chạy thực tế**.
- [x] Mỗi cụm đều có **báo cáo số liệu Postman Performance** (Virtual Users, Duration, Avg/Min/Max/P95, Throughput, Error %).
- [x] Hoàn thành rà soát toàn bộ [SRS.md](../../common/SRS.md) (`v1.2`) trong [srs-review-checklist.md](../tasks/srs-review-checklist.md).
- [x] Tổ chức **Weekly Meeting tối thứ 6 (`2027-01-01`)** (xác nhận 5/5 thành viên hoàn tất Postman) và chốt [sprint-report.md](../reports/sprint-report.md) cho thứ 7 (`2027-01-02`). *(Ghi chú: kế hoạch SonarQube dự kiến giao thứ 6 được chuyển sang Tuần 4 do Leader chưa công bố trong ngày).*
