# Hướng Dẫn Chi Tiết Tuần 3: Kiểm Kỹ Postman, Performance Testing & Rà Soát SRS

Tài liệu hướng dẫn **5 thành viên** thực hiện đúng yêu cầu Sprint 3 (`2026-12-28` → `2027-01-02`):
1. Kiểm kỹ toàn bộ testcase chức năng trên Postman (`pm.test`),
2. Chạy **Postman Performance Testing** đo hiệu năng API,
3. Rà soát đối chiếu toàn bộ [SRS.md](../../common/SRS.md) với code và Postman.

---

## Bước 1: Tạo branch riêng từ `SP3`
> Tuần 3 làm việc trên nền nhánh `SP3` (đã có sẵn cả 5 collection từ Tuần 2 và tài liệu SRS).

```bash
git checkout SP3
git pull origin SP3
git checkout -b <ten-branch-SP3-cua-ban>
```

Tên branch quy định:
- **Triều (`SP3-T01`):** `feat/SP3-T01-perf-srs-health-config`
- **Đăng (`SP3-T02`):** `feat/SP3-T02-perf-srs-soil-advice`
- **Huy (`SP3-T03`):** `feat/SP3-T03-perf-srs-zones`
- **Chung (`SP3-T04`):** `feat/SP3-T04-perf-srs-telemetry-cmd`
- **Bảo (`SP3-T05`):** `feat/SP3-T05-perf-srs-push`

---

## Bước 2: Rà soát SRS đối chiếu với Code & Postman
1. Mở [SRS.md](../../common/SRS.md) và đọc kỹ mục **FR-0x** tương ứng cụm mình + mục **NFR**.
2. Mở code route/service trong `Smart-Irrigation-System-IoT/Code/Backend/src/` (và Web/Mobile nếu liên quan) để kiểm tra xem:
   - Tên endpoint, method, query param, giới hạn min/max trong SRS có **khớp 100%** với code không?
   - Có điều kiện validate, mã lỗi (`400`/`404`/`409`/`503`) hoặc nghiệp vụ nào SRS mô tả thiếu hoặc sai không?
   - Có điểm nào code Frontend/Backend lệch với yêu cầu không?
3. Ghi kết quả rà soát vào [srs-review-checklist.md](../tasks/srs-review-checklist.md) (ghi rõ `Khớp` / `Lệch` / `Thiếu` và đề xuất chỉnh sửa).

---

## Bước 3: Kiểm kỹ Postman Functional (`pm.test`)
1. Khởi động Backend ở `http://localhost:3001` (`npm run dev` trong `Smart-Irrigation-System-IoT/Code/Backend`).
2. Import lại Collection cụm của bạn trong `postman/collections/` và Environment [Smart Irrigation - Local.postman_environment.json](../../../postman/environments/Smart%20Irrigation%20-%20Local.postman_environment.json).
3. Rà soát & bổ sung để **mỗi endpoint** có ít nhất:
   - **1+ case thành công** (`200`/`201`/`202`),
   - **1+ case lỗi/validation/biên** (`400`/`404`/`409`/`503`),
   - **Script `pm.test(...)`** kiểm tra đủ Status Code + trường JSON bắt buộc (không để trống tab Scripts).
4. Chạy **Collection Runner → Functional** (chọn các case chạy được bình thường) và xác nhận **100% Pass**. Export đè lại file `.postman_collection.json` của bạn vào `postman/collections/`.

---

## Bước 4: Chạy Postman Performance Testing
> Lưu ý: Chỉ chọn các request an toàn khi lặp tải cao (tránh lặp `POST /notifications/test` spam push thật hoặc `DELETE /history` làm mất dữ liệu; đối với API ghi dữ liệu như `PUT`, dùng giá trị test cố định và khôi phục lại sau khi đo).

1. Trong Postman Desktop, bấm vào Collection cụm của bạn → bấm **Run** (góc trên bên phải).
2. Chọn tab **Performance** (cạnh tab *Functional*).
3. Cấu hình thông số chuẩn chung cho cả nhóm để dễ so sánh:
   - **Virtual Users:** `5` (cụm nặng như Telemetry/Config có thể chạy thêm mức `10` để so sánh)
   - **Test duration:** `1` phút (hoặc `2` phút)
   - **Load profile:** `Fixed` (hoặc `Ramp up` từ 1 → 5/10 users)
   - Tick chọn đúng các request thuộc phạm vi đo hiệu năng của cụm bạn.
4. Bấm **Run** → chờ chạy xong và ghi lại đầy đủ **6 chỉ số** vào file báo cáo kết quả của task (`docs/week3/tasks/SP3-T0x-report.md` hoặc `week3-tasks.md`):
   - `Total requests` (tổng số request đã gửi)
   - `Throughput` (requests/second)
   - `Avg response time` (ms)
   - `Min / Max response time` (ms)
   - `90th / 95th percentile (P90/P95)` (ms)
   - `Error %` (tỉ lệ lỗi — giải thích rõ nếu là lỗi chủ đích từ negative test hay lỗi server)
5. Chụp ảnh màn hình biểu đồ Performance Postman lưu vào `docs/week3/reports/evidence/` (nếu cần minh chứng cho thầy).

---

## Bước 5: Commit, Push & Họp tổng kết
1. Commit theo chuẩn:
   ```bash
   git add postman/ docs/week3/ docs/common/
   git commit -m "[SP3-T0x] test: complete functional, performance and srs review"
   git push -u origin <ten-branch-SP3-cua-ban>
   ```
2. Cập nhật [daily-meeting.md](../reports/daily-meeting.md) hằng ngày.
3. **Hạn chót hoàn thành branch:** hết thứ 5 (`2026-12-31`). **Tối thứ 6 (`2027-01-01`)** cả nhóm họp Weekly Meeting (kiểm tra chéo mức độ hiểu code từng bạn) trước khi báo cáo thầy vào thứ 7 (`2027-01-02`).
