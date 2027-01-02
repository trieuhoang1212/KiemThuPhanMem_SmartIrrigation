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
| **B3** | Audit & sửa cảnh báo SonarQube ở `server.ts` / `config.ts` / `retention.ts` + sửa hết các tồn đọng `SP3-T01` (HTTP `413`, cấu hình MQTT broker ổn định, đồng bộ Master 22 API) | `Pending` | — | — |
| **B4** | Chạy lại `npx tsc --noEmit` + chạy trực tiếp **Postman Runner (`14/14` & Perf)** với MQTT thật + Re-scan After | `Pending` | — | — |
| **B5** | Hoàn thiện mục 2–6 của báo cáo này theo khuôn [WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md](../../common/WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md), xuất `.pdf` & tổng hợp Quality Gate cho nhóm | `Pending` | — | — |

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

## 4. Xử lý lỗi & Phần chưa hoàn chỉnh từ `SP3-T01` chuyển sang `SP4`

| Hạng mục tồn đọng | Tình trạng (`Fixed` / `Pending`) | Mô tả cách sửa / Hoàn thiện & Commit |
| :--- | :---: | :--- |
| 1) `server.ts:83-99`: Upload ảnh vượt `4mb` trả HTTP `413` nhưng JSON đang báo `{ "error": "Internal server error" }` | `Pending` | *(Cập nhật error handler trả message chuẩn `"Payload too large"` cho status `413`)* |
| 2) `test.mosquitto.org:1883` bị `ETIMEDOUT` khi chạy `SP3-T01` (phải giả lập broker cục bộ & chạy bằng Node runner) | `Pending` | *(Chốt cấu hình MQTT broker ổn định trong `.env.example`/hướng dẫn và chạy lại trực tiếp trên Postman Desktop Runner)* |
| 3) Đồng bộ Master Collection `Smart-Irrigation-All-22-Endpoints` & chuẩn hóa báo cáo `.pdf` theo khuôn chung | `Pending` | *(Gộp lại đủ case/assertion mới từ `SP3-T02..T05` và xuất báo cáo `.pdf` theo [WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md](../../common/WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md))* |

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
