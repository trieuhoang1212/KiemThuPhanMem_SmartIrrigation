# Báo Cáo Thực Thi `SP4-T01` — SonarQube & Quality Gate

- **Task ID:** `SP4-T01`
- **Thành viên:** Nguyễn Hoàng Triều *(Leader / Scrum Master)*
- **Nhánh Git:** `feat/SP4-T01-sonar-ci-config`
- **Trụ cột SonarQube phụ trách:** **Quality Gate & GitHub Actions CI/CD Automation**
- **Phạm vi file phụ trách:** `sonar-project.properties`, `.github/workflows/sonarcloud.yml`, `server.ts`, `config.ts`, `retention.ts`, `http/routes/config.ts`
- **Trạng thái hiện tại:** `In Progress` *(đã dựng CI & tài liệu khung trên `SP4`, chờ kích hoạt `SONAR_TOKEN` & chạy Baseline Scan)*

---

## 1. Tiến độ thực hiện theo bước *(Leader theo dõi làm tới đâu)*

| Bước | Nội dung công việc | Trạng thái (`Pending`/`In Progress`/`Done`) | Ngày hoàn thành | Ghi chú / Link bằng chứng |
| :---: | :--- | :---: | :---: | :--- |
| **B1** | Tạo nhánh `SP4`, cấu hình `sonar-project.properties` & `.github/workflows/sonarcloud.yml`, viết hướng dẫn + template cho nhóm | `Done` | `2027-01-02` | Commit `1517eb4` + template chuẩn |
| **B2** | Kích hoạt `SONAR_TOKEN`, chạy **Baseline Scan** & điền số liệu Before cho toàn repo | `Pending` | — | — |
| **B3** | Audit & sửa cảnh báo SonarQube ở `server.ts` / `config.ts` / `retention.ts` + sửa lỗi HTTP `413` từ Sprint 3 | `Pending` | — | — |
| **B4** | Chạy lại `npx tsc --noEmit` + **Postman `SP3-T01` (`14/14`)** & chạy Re-scan After | `Pending` | — | — |
| **B5** | Hoàn thiện mục 2–6 của báo cáo này & tổng hợp Quality Gate cho cả nhóm | `Pending` | — | — |

---

## 2. Số liệu SonarQube của module (`Before` vs `After`)

- **Ảnh chụp Dashboard / PR Check:** *(lưu ảnh vào `docs/week4/reports/evidence/SP4-T01-before.png` & `SP4-T01-after.png`)*

| Chỉ số | Before (Baseline) | After (Sau khi sửa) | Chênh lệch | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| **Bugs (Reliability)** | `Pending` | `Pending` | — | — |
| **Vulnerabilities (Security)** | `Pending` | `Pending` | — | — |
| **Security Hotspots** | `Pending` | `Pending` | — | — |
| **Code Smells (Maintainability)** | `Pending` | `Pending` | — | — |
| **Duplicated Lines (%)** | `Pending` | `Pending` | — | — |
| **Coverage (%)** | `Pending` | `Pending` | — | — |

---

## 3. Chi tiết các Rule ID đã phân tích & sửa / giải trình

| STT | Rule ID & Tên rule | File : Dòng | Mức độ | Giải thích bằng lời mình | Cách đã sửa / Giải trình & Commit |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `Pending` | — | — | *(điền sau Baseline Scan)* | — |
| 2 | `Pending` | — | — | *(điền sau Baseline Scan)* | — |

---

## 4. Xử lý lỗi tồn đọng từ Sprint 3

| Hạng mục tồn đọng | Tình trạng (`Fixed` / `N/A`) | Mô tả cách sửa & Commit |
| :--- | :---: | :--- |
| `server.ts`: Upload ảnh vượt `4mb` trả HTTP `413` nhưng JSON đang báo `{ "error": "Internal server error" }` | `Pending` | *(Cập nhật error handler để trả message chuẩn `Payload too large` cho status `413`)* |

---

## 5. Kết quả Regression Test

| Hạng mục kiểm tra | Lệnh / Bộ test sử dụng | Kết quả | Ghi chú số liệu |
| :--- | :--- | :---: | :--- |
| **Backend TypeScript Check** | `npx tsc --noEmit` | `Pending` | — |
| **Frontend Lint** | `N/A` | `N/A` | — |
| **Postman Functional (`SP3-T01`)** | `SP2-T01 - Health & Garden Config.postman_collection.json` | `Pending` | Mục tiêu `14/14 Pass` |
| **Unit Test / Coverage** | `N/A` | `N/A` | — |

---

## 6. Tóm tắt 3 ý trình bày 5 phút tại Weekly Meeting (`2027-01-08`)
1. **Quality Gate & GitHub Actions hoạt động thế nào:** *(điền)*
2. **Ví dụ 1 cảnh báo thực tế ở `server.ts`/`config.ts` đã gặp và sửa:** *(điền)*
3. **Tổng kết Before/After toàn repo sau tuần 4:** *(điền)*
