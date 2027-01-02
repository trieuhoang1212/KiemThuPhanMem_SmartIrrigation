# Tuần 3 (`SP3`: `2026-12-28` → `2027-01-02`) — Tổng Kết & Chấm Điểm

- **Nhánh chi tiết:** `SP3`
- **Báo cáo gộp chung:** [SPRINT_SUMMARY_AND_GRADING.md](../SPRINT_SUMMARY_AND_GRADING.md) · **Bảng điểm:** [sp3-grading.csv](./sp3-grading.csv)

## 1. Đã làm được gì?
- **`5/5` cụm hoàn thành đúng hạn (`2026-12-30` → `2026-12-31`):**
  - `SP3-T01` (Triều): `14/14 Pass` (`28/28` assert), `5 VUs` (`88.71 req/s`, P95 `95.02ms`, `0%` err) & `10 VUs` (`129.31 req/s`, P95 `105.74ms`, `0%` err), gộp Master `22/22` API.
  - `SP3-T02` (Đăng): Vá xong Tuần 2 (`10/10 Pass`, `22/22` assert), `5 VUs` (`15.58 req/s`, Err `0.43%`) & `10 VUs` (`30.16 req/s`, Err `0.11%`).
  - `SP3-T03` (Huy): `49/49 Pass` (`99/99` assert), `5 VUs` (`413` req, `6.07 req/s`, P95 `2010.28ms`, `0%` err).
  - `SP3-T04` (Chung): Vá xong Tuần 2 (`14/14 Pass`, có `503` MQTT), `5 VUs` (`190.41 req/s`, P95 `3.79ms`) & `10 VUs` (`242.05 req/s`, P95 `7.11ms`).
  - `SP3-T05` (Bảo): Functional `Pass`, `5 VUs` (`2,540` req, `41.73 req/s`, P95 `259.43ms`, `0%` err) + ảnh `SP3-T05-perf.png`.
- **Rà soát SRS:** Nâng cấp `SRS.md` lên **`v1.2`** và hợp nhất 5 nhánh vào `SP3`.

## 2. Bug thực tế lộ ra & Thiếu sót còn lại
- **4 Bug / Điểm nghẽn Backend lộ ra:**
  1. `zones.ts:169-186`: `saveZoneProfile()` ghi DB trước khi validate `stopThreshold`.
  2. `zones.ts:275-303`: Race Condition `POST`/`DELETE photo` để lại **40 file ảnh mồ côi**.
  3. `server.ts:83-99`: Vượt `4mb` trả HTTP `413` nhưng body JSON báo `"Internal server error"`.
  4. `config.ts:41-82`: `POST /advice/apply` publish MQTT tuần tự gây trễ `Avg ~2.38s` (`0.43%` timeout ở `5 VUs`).
- **Thiếu sót:** Chưa công bố SonarQube vào Thứ 6 (chuyển `SP4`); `T03`/`T05` chưa chạy `10 VUs`; `T02`/`T04` quên cập nhật bảng chung; `T05` thiếu file report riêng & lỗi cột CSV.
- **Rút ra:** Chạy tải (`Performance`) + rà soát Code ↔ SRS tìm được bug thật; từ `SP4` phải sửa bug ngay khi test ra (`Test → Fix → Verify`).

## 3. Điểm & Trừ điểm Tuần 3
| Thành viên | Task | Điểm `SP3` | Lý do trừ điểm |
| :--- | :---: | :---: | :--- |
| Nguyễn Quốc Huy | `SP3-T03` | `9.5` | `-0.5`: Mới chạy `5 VUs`, chưa chạy thêm `10 VUs` |
| Nguyễn Hoàng Triều | `SP3-T01` | `9.0` | `-0.5`: Chạy local MQTT + Node runner thay Postman CLI; `-0.5`: Chưa kịp công bố SonarQube T6 |
| Nguyễn Minh Chung | `SP3-T04` | `9.0` | `-1.0`: Chưa tự cập nhật `week3-tasks`, `daily-meeting` & `sprint-report.csv` |
| Nguyễn Trọng Đăng | `SP3-T02` | `8.5` | `-0.5`: Dính file rác `Frontend/package-lock.json`; `-1.0`: Chưa cập nhật bảng chung |
| Nguyễn Lê Gia Bảo | `SP3-T05` | `7.5` | `-0.5`: Chưa chạy `10 VUs`; `-1.0`: Thiếu `SP3-T05-report.md` & collection mới; `-1.0`: Lỗi CSV/MD & thiếu `week3-tasks` |
