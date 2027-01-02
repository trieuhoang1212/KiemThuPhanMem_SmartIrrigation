# Bộ Luật Chung Kiểm Thử Phần Mềm Của Nhóm (`Master Testing Charter`)

- **Cơ sở học thuật đối chiếu:** Giáo trình *Kiểm thử phần mềm* — **Chương II** (*Vai trò Testing trong vòng đời phát triển PM*) & **Chương III** (*Các kỹ thuật Kiểm thử tĩnh*).
- **Phạm vi áp dụng:** Quy chuẩn bắt buộc chung cho mọi Sprint từ **Tuần 4 (`SP4`)** trở về sau trên toàn bộ repository `KiemThuPhanMem_SmartIrrigation`.
- **Tài liệu bổ trợ:** [QA_BUG_FIX_RULE.md](./QA_BUG_FIX_RULE.md) · [SRS.md](./SRS.md)

---

## Luật 1 — Vòng đời khép kín: `Test → Fix Bug → Re-test → Regression` *(Chương II.3)*
1. **Không chỉ test để ghi nhận lỗi:** Thành viên nào kiểm thử và phát hiện bug/lỗi/cảnh báo thuộc phạm vi module mình thì **trực tiếp sửa lỗi đó trên code** (`Smart-Irrigation-System-IoT/Code/*`), không để tồn đọng sang tuần sau trừ khi được Leader phê duyệt hoãn.
2. **Bắt buộc Re-test (Confirmation Testing):** Sau khi sửa bug, phải chạy lại **chính xác test case từng thất bại** để xác nhận bug đã hết.
3. **Bắt buộc Regression Testing:** Chạy lại toàn bộ bộ test liên quan (`tsc`, `lint`, Postman, Unit/E2E test) để bảo đảm sửa lỗi cũ không làm phát sinh bug mới.
4. **Bảo trì bộ test hồi quy:** Khi thêm, sửa hoặc bỏ chức năng trong code/SRS, phải cập nhật lại Postman collection / Unit test / E2E script ngay trong cùng Pull Request.
5. **KPI bắt buộc:** Tổng số bug/cảnh báo thực tế sau mỗi đợt kiểm thử phải giảm (**`After < Before`**).

---

## Luật 2 — Phủ đủ 4 Mức Kiểm Thử & Nhóm Phi Chức Năng *(Chương II.2)*
Mỗi tính năng hoặc module cốt lõi khi hoàn thiện phải hướng tới đủ **4 mức kiểm thử**:
1. **Unit Testing (White-box):**
   - Với hàm xử lý nghiệp vụ, tính toán, validation mới hoặc vừa sửa bug: viết **Unit Test** độc lập (`node --experimental-strip-types --test --experimental-test-coverage`), kiểm tra đủ **dữ liệu biên (boundary), luồng lỗi (error handling paths), đường đi độc lập (independent paths)** và xuất độ bao phủ (`lcov`).
2. **Integration Testing (Tích hợp tăng dần / Incremental):**
   - Kiểm tra rõ giao tiếp liên tầng giữa các thành phần phụ thuộc: `Frontend (Web/Mobile) ↔ REST API / WebSocket (/realtime) ↔ PostgreSQL (Neon) ↔ MQTT Broker ↔ ESP32/Wokwi`.
3. **System Testing (Functional + Non-Functional):**
   - **Functional:** Phủ đủ cả tầng **API** (Postman `pm.test`) và tầng **Giao diện người dùng / E2E** (CodeceptJS hoặc kịch bản thao tác trình duyệt/app có minh chứng).
   - **Non-Functional (ISO/IEC 9126 & Chương II):** Mỗi đợt kiểm thử hệ thống phải rà soát đủ 6 nhóm:
     - *Performance / Load:* Chịu tải đa người dùng (`5 VUs`, `10 VUs`), đo `Throughput`, `Avg`, `P95`, `Error %`.
     - *Security:* Kiểm tra lỗ hổng Web/API (Input validation, Upload file/Magic bytes, Path traversal, CORS, XSS/SQL Injection, không lộ secret/token).
     - *Usability:* Giao diện nhất quán, thông báo lỗi (`400/404/409/413/503`) rõ ràng, dễ hiểu cho người dùng cuối.
     - *Reliability & Recovery:* Giả lập mất kết nối (MQTT/DB down), theo dõi phục hồi tự động và timeout an toàn.
     - *Configuration / Installation:* Đảm bảo cài đặt và chạy được trên máy của `100%` thành viên.
     - *Documentation Testing:* Đối chiếu tài liệu (`SRS.md`, hướng dẫn) khớp `100%` với code thực tế.
4. **Acceptance Testing (UAT / Alpha):**
   - Cuối mỗi Sprint thực hiện chạy thử luồng hoàn chỉnh theo kịch bản sử dụng thực tế của người dùng cuối trước khi báo cáo giảng viên.

