# Báo Cáo Thực Thi `SP4-T02` — SonarQube & Quality Gate

- **Task ID:** `SP4-T02`
- **Thành viên:** Nguyễn Trọng Đăng
- **Nhánh Git:** `feat/SP4-T02-sonar-maintainability-advice`
- **Trụ cột SonarQube phụ trách:** **Maintainability (`Code Smells` & `Cognitive Complexity`)**
- **Phạm vi file phụ trách:** `zone-advice.ts`, `garden-settings-repository.ts`, `domain.ts`, `garden-config.ts`, `http/config-view.ts`
- **Trạng thái hiện tại:** `To Do`

---

## 1. Tiến độ thực hiện theo bước *(Leader theo dõi làm tới đâu)*

| Bước | Nội dung công việc | Trạng thái (`Pending`/`In Progress`/`Done`) | Ngày hoàn thành | Ghi chú / Link bằng chứng |
| :---: | :--- | :---: | :---: | :--- |
| **B1** | Tách nhánh `feat/SP4-T02-sonar-maintainability-advice` từ `SP4` & chạy được Backend + xem Dashboard SonarQube | `Pending` | — | — |
| **B2** | Ghi nhận đủ số liệu **Before** (Code Smells, Cognitive Complexity) của cụm Soil/Advice | `Pending` | — | — |
| **B3** | Chọn và tự refactor sửa tối thiểu `2–3` Code Smells / Cognitive Complexity trong `zone-advice.ts` / `config-view.ts` | `Pending` | — | — |
| **B4** | Chạy lại `npx tsc --noEmit` + **10/10 Postman `SP3-T02`** & ghi số liệu **After** | `Pending` | — | — |
| **B5** | Điền đủ Mục 2–6 báo cáo này & mở Pull Request vào `SP4` | `Pending` | — | — |

---

## 2. Số liệu SonarQube của module (`Before` vs `After`)

- **Ảnh chụp Dashboard / PR Check:** *(lưu ảnh vào `docs/week4/reports/evidence/SP4-T02-before.png` & `SP4-T02-after.png`)*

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

## 4. Xử lý lỗi tồn đọng từ Sprint 3 & Fix bug phát hiện khi test

| Hạng mục tồn đọng / Bug tìm thấy | Tình trạng (`Fixed` / `Pending`) | Mô tả cách sửa & Commit |
| :--- | :---: | :--- |
| 1) `POST /advice/apply` publish MQTT tuần tự gây trễ `~2.38s` & timeout nhẹ (`0.43%`) khi tải `5 VUs` | `Pending` | *(Tối ưu publish MQTT song song bằng `Promise.allSettled` & chạy lại đo hiệu năng)* |
| 2) Các nhánh điều kiện phức tạp trong `zone-advice.ts` & `http/config-view.ts` | `Pending` | *(điền sau khi refactor)* |

---

## 5. Kết quả Regression Test

| Hạng mục kiểm tra | Lệnh / Bộ test sử dụng | Kết quả | Ghi chú số liệu |
| :--- | :--- | :---: | :--- |
| **Backend TypeScript Check** | `npx tsc --noEmit` | `Pending` | — |
| **Frontend Lint** | `N/A` | `N/A` | — |
| **Postman Functional (`SP3-T02`)** | `SP3-T02 - Soil & Advice.postman_collection.json` | `Pending` | Mục tiêu `10/10 Pass` |
| **Unit Test / Coverage** | `N/A` | `N/A` | — |

---

## 6. Tóm tắt 3 ý trình bày 5 phút tại Weekly Meeting (`2027-01-08`)
1. **Code Smells & Cognitive Complexity khác gì Bug thông thường:** *(điền)*
2. **Ví dụ 1 hàm phức tạp trong `zone-advice.ts` đã refactor gọn lại thế nào:** *(điền)*
3. **Kết quả sau sửa & chạy lại Postman `SP3-T02`:** *(điền)*
