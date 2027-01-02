# Báo Cáo Thực Thi `SP4-T03` — SonarQube & Quality Gate

- **Task ID:** `SP4-T03`
- **Thành viên:** Nguyễn Quốc Huy
- **Nhánh Git:** `feat/SP4-T03-sonar-security-zones-web`
- **Trụ cột SonarQube phụ trách:** **Security (`Vulnerabilities` & `Security Hotspots`)**
- **Phạm vi file phụ trách:** `http/routes/zones.ts`, `uploads.ts`, `zone-profile-repository.ts`, `zone-settings-repository.ts`, `Code/Frontend/Web`
- **Trạng thái hiện tại:** `To Do`

---

## 1. Tiến độ thực hiện theo bước *(Leader theo dõi làm tới đâu)*

| Bước | Nội dung công việc | Trạng thái (`Pending`/`In Progress`/`Done`) | Ngày hoàn thành | Ghi chú / Link bằng chứng |
| :---: | :--- | :---: | :---: | :--- |
| **B1** | Tách nhánh `feat/SP4-T03-sonar-security-zones-web` từ `SP4` & chạy được Backend + Web + xem SonarQube | `Pending` | — | — |
| **B2** | Ghi nhận đủ số liệu **Before** (Security Hotspots, Vulnerabilities, Bugs) cụm Zones/Upload/Web | `Pending` | — | — |
| **B3** | Review `100%` Security Hotspots (`uploads.ts`, Web) & sửa 2 bug tồn đọng từ Sprint 3 | `Pending` | — | — |
| **B4** | Chạy lại `tsc` + `npm run lint` Web + **49/49 Postman `SP3-T03`** & ghi số liệu **After** | `Pending` | — | — |
| **B5** | Điền đủ Mục 2–6 báo cáo này & mở Pull Request vào `SP4` | `Pending` | — | — |

---

## 2. Số liệu SonarQube của module (`Before` vs `After`)

- **Ảnh chụp Dashboard / PR Check:** *(lưu ảnh vào `docs/week4/reports/evidence/SP4-T03-before.png` & `SP4-T03-after.png`)*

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
| 1 | `Pending` | — | — | *(điền sau khi quét)* | — |
| 2 | `Pending` | — | — | *(điền sau khi quét)* | — |

---

## 4. Xử lý lỗi tồn đọng từ Sprint 3

| Hạng mục tồn đọng | Tình trạng (`Fixed` / `N/A`) | Mô tả cách sửa & Commit |
| :--- | :---: | :--- |
| 1) `zones.ts:169-186` gọi `saveZoneProfile()` trước khi validate `stopThreshold` | `Pending` | *(Chuyển validate `stopThreshold` lên trước bước ghi DB)* |
| 2) Race condition `POST`/`DELETE photo` đồng thời tạo 40 file ảnh mồ côi | `Pending` | *(Khóa theo `zoneId` hoặc đảm bảo xóa file cũ an toàn khi ghi đè/xóa)* |

---

## 5. Kết quả Regression Test

| Hạng mục kiểm tra | Lệnh / Bộ test sử dụng | Kết quả | Ghi chú số liệu |
| :--- | :--- | :---: | :--- |
| **Backend TypeScript Check** | `npx tsc --noEmit` | `Pending` | — |
| **Web Frontend Lint** | `npm run lint` (`Code/Frontend/Web`) | `Pending` | — |
| **Postman Functional (`SP3-T03`)** | `SP2-T03-zones.postman_collection.json` | `Pending` | Mục tiêu `49/49 Pass` |
| **Unit Test / Coverage** | `N/A` | `N/A` | — |

---

## 6. Tóm tắt 3 ý trình bày 5 phút tại Weekly Meeting (`2027-01-08`)
1. **Vulnerability khác Security Hotspot như thế nào trong SonarQube:** *(điền)*
2. **Cách xử lý Security Hotspot ở `uploads.ts` & sửa 2 bug Sprint 3 ở cụm Zones:** *(điền)*
3. **Kết quả Before/After & kiểm chứng 49/49 Postman không lỗi:** *(điền)*
