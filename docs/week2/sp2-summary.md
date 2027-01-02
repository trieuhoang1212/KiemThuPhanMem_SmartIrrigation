# Tuần 2 (`SP2`: `2026-12-21` → `2026-12-26`) — Tổng Kết & Chấm Điểm

- **Nhánh chi tiết:** `SP2`
- **Báo cáo gộp chung:** [SPRINT_SUMMARY_AND_GRADING.md](../SPRINT_SUMMARY_AND_GRADING.md) · **Bảng điểm:** [sp2-grading.csv](./sp2-grading.csv)

## 1. Đã làm được gì?
- Lập bộ Postman bước đầu cho **`22/22` REST API** (`54` requests, `40` requests có `pm.test`, `41/54` chạy Pass).
- Soạn `SRS v0.2` đặc tả 22 endpoints trên nhánh `SP2`.
- Hợp nhất đủ `5/5` nhánh thành viên vào nhánh `SP2`.

## 2. Đánh giá từng thành viên, thiếu sót & bài học rút ra
- **Hoàn thành tốt:** `SP2-T03` (Huy: `24/24 Pass`, `49/49` assert) và `SP2-T01` (Triều: `8/8 Pass`).
- **Còn thiếu ở Tuần 2:**
  - `SP2-T02` (Đăng): Sai thư mục `Postman/`, sai body validate (`"soil": "loamy"`, `"threshold": null`), 0 `pm.test` & chưa chạy log.
  - `SP2-T04` (Chung): Chạy `9/9 Pass` nhưng thiếu `pm.test` và thiếu case `200`/`202`/lỗi.
  - `SP2-T05` (Bảo): Nhập viện từ `2026-12-23`, nộp bù `2026-12-24` nhưng `8/8` case còn `Pending` chưa chạy thật.
  - **Họp nhóm:** Không tổ chức được buổi họp tối Thứ 6 (`2026-12-25`).
- **Rút ra:** Không có `pm.test` và dữ liệu thật thì bài test dễ sai; cần lịch họp cố định & rà soát chéo kỹ ở Tuần 3.

## 3. Điểm & Trừ điểm Tuần 2
| Thành viên | Task | Điểm `SP2` | Lý do trừ điểm |
| :--- | :---: | :---: | :--- |
| Nguyễn Quốc Huy | `SP2-T03` | `10.0` | Không (`24/24 Pass`, `49/49` assert, đủ fixtures) |
| Nguyễn Hoàng Triều | `SP2-T01` | `9.5` | `-0.5`: Chưa hẹn được họp nhóm chung tối T6 (`2026-12-25`) |
| Nguyễn Minh Chung | `SP2-T04` | `8.0` | `-1.0` thiếu `pm.test`; `-1.0` thiếu case `200`/`202`/lỗi |
| Nguyễn Lê Gia Bảo | `SP2-T05` | `6.5` | `-0.5` trễ 1 ngày có phép (nhập viện); `-3.0` còn `8/8` case `Pending` |
| Nguyễn Trọng Đăng | `SP2-T02` | `5.0` | `-2.0` sai thư mục & body validate; `-2.0` 0 `pm.test` & chưa chạy; `-1.0` thiếu bảng testcase |