---

## Luật 3 — Rà Soát Tĩnh & Quy Trình FTR 6 Bước *(Chương III.2)*
Mọi tài liệu đặc tả (`SRS`), kế hoạch test, Postman collection và Pull Request code trước khi merge vào nhánh Sprint (`SPx`) phải đi qua rà soát theo chuẩn **Formal Technical Review (FTR)**:
1. **Bước 1 — Vạch kế hoạch & Entry Check:** Người nộp PR tự kiểm trước để không còn lỗi sơ đẳng *(CSV đúng số cột, JSON parse hợp lệ, `tsc`/`lint` pass, không dính file rác `package-lock.json`/ảnh mồ côi)*.
2. **Bước 2 — Khởi đầu:** Mô tả rõ phạm vi file, mục tiêu thay đổi và tài liệu đối chiếu trong PR/báo cáo.
3. **Bước 3 — Chuẩn bị:** Người rà soát (Leader hoặc thành viên review chéo) đối chiếu độc lập dựa trên checklist chuẩn.
4. **Bước 4 — Họp xét duyệt (≤ 2 giờ):** Chỉ ra vấn đề rõ ràng (không tranh luận công kích cá nhân) và chốt 1 trong 3 quyết định: **`Chấp nhận` / `Chấp nhận có điều kiện` / `Từ chối`**.
5. **Bước 5 — Làm lại, chỉnh sửa:** Tác giả trực tiếp sửa toàn bộ lỗi được ghi nhận.
6. **Bước 6 — Theo dõi (Follow-up Sign-off):** Người rà soát kiểm tra lại lần cuối trước khi bấm Merge vào nhánh Sprint.

---

## Luật 4 — Phân Tích Tĩnh Tự Động Bắt Buộc *(Chương III.3)*
Không merge code chỉ dựa vào "chạy thử thấy lên":
1. **Coding Standards & Type Check:** Bắt buộc chạy xanh `npx tsc --noEmit` (Backend) và `npm run lint` (ESLint Web/Mobile) trước khi push.
2. **Static Analysis Tool (`SonarQube / SonarCloud`):** Mọi PR vào nhánh Sprint/Main phải chạy qua GitHub Actions + SonarQube kiểm soát 4 nhóm:
   - *Data Flow Analysis:* Biến khai báo chưa dùng, gán thừa, nguy cơ `null/undefined`.
   - *Control Flow Analysis:* Vòng lặp/đệ quy bất thường, unreachable code, **Cognitive/Cyclomatic Complexity**.
   - *Duplications:* Giữ tỷ lệ lặp code `< 3%` bằng cách tách helper dùng chung.
   - *Security Hotspots & Vulnerabilities:* `100%` Security Hotspots phải được review (*Safe* hoặc *Fixed*), `0` Blocker/Critical Bugs.
3. **Xử lý False Positive:** Nếu cảnh báo tĩnh là *fail-safe* có chủ đích (đặc trưng công cụ phân tích tĩnh ở Chương III.3), phải giải trình rõ lý do thay vì tắt luật bừa bãi.

---

## Luật 5 — Thống Nhất Mẫu Báo Cáo & Minh Chứng Thực Chất
1. **Duy nhất 1 Template cho cả nhóm:** Mọi thành viên điền vào cùng cấu trúc chuẩn (`SPx-report-template.md`), nghiêm cấm tự chế định dạng riêng hoặc bỏ trống kết quả dạng `Pending` không lý do.
2. **Trung thực số liệu (`Zero Fake Pass`):** Mọi kết quả Pass/Fail phải có log chạy thật, ảnh chụp màn hình hoặc hash commit đối chứng; nếu môi trường giả lập (ví dụ broker cục bộ thay broker công khai timeout) phải ghi chú minh bạch.

---

## Luật 6 — Kỷ Luật Scrum & Bảo Chứng Kiến Thức Thành Viên
1. **Daily Stand-up & Cập nhật bảng chung:** Khi xong task nhánh riêng phải cập nhật đồng bộ sang báo cáo task/checklist chung của Sprint.
2. **Weekly Meeting cố định tối Thứ 6:** Bắt buộc `5/5` thành viên tham gia; **mỗi thành viên tự trình bày 5 phút** bug mình đã tìm thấy, đoạn code đã tự fix và giải thích Rule/Testcase bằng lời của mình để chắc chắn `100%` hiểu việc mình làm.

---

## Luật 7 — Quy Tắc Git & An Toàn Dự Án
1. **Phân tách nhánh rõ ràng:** Mỗi tuần giữ đúng tài liệu tuần đó trên nhánh `SPx`; không trộn file rác, không xóa file tuần cũ khi chưa chốt & đẩy nhánh tuần cũ xong.
2. **Bảo mật thông tin:** Tuyệt đối không commit file `.env`, password DB, API secret hoặc Expo token thật lên GitHub.
