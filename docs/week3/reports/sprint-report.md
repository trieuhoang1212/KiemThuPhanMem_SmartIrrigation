# Báo Cáo Tổng Kết Sprint 3 (Tuần 3: `2026-12-28` → `2027-01-02`)

- **Nhánh tổng hợp:** `SP3`
- **Báo cáo chi tiết các cụm:** [SP3-T01](../tasks/SP3-T01-report.md) · [SP3-T02](../tasks/SP3-T02-report.md) · [SP3-T03](../tasks/SP3-T03-report.md) · [SP3-T04](../tasks/SP3-T04-report.md) · [SP3-T05](../tasks/SP3-T05-report.md) · [sprint-report.csv](./sprint-report.csv)
- **Tài liệu SRS sau rà soát:** [SRS.md (`v1.2`)](../../common/SRS.md) · [srs-review-checklist.md](../tasks/srs-review-checklist.md)
- **Biên bản họp tuần:** [weekly-meeting.md](./weekly-meeting.md) · [daily-meeting.md](./daily-meeting.md)

---

## 1. Tóm tắt kết quả chung (`5/5` thành viên hoàn thành đúng hạn)
- **Kiểm thử chức năng (Postman Functional):** Cả **5/5 cụm (22/22 REST API)** đã được kiểm tra kèm `pm.test(...)`, vá dứt điểm toàn bộ phần thiếu của Tuần 2 (`SP3-T02`, `SP3-T04`, `SP3-T05`), đạt tỷ lệ **Pass** trên toàn bộ các cụm. Leader đã gộp đủ 22 endpoint vào [Smart-Irrigation-All-22-Endpoints.postman_collection.json](../../../postman/collections/Smart-Irrigation-All-22-Endpoints.postman_collection.json).
- **Kiểm thử hiệu năng (Performance Testing):** `5/5` cụm đều đã có số liệu thực đo (`5 VUs` bắt buộc và `10 VUs` ở `T01`, `T02`, `T04`) trong 60 giây mỗi lượt.
- **Rà soát SRS:** Hoàn tất đối chiếu toàn bộ **NFR + `FR-01` → `FR-05`**, nâng cấp [SRS.md](../../common/SRS.md) từ `v1.0` → **`v1.2`**.

---

## 2. Tổng hợp số liệu Functional & Performance theo cụm

| Cụm / Task | Thành viên | Kết quả Functional | Kết quả Performance (`5 VUs` / `60s`) | Kết quả Performance (`10 VUs` / `60s`) | Trạng thái SRS |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **`SP3-T01`** Health & Config *(4 API)* | Nguyễn Hoàng Triều | **14/14 Pass** (`28/28` assert) | `5,325` req · `88.71 req/s` · Avg `56.35ms` · **P95 `95.02ms`** · `0.00%` err | `7,769` req · `129.31 req/s` · Avg `77.28ms` · **P95 `105.74ms`** · `0.00%` err | `Khớp` *(v1.1)* |
| **`SP3-T02`** Soil, Rain & Advice *(5 API)* | Nguyễn Trọng Đăng | **10/10 Pass** (`22/22` assert) | `931` req · `15.58 req/s` · Avg `277.45ms` · **P95 `2394.12ms`** · Err `0.43%` *(Fail `0%`)* | `1,860` req · `30.16 req/s` · Avg `280.36ms` · **P95 `2393.15ms`** · Err `0.11%` *(Fail `0%`)* | `Khớp` *(v1.2)* |
| **`SP3-T03`** Zones & Upload Ảnh *(3 API)* | Nguyễn Quốc Huy | **49/49 Pass** (`99/99` assert) | `413` req · `6.07 req/s` · Avg `675.56ms` · **P95 `2010.28ms`** · `0.00%` err | *(chưa chạy riêng mức 10 VUs)* | `Khớp / Lệch` *(v1.2)* |
| **`SP3-T04`** Telemetry & Commands *(6 API)* | Nguyễn Minh Chung | **14/14 Pass** (`28/28` check) | `11,457` req · `190.41 req/s` · Avg `2.28ms` · **P95 `3.79ms`** · `0.00%` err | `14,563` req · `242.05 req/s` · Avg `3.94ms` · **P95 `7.11ms`** · `0.00%` err | `Khớp / Thiếu` *(v1.2)* |
| **`SP3-T05`** Push Notifications *(4 API)* | Nguyễn Lê Gia Bảo | **Pass** (`TC-SP3-T05-01..09`) | `2,540` req · `41.73 req/s` · Avg `71.09ms` · **P95 `259.43ms`** · `0.00%` err | *(chưa chạy riêng mức 10 VUs)* | `Khớp` *(v1.2)* |

---

## 3. Các lỗi Backend & Điểm nghẽn thực tế phát hiện được trong Sprint 3
1. **Lỗi thứ tự validate và ghi DB tại `zones.ts:169-186` (`SP3-T03`):** `saveZoneProfile()` được gọi trước khi kiểm tra hợp lệ `stopThreshold` → gửi đồng thời profile hợp lệ + `stopThreshold` sai trả `400` nhưng vẫn ghi đè dữ liệu profile vào DB.
2. **Race Condition khi ghi/xóa ảnh đồng thời trên cùng zone (`SP3-T03`):** Quá trình `POST /photo` và `DELETE /photo` dưới tải `5 VUs` không có lock/transaction theo `zoneId`, để lại **40 file ảnh mồ côi** trong `data/uploads/`.
3. **Điểm nghẽn độ trễ ở các API ghi DB + publish MQTT đồng bộ (`SP3-T02`, `SP3-T03`):** `POST /advice/apply` (`Avg ~2.38s`) và `PUT /zones/T001` (`P95 ~2.01s`) chậm rõ rệt so với API chỉ đọc (`4–106ms`) do chờ publish MQTT QoS-1 tuần tự tới broker công khai + ghi Neon PostgreSQL từ xa.
4. **Thông báo lỗi HTTP `413` chưa đồng nhất (`SP3-T01`, `SP3-T03`):** Upload ảnh vượt `4mb` trả HTTP `413` kèm JSON `{ "error": "Internal server error" }` thay vì `"Payload too large"`.

---

## 4. Ghi chú phần mở rộng Tuần 4 (SonarQube & GitHub Actions)
- Nhiệm vụ bổ sung về **SonarCloud + GitHub Actions Automation** đã được Leader chuẩn bị sẵn trên nhánh `feat/SP3-sonarqube-ci` (`57f4bc8`), chưa kịp công bố cho thành viên vào ngày Thứ 6 (`2027-01-01`) nên được chuyển chính thức sang **Tuần 4**.
