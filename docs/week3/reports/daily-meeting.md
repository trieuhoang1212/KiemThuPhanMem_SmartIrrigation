# Daily Meeting Log - Sprint 3 (Week 3)

Mỗi thành viên cập nhật ngắn gọn 3 ý hằng ngày:
1. **Hôm qua làm gì?** *(ghi rõ `Task ID`)*
2. **Hôm nay làm gì?** *(ghi rõ `Task ID`)*
3. **Vướng mắc (Blocker)?**

---

## Ngày 2026-12-28 *(Khởi tạo Tuần 3)*
- **Nguyễn Hoàng Triều (Leader - `SP3-T01`):**
  - Hôm qua: Tổng kết Sprint 2 trên nhánh `SP2` (`sprint-report.md`, `weekly-meeting.md`).
  - Hôm nay: Tạo nhánh `SP3`, dựng tài liệu [SRS.md](../../common/SRS.md), phân công Tuần 3 (`SP3-T01` → `SP3-T05`), tạo hướng dẫn Postman Performance & rà soát SRS; bắt đầu làm `SP3-T01`.
  - Vướng mắc: Không.
- **Nguyễn Trọng Đăng (`SP3-T02`):**
  - Hôm qua: Rà soát lại phần `SP2-T02` còn thiếu từ Tuần 2.
  - Hôm nay: Tách branch `feat/SP3-T02-perf-srs-soil-advice`, đối chiếu `SRS FR-02` với `config.ts`, sửa body `soil` tiếng Việt và viết `pm.test` cho 5 API Soil/Rain/Advice.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Quốc Huy (`SP3-T03`):**
  - Hôm qua: Hoàn tất `SP2-T03` (24/24 Pass).
  - Hôm nay: Tách branch `feat/SP3-T03-perf-srs-zones`, đối chiếu `SRS FR-03` với `zones.ts`/`uploads.ts`, bổ sung case biên nâng cao và chuẩn bị chạy Performance.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Minh Chung (`SP3-T04`):**
  - Hôm qua: Rà soát các case còn thiếu của `SP2-T04`.
  - Hôm nay: Tách branch `feat/SP3-T04-perf-srs-telemetry-cmd`, đối chiếu `SRS FR-04` với `telemetry.ts`/`commands.ts`, bổ sung case `200`/`202`/lỗi và viết `pm.test`.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Lê Gia Bảo (`SP3-T05`):**
  - Hôm qua: Đã nộp bù collection `SP2-T05` sau khi nhập viện.
  - Hôm nay: Tách branch `feat/SP3-T05-perf-srs-push`, đối chiếu `SRS FR-05` với `push.ts`/`alerts.ts` và chạy thực tế toàn bộ testcase Push Notifications.
  - Vướng mắc: *(cập nhật nếu có)*

---

## Ngày 2026-12-30
- **Nguyễn Quốc Huy (`SP3-T03`):**
  - Hôm qua: Tách branch `feat/SP3-T03-perf-srs-zones` từ `SP3` và rà soát đối chiếu `SRS FR-03` với `zones.ts`, `uploads.ts`, `domain.ts`, Web `garden-api.ts` & `image.ts`.
  - Hôm nay: Nâng cấp & chạy Postman Functional đạt **49/49 requests, 99/99 assertions Pass** (`11.4 s`, gồm case biên `10s`/`600s`, ảnh sát/vượt `4MB`, boundary `name`/`crop`/`notes`/`harvestDays`); chạy **Postman Performance** (`5 VUs`, `1 min`, `Fixed`, local runner) đạt `413` requests, `6.07 req/s`, Avg `675.56 ms`, P90 `1936.18 ms`, P95 `2010.28 ms`, Error `0.00%`; xuất biểu đồ [SP3-T03-perf.png](./evidence/SP3-T03-perf.png), hoàn tất [SP3-T03-report.md](../tasks/SP3-T03-report.md), khôi phục nguyên trạng `T001` và dọn sạch 40 file ảnh mồ côi.
  - Vướng mắc: Không.
