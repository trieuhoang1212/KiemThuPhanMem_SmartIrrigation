# [TEMPLATE CHUẨN] Báo Cáo Thực Thi `SP4-T0x` — SonarQube & Quality Gate

> **Quy định thống nhất toàn nhóm (BẮT BUỘC GIỮ NGUYÊN CẤU TRÚC MỤC 1 → MỤC 6):**
> Không tự đổi format hoặc thêm/bớt tiêu đề mục để Leader tổng hợp đồng bộ cho cả 5 thành viên. Mọi thành viên phải tuân thủ nguyên tắc **Test → Tự Fix Bug → Re-test chứng minh giảm lỗi (`After < Before`)** tại [QA_BUG_FIX_RULE.md](../../common/QA_BUG_FIX_RULE.md).

- **Task ID:** `SP4-T0x`
- **Thành viên:** `Họ và tên`
- **Nhánh Git:** `feat/SP4-T0x-...`
- **Trụ cột SonarQube phụ trách:** *(VD: Maintainability / Security Hotspots / Reliability / Duplication & Coverage)*
- **Phạm vi file phụ trách:** *(liệt kê đúng file trong backlog)*
- **Trạng thái hiện tại:** `To Do` *(cập nhật: `To Do` → `In Progress` → `PR Opened` → `Done`)*

---

## 1. Tiến độ thực hiện theo bước *(Leader theo dõi làm tới đâu)*

| Bước | Nội dung công việc | Trạng thái (`Pending`/`In Progress`/`Done`) | Ngày hoàn thành | Ghi chú / Link bằng chứng |
| :---: | :--- | :---: | :---: | :--- |
| **B1** | Tách nhánh `feat/SP4-T0x-*` từ `SP4` & chạy được chương trình / xem SonarQube | `Pending` | — | *(Ghi rõ chạy qua Docker local hay SonarCloud PR)* |
| **B2** | Ghi nhận đủ số liệu **Before** (Baseline Scan) của cụm mình | `Pending` | — | *(Ảnh / số liệu gốc)* |
| **B3** | Phân tích, sửa tối thiểu `2–3` cảnh báo / bug thật & giải trình Security Hotspots *(nếu có)* | `Pending` | — | *(Link commit)* |
| **B4** | Chạy lại Regression Test (`tsc` / `lint` / Postman) & ghi số liệu **After** | `Pending` | — | *(Kết quả Pass)* |
| **B5** | Điền đủ Mục 2–6 của file báo cáo này & mở PR vào `SP4` | `Pending` | — | *(Link PR)* |

---

## 2. Số liệu SonarQube của module (`Before` vs `After`)

- **Ảnh chụp Dashboard / PR Check:** *(lưu ảnh vào `docs/week4/reports/evidence/SP4-T0x-before.png` & `SP4-T0x-after.png` rồi chèn link)*

| Chỉ số | Before (Baseline) | After (Sau khi sửa) | Chênh lệch | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| **Bugs (Reliability)** | `Pending` | `Pending` | — | — |
| **Vulnerabilities (Security)** | `Pending` | `Pending` | — | — |
| **Security Hotspots** | `Pending` | `Pending` | — | *(Số đã review Safe/Fixed)* |
| **Code Smells (Maintainability)** | `Pending` | `Pending` | — | — |
| **Duplicated Lines (%)** | `Pending` | `Pending` | — | — |
| **Coverage (%)** | `Pending` | `Pending` | — | *(Nếu có)* |

---

## 3. Chi tiết các Rule ID đã phân tích & sửa / giải trình *(tối thiểu 2–3 rule)*

| STT | Rule ID & Tên rule | File : Dòng | Mức độ (`Blocker`/`Critical`/`Major`/`Minor`/`Hotspot`) | Giải thích bằng lời mình *(Tại sao SonarQube báo? Rủi ro nếu không sửa?)* | Cách đã sửa / Giải trình & Commit |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `*(VD: typescript:S3776)`* | `*(file.ts:45)*` | `Pending` | `*(tự diễn giải)*` | `*(commit hash hoặc lý do Safe)*` |
| 2 | `*(...)*` | `*(...)*` | `Pending` | `*(tự diễn giải)*` | `*(...)*` |

---

## 4. Xử lý lỗi tồn đọng từ Sprint 3 *(nếu được giao trong task)*

| Hạng mục tồn đọng | Tình trạng (`Fixed` / `N/A`) | Mô tả cách sửa & Commit |
| :--- | :---: | :--- |
| *(VD: Bug `zones.ts:169-186` / HTTP `413` / Bổ sung report `SP3-T05`)* | `Pending` | *(điền sau khi xử lý)* |

---

## 5. Kết quả Regression Test *(chứng minh không làm hỏng chức năng cũ)*

| Hạng mục kiểm tra | Lệnh / Bộ test sử dụng | Kết quả (`Pass` / `Fail` / `N/A`) | Ghi chú số liệu |
| :--- | :--- | :---: | :--- |
| **Backend TypeScript Check** | `npx tsc --noEmit` | `Pending` | — |
| **Frontend Lint** *(Web/Mobile nếu sửa)* | `npm run lint` | `Pending` | — |
| **Postman Functional (`SP3`)** | *(Tên collection cụm mình)* | `Pending` | *(VD: 14/14 Pass)* |
| **Unit Test / Coverage** *(nếu có)* | `node --test --experimental-test-coverage` | `Pending` | — |

---

## 6. Tóm tắt 3 ý trình bày 5 phút tại Weekly Meeting (`2027-01-08`)
1. **Trụ cột SonarQube mình phụ trách là gì & ý nghĩa thực tế:** *(điền)*
2. **Ví dụ cụ thể 1 cảnh báo thật trong code mình đã gặp và sửa như thế nào:** *(điền)*
3. **Kết quả đạt được sau khi sửa & bài học rút ra:** *(điền)*
