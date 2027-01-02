# Tuần 4 (`SP4`: `2027-01-04` → `2027-01-09`) — Kế Hoạch Thực Thi

- **Nhánh chi tiết:** `SP4`
- **Báo cáo gộp chung:** [SPRINT_SUMMARY_AND_GRADING.md](../SPRINT_SUMMARY_AND_GRADING.md) · **Backlog CSV:** [sp4-tasks.csv](./sp4-tasks.csv)

## 1. Mục tiêu trọng tâm Tuần 4
1. Áp dụng **SonarQube / SonarCloud + GitHub Actions CI/CD** cho cả `5/5` thành viên (chia 5 trụ cột: Quality Gate, Code Smells, Security Hotspots, Bugs/Reliability, Duplications & Coverage).
2. Thực thi quy chuẩn **`Test → Fix Bug → Re-test (After < Before)`** ([QA_BUG_FIX_RULE.md](../common/QA_BUG_FIX_RULE.md)): thành viên trực tiếp sửa toàn bộ bug đã lộ ra ở Tuần 3 (`server.ts` HTTP `413`, `zones.ts:169-186`, race condition ảnh, tối ưu `POST /advice/apply`, `POST /notifications/test`) và các cảnh báo SonarQube.
3. Chuẩn hóa 1 khuôn báo cáo duy nhất & xuất `.pdf` theo [WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md](../common/WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md).

## 2. Phân công `SP4-T01` → `SP4-T05`
| Task ID | Thành viên | Trụ cột SonarQube | Việc Fix Bug & Hoàn thiện chính |
| :--- | :--- | :--- | :--- |
| **`SP4-T01`** | Nguyễn Hoàng Triều *(Leader)* | Quality Gate & CI/CD | Dựng SonarQube CI, Baseline/Re-scan, fix HTTP `413` `server.ts`, chốt MQTT broker ổn định, đồng bộ Master 22 API & xuất PDF chuẩn. |
| **`SP4-T02`** | Nguyễn Trọng Đăng | Code Smells & Complexity | Refactor `zone-advice.ts`/`config-view.ts`, tối ưu publish MQTT song song cho `POST /advice/apply`, re-test `10/10` Postman. |
| **`SP4-T03`** | Nguyễn Quốc Huy | Security Hotspots | Review Hotspots `uploads.ts`/Web, fix `saveZoneProfile()` `zones.ts:169-186` & race condition 40 ảnh mồ côi, re-test `49/49` Postman. |
| **`SP4-T04`** | Nguyễn Minh Chung | Reliability (Bugs & Async) | Audit & fix Bugs `async/await`, null-check, SQL ở `telemetry`/`commands`/`realtime`/`mqtt-gateway`, re-test `tsc` & `14/14` Postman. |
| **`SP4-T05`** | Nguyễn Lê Gia Bảo | Duplications & Coverage | Audit Secrets/Duplications `alerts.ts`/Mobile, kiểm tra `POST /notifications/test`, viết unit test `node --test` xuất `lcov` & bổ sung report Push. |
