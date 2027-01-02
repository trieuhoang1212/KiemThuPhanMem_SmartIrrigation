# [TEMPLATE CHUẨN] Báo Cáo Cá Nhân Tuần — Rà Soát SRS & Kết Quả Kiểm Thử

> **Hướng dẫn sử dụng chung cho 5/5 thành viên (dùng để họp Weekly & xuất nộp `.pdf` cho giảng viên):**
> 1. Mỗi thành viên sao chép template này thành file riêng theo quy ước tên:
>    - Markdown: `docs/week<X>/reports/SP<X>-T0<Y>-weekly-report.md`
>    - File nộp PDF: **`SP<X>-T0<Y>-SRS-BaoCao-<HoTenKhongDau>.pdf`** *(VD: `SP3-T01-SRS-BaoCao-NguyenHoangTrieu.pdf`)*
> 2. **Giữ nguyên cấu trúc 6 mục** dưới đây để cả nhóm có cùng một khuôn thống nhất khi trình bày Weekly và nộp báo cáo.

---

## 1. Thông tin chung

| Trường thông tin | Nội dung |
| :--- | :--- |
| **Sprint / Tuần báo cáo** | `Sprint ... — Tuần ...` *(VD: Sprint 3 — Tuần 3: 2026-12-28 → 2027-01-02)* |
| **Mã công việc (Task ID)** | `SP...-T0...` |
| **Thành viên thực hiện** | `Họ và tên` *(Vai trò: Leader / Thành viên)* |
| **Nhánh Git & Commit** | `feat/SP...` (`<commit-hash>`) |
| **Mục SRS phụ trách** | *(VD: Kiến trúc + NFR + FR-01: Health & Garden Config)* |
| **File code / Bộ test đối chiếu** | *(Liệt kê các file Backend/Frontend & file Postman Collection tương ứng)* |
| **Trạng thái hoàn thành** | `Hoàn thành đúng hạn` / `Đang xử lý` |

---

## 2. Tóm tắt phần SRS phụ trách & Main Flow nghiệp vụ
*(Trình bày ngắn gọn 3–5 dòng để chứng minh đã hiểu luồng hoạt động của cụm mình đang kiểm thử.)*

- **Mục tiêu chức năng:** *(Mô tả cụm API / màn hình này dùng để làm gì trong hệ thống Smart Irrigation).*
- **Main Flow xử lý chính:**
  1. **Đầu vào (Input):** *(Request / Trigger / Sự kiện người dùng).*
  2. **Kiểm tra & Xử lý (Logic):** *(Validate gì, gọi hàm nào, xử lý ra sao).*
  3. **Lưu trữ & Đồng bộ:** *(Ghi/đọc bảng PostgreSQL nào, gửi lệnh MQTT hay WebSocket nào).*
  4. **Đầu ra (Output):** *(HTTP status code & dữ liệu trả về khi đúng / khi lỗi).*

---

## 3. Kết quả Rà soát SRS (`SRS.md` ↔ `Code` ↔ `Testcases`)

| STT | Yêu cầu / Endpoint trong SRS | File Code đối chiếu | Trạng thái (`Khớp` / `Lệch` / `Thiếu`) | Chi tiết phát hiện & Nội dung đã cập nhật vào SRS |
| :---: | :--- | :--- | :---: | :--- |
| 1 | *(VD: `GET /api/health`)* | `src/server.ts` | `Khớp` | *(Ghi rõ điều kiện đúng/sai, mã lỗi thực tế)* |
| 2 | *(VD: `GET /api/config/changes`)* | `src/http/routes/config.ts` | `Thiếu` → `Đã vá` | *(Ghi chi tiết code xử lý mà SRS bản đầu còn thiếu)* |
| ... | ... | ... | ... | ... |

---

## 4. Kết quả Thực thi Kiểm thử

### 4.1. Kiểm thử Chức năng / Tĩnh *(Postman / Unit Test / SonarQube)*
- **Tổng số test case / assertions:** `... / ... Pass` *(tỷ lệ Pass: `...%`)*
- **Môi trường chạy:** *(VD: Backend `localhost:3001`, Neon PostgreSQL, MQTT Broker ...)*

| Mã Testcase | Kịch bản / API kiểm thử | Kỳ vọng | Thực tế | Kết quả |
| :--- | :--- | :---: | :---: | :---: |
| `TC-...-01` | *(Mô tả ngắn kịch bản hợp lệ)* | `200` | `200` | `Pass` |
| `TC-...-02` | *(Mô tả ngắn kịch bản biên / lỗi)* | `400` / `404` | `...` | `Pass` |

### 4.2. Kiểm thử Hiệu năng / Chất lượng Code *(Performance / SonarQube)*

| Mức tải / Chỉ số | Tổng Request / Số lượng | Throughput (`req/s`) / Before | Avg / P95 (`ms`) / After | Error % / Đánh giá |
| :--- | :---: | :---: | :---: | :---: |
| **`5 VUs` (`60s`)** | `...` | `...` | `... / ...` | `...%` |
| **`10 VUs` (`60s`)** | `...` | `...` | `... / ...` | `...%` |

*(Gắn ảnh chụp biểu đồ / Dashboard tại `docs/week<X>/reports/evidence/...` nếu có).*

---

## 5. Bug / Sai lệch phát hiện được & Kế hoạch Fix

| Mã Bug | Vị trí Code (`File : Dòng`) | Mô tả lỗi / Điểm nghẽn / Sai lệch | Mức độ | Trạng thái (`Đã Fix` / `Chuyển Sprint sau`) |
| :---: | :--- | :--- | :---: | :---: |
| `BUG-01` | *(VD: `zones.ts:169-186`)* | *(Mô tả ngắn lỗi phát hiện được)* | `Major` | *(Commit fix hoặc kế hoạch SP4)* |

---

## 6. Tóm tắt báo cáo Weekly Meeting *(Trình bày 3–5 phút)*
1. **Tuần này đã hoàn thành được gì (gắn với SRS & Test)?** *(1–2 câu)*
2. **Điểm quan trọng nhất rút ra sau khi đối chiếu code với SRS:** *(1–2 câu)*
3. **Vướng mắc (Blocker) & Việc làm tiếp theo tuần tới:** *(1–2 câu)*

---

## Phụ lục: Cách xuất file `.pdf` đồng nhất để nộp giảng viên
- **Cách 1 (VS Code — Khuyên dùng):** Cài extension *Markdown PDF* → mở file `.md` → chuột phải → **Markdown PDF: Export (pdf)** → đặt đúng tên `SP<X>-T0<Y>-SRS-BaoCao-<HoTen>.pdf`.
- **Cách 2 (Google Docs / Trình duyệt):** Mở preview Markdown (hoặc dán vào Google Docs dùng style tiêu chuẩn) → `Ctrl + P` → chọn **Save as PDF** (khổ A4, lề Default, bật *Background graphics* để giữ khung bảng đẹp).
