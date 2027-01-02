# Kế Hoạch Sprint 4 - Tuần 4 (`docs/week4/plans`)

- **Thời gian:** Tuần 4 (`2027-01-04` → `2027-01-09`, tổng kết Weekly Meeting tối Thứ 6 `2027-01-08`, báo cáo Thứ 7 `2027-01-09`)
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Nhánh làm việc chung Tuần 4:** `SP4` *(tách từ `SP3` sau khi chốt Sprint 3)*
- **Công nghệ mới áp dụng:** **SonarQube / SonarCloud** (`https://github.com/SonarSource/sonarqube`) kết hợp **GitHub Actions CI/CD** ([sonarcloud.yml](../../../.github/workflows/sonarcloud.yml))
- **Thành viên (5/5 người):**
  1. Nguyễn Hoàng Triều (Leader / Scrum Master) — `SP4-T01`
  2. Nguyễn Trọng Đăng — `SP4-T02`
  3. Nguyễn Quốc Huy — `SP4-T03`
  4. Nguyễn Minh Chung — `SP4-T04`
  5. Nguyễn Lê Gia Bảo — `SP4-T05`

---

## 1. Mục tiêu Sprint 4 (Kiểm thử đi đôi với Fix Bug — Giảm lỗi thực tế)
- **Nguyên tắc chung dài hạn ([TESTING_CHARTER_RULES.md](../../common/TESTING_CHARTER_RULES.md) & [QA_BUG_FIX_RULE.md](../../common/QA_BUG_FIX_RULE.md)):** Mọi hoạt động kiểm thử từ Tuần 4 trở đi phải thực hiện khép kín **`Test → Phát hiện lỗi → Thành viên tự Fix Bug trong code → Re-test & Regression chứng minh số lượng bug giảm (After < Before)`**.

1. **100% thành viên tự tay vận hành & hiểu SonarQube:** Không dồn việc cài/xem cho Leader. Mỗi bạn đều tự chạy phân tích *(SonarQube Docker local `localhost:9000` hoặc PR Check trên SonarCloud/GitHub Actions)*, tự đọc Rule ID trên module mình và giải thích được lý do cảnh báo.
2. **Chia 5 trụ cột SonarQube thành 5 mảnh ghép:**
   - `SP4-T01` (Triều): **Quality Gate & GitHub Actions CI/CD** + Server/Config (`server.ts`, `config.ts`, `retention.ts`).
   - `SP4-T02` (Đăng): **Maintainability (`Code Smells`, `Cognitive Complexity`)** trên cụm Soil/Rain/Advice (`zone-advice.ts`, `config-view.ts`).
   - `SP4-T03` (Huy): **Security (`Vulnerabilities` & `Security Hotspots`)** trên cụm Zones/Upload (`zones.ts`, `uploads.ts`) + Web Next.js.
   - `SP4-T04` (Chung): **Reliability (`Bugs`, `Async/Promise` & Error Handling)** trên cụm Telemetry/Commands/Realtime/MQTT.
   - `SP4-T05` (Bảo): **Duplications (`% Lặp code`), Hardcoded Secrets & Test Coverage** trên cụm Push/Alerts + Mobile Expo.
3. **Bắt buộc tự Fix hết Bug lộ ra từ Tuần 3 & lỗi SonarQube mới tìm thấy (`Before > After`):**
   - `T01` (Triều): Sửa message HTTP `413` ở `server.ts:83-99`, chốt MQTT broker ổn định thay `test.mosquitto.org` timeout để chạy lại `14/14` trên Postman Desktop thật, đồng bộ lại collection tổng 22 API, và hoàn chỉnh báo cáo `.pdf` chuẩn.
   - `T02` (Đăng): Tối ưu publish MQTT song song cho `POST /advice/apply` (giảm độ trễ `~2.38s` & timeout ở `SP3-T02`) + refactor giảm Complexity ở `zone-advice.ts`.
   - `T03` (Huy): Sửa bug thứ tự `saveZoneProfile()` trong `zones.ts:169-186` + sửa Race Condition upload/xóa ảnh gây 40 file ảnh mồ côi + review Security Hotspots.
   - `T04` (Chung): Sửa triệt để các Bugs Reliability (`async/promise`, null-check, SQL) ở Telemetry/Commands/Realtime.
   - `T05` (Bảo): Giảm lặp code ở `alerts.ts`, kiểm tra hỗ trợ payload tùy biến (fallback `Greenflow`) cho `POST /notifications/test`, viết unit test `node --test` đo Coverage và bổ sung log Postman Push.
