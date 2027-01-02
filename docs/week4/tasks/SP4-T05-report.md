# Báo Cáo Thực Thi `SP4-T05` — SonarQube & Quality Gate

- **Task ID:** `SP4-T05`
- **Thành viên:** Nguyễn Lê Gia Bảo
- **Nhánh Git:** `feat/SP4-T05-sonar-duplication-coverage-push`
- **Trụ cột SonarQube phụ trách:** **Duplications (`% Lặp code`), Secrets & Test Coverage (`lcov`)**
- **Phạm vi file phụ trách:** `http/routes/push.ts`, `push.ts`, `push-repository.ts`, `alerts.ts`, `Code/Frontend/Mobile/src`
- **Trạng thái hiện tại:** `To Do`

---

## 1. Tiến độ thực hiện theo bước *(Leader theo dõi làm tới đâu)*

| Bước | Nội dung công việc | Trạng thái (`Pending`/`In Progress`/`Done`) | Ngày hoàn thành | Ghi chú / Link bằng chứng |
| :---: | :--- | :---: | :---: | :--- |
| **B1** | Tách nhánh `feat/SP4-T05-sonar-duplication-coverage-push` từ `SP4` & chạy được Backend + xem SonarQube trên GitHub Actions/SonarCloud *(không cần Docker nếu máy treo)* | `Pending` | — | — |
| **B2** | Ghi nhận đủ số liệu **Before** (Duplication %, Secrets, Code Smells, Coverage) ở `alerts.ts`, `push.ts` & Mobile | `Pending` | — | — |
| **B3** | Giảm lặp code trong `alerts.ts` *(nếu có cảnh báo)* & thử viết `1–2` unit test bằng `node --test` xuất `lcov.info` | `Pending` | — | — |
| **B4** | Chạy lại `tsc` + `npm run lint` Mobile + **Postman Push** & ghi số liệu **After** | `Pending` | — | — |
| **B5** | Điền đủ Mục 2–6 báo cáo này (kèm log từng case Postman Push) & mở Pull Request vào `SP4` | `Pending` | — | — |

---

## 2. Số liệu SonarQube của module (`Before` vs `After`)

- **Ảnh chụp Dashboard / PR Check:** *(lưu ảnh vào `docs/week4/reports/evidence/SP4-T05-before.png` & `SP4-T05-after.png`)*

| Chỉ số | Before (Baseline) | After (Sau khi sửa) | Chênh lệch | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| **Bugs (Reliability)** | `Pending` | `Pending` | — | — |
| **Vulnerabilities (Security)** | `Pending` | `Pending` | — | — |
| **Security Hotspots** | `Pending` | `Pending` | — | — |
| **Code Smells (Maintainability)** | `Pending` | `Pending` | — | — |
| **Duplicated Lines (%)** | `Pending` | `Pending` | — | — |
| **Coverage (%)** | `Pending` | `Pending` | — | *(Thử nghiệm bằng `node --test` + `lcov`)* |

---

## 3. Chi tiết các Rule ID đã phân tích & sửa / giải trình

| STT | Rule ID & Tên rule | File : Dòng | Mức độ | Giải thích bằng lời mình | Cách đã sửa / Giải trình & Commit |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `Pending` | — | — | *(điền sau khi quét)* | — |
| 2 | `Pending` | — | — | *(điền sau khi quét)* | — |

---

## 4. Xử lý lỗi tồn đọng từ Sprint 3 & Fix bug phát hiện khi test

| Hạng mục tồn đọng / Bug tìm thấy | Tình trạng (`Fixed` / `Pending`) | Mô tả cách sửa & Commit |
| :--- | :---: | :--- |
| 1) Bổ sung log kiểm thử chi tiết từng case Functional Postman Push *(Sprint 3 chưa có file report riêng)* | `Pending` | *(Ghi rõ kết quả Pass/Fail từng request `01`, `02`, `02A`, `02B`, `03`, `03A`, `04`, `04A` + `404`)* |
| 2) `POST /notifications/test` đang hardcode `Greenflow`, chưa đọc `title`/`body` từ request + giảm lặp ở `alerts.ts` | `Pending` | *(Hỗ trợ optional `title`/`body` fallback mặc định `Greenflow` nếu giữ tương thích, đồng thời giảm lặp `alerts.ts`)* |

---

## 5. Kết quả Regression Test

| Hạng mục kiểm tra | Lệnh / Bộ test sử dụng | Kết quả | Ghi chú số liệu |
| :--- | :--- | :---: | :--- |
| **Backend TypeScript Check** | `npx tsc --noEmit` | `Pending` | — |
| **Mobile Frontend Lint** | `npm run lint` (`Code/Frontend/Mobile`) | `Pending` | — |
| **Postman Functional (`Push`)** | `SP2-T05-push.postman_collection.json` | `Pending` | — |
| **Unit Test / Coverage** | `node --experimental-strip-types --test --experimental-test-coverage` | `Pending` | — |

---

## 6. Tóm tắt 3 ý trình bày 5 phút tại Weekly Meeting (`2027-01-08`)
1. **Duplications & Hardcoded Secrets trên SonarQube là gì:** *(điền)*
2. **Cách SonarQube đọc Coverage (`lcov`) & demo unit test nhỏ đã chạy:** *(điền)*
3. **Kết quả Before/After cho `alerts.ts`, `push.ts` & Mobile Expo:** *(điền)*