4. **Kiểm chứng hiểu bài tại Weekly Meeting tối Thứ 6 (`2027-01-08`):** Mỗi bạn trình bày **5 phút** lỗi mình đã phát hiện, cách tự fix bug trong code và kết quả re-test giảm bug.

> Xem hướng dẫn cài đặt & thực hành từng bước cho cả 5 bạn tại: [huong-dan-sonarqube-tuan4.md](./huong-dan-sonarqube-tuan4.md)

---

## 2. Phân công tổng quan Tuần 4 (`SP4-T01` → `SP4-T05`)

| Task ID | Thành viên | Nhánh riêng | Trụ cột SonarQube phụ trách | Phạm vi code & việc làm chính | Thời gian | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :---: | :---: |
| **SP4-T01** | Nguyễn Hoàng Triều (Leader) | `feat/SP4-T01-sonar-ci-config` | Quality Gate & GitHub CI/CD | Thiết lập CI + Quality Gate, Baseline/Re-scan, fix HTTP `413`, chốt MQTT ổn định, đồng bộ Master 22 API & chạy lại Postman thật + xuất PDF chuẩn. | 2027-01-04 → 2027-01-08 | `To Do` |
| **SP4-T02** | Nguyễn Trọng Đăng | `feat/SP4-T02-sonar-maintainability-advice` | Code Smells & Cognitive Complexity | Audit & refactor giảm Complexity ở `zone-advice.ts`, `config-view.ts`; tối ưu `POST /advice/apply`; re-test `10/10` Postman `SP3-T02`. | 2027-01-04 → 2027-01-08 | `To Do` |
| **SP4-T03** | Nguyễn Quốc Huy | `feat/SP4-T03-sonar-security-zones-web` | Vulnerabilities & Security Hotspots | Review Security Hotspots `uploads.ts` & Web Next.js; fix bug thứ tự `zones.ts:169-186` & race condition ảnh; re-test `49/49` Postman `SP3-T03`. | 2027-01-04 → 2027-01-08 | `To Do` |
| **SP4-T04** | Nguyễn Minh Chung | `feat/SP4-T04-sonar-reliability-realtime` | Reliability (`Bugs` & Async/Error) | Audit `telemetry`, `commands`, `realtime/*`, `mqtt-gateway.ts`, `db.ts`; fix Bugs/Async; re-test `tsc` + `14/14` Postman `SP3-T04`. | 2027-01-04 → 2027-01-08 | `To Do` |
| **SP4-T05** | Nguyễn Lê Gia Bảo | `feat/SP4-T05-sonar-duplication-coverage-push` | Duplications, Secrets & Coverage | Audit & giảm lặp `alerts.ts`, kiểm tra `POST /notifications/test`, audit Mobile Expo, viết unit test `node --test` xem Coverage (`lcov`); re-test Postman Push. | 2027-01-04 → 2027-01-08 | `To Do` |

---

## 3. Tiêu chí hoàn thành Tuần 4 (Definition of Done)
- [ ] Cả **5/5 thành viên** đẩy branch `feat/SP4-T0x-*` mở Pull Request vào `SP4` trước hết thứ 5 (`2027-01-07`) hoặc chiều thứ 6 (`2027-01-08`) và workflow GitHub Actions chạy xanh.
- [ ] Mỗi bạn có file báo cáo [SP4-T0x-report.md](../tasks/) chứng minh **số bug/cảnh báo giảm (`After < Before`)** kèm ảnh Dashboard, giải thích đúng **Rule ID** và **commit tự fix bug**.
- [ ] Bảng tổng kết [sonarqube-audit-checklist.md](../reports/sonarqube-audit-checklist.md) đạt `Quality Gate: Passed`, `0` Bugs mức Blocker/Critical, `100%` Security Hotspots đã review.
- [ ] `100%` thay đổi code đều chạy lại `npx tsc --noEmit` / `npm run lint` và Postman không làm fail API đã Pass ở Sprint 3.
- [ ] Họp **Weekly Meeting tối Thứ 6 (`2027-01-08`)**: cả 5 bạn trình bày đủ 5 trụ cột SonarQube và chốt `sprint-report.csv` cho Thứ 7 (`2027-01-09`).
