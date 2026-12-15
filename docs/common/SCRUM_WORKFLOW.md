# Quy Chuẩn Làm Việc Nhóm (Scrum & Kiểm Thử Phần Mềm)

Tài liệu này là khuôn mẫu chung cho cả nhóm trong suốt **8 Sprint** của môn Kiểm thử phần mềm, bám sát toàn bộ yêu cầu của giảng viên.

---

## 1. Thông tin dự án & Thành viên
- **Repository:** https://github.com/trieuhoang1212/KiemThuPhanMem_SmartIrrigation
- **Sản phẩm:** Smart Irrigation System IoT (gồm Frontend, Backend, và 4–5 luồng nghiệp vụ chính / mainflow).
- **Danh sách thành viên (Collaborators trên GitHub):**
  1. **Nguyễn Hoàng Triều** — Leader
  2. **Nguyễn Trọng Đăng** — Thành viên
  3. **Nguyễn Quốc Huy** — Thành viên
  4. **Nguyễn Minh Chung** — Thành viên
  5. **Nguyễn Lê Gia Bảo** — Thành viên

---

## 2. Quy chuẩn đặt `Task ID` (`id tasks`)
Mọi công việc đều phải có mã định danh duy nhất để liên kết giữa **Bảng Task ↔ GitHub Commit ↔ Testcase ↔ Report**.

- **Định dạng chuẩn:** `SP<số-sprint>-T<số-thứ-tự>` (2 chữ số cho số thứ tự)
  - Ví dụ Sprint 1: `SP1-T01`, `SP1-T02`, `SP1-T03`, ...
  - Ví dụ Sprint 2: `SP2-T01`, `SP2-T02`, ...
- **Định dạng Testcase Key gắn theo Task:** `TC-<Task-ID>-<số-thứ-tự>`
  - Ví dụ: `TC-SP1-T01-01`, `TC-SP1-T01-02`

---

## 3. Quy chuẩn GitHub (Branch & Commit)
Thầy sẽ kiểm tra trực tiếp lịch sử commit của từng thành viên trên GitHub.

### 3.1. Quản lý Branch
- **`main`**: Nhánh chính ổn định, không code trực tiếp lên `main`.
- **Nhánh làm việc mới (theo Sprint / Task):**
  - Nhánh tính năng / task: `feat/<Task-ID>-<mo-ta-ngan>` (ví dụ: `feat/SP1-T02-postman-backend`)
  - Nhánh sửa lỗi: `fix/<Task-ID>-<mo-ta-ngan>` (ví dụ: `fix/SP1-T04-auth-token`)
  - Nhánh tài liệu / báo cáo: `docs/<Task-ID>-<mo-ta-ngan>` (ví dụ: `docs/SP1-T01-scrum-template`)
- **Lưu ý Postman:** Khi đưa Backend và các Endpoint vào Postman, tạo **branch mới** riêng để làm và push đầy đủ.

### 3.2. Quy chuẩn Commit Message
Luôn gắn `Task ID` ở đầu commit message:
```text
[<Task-ID>] <type>: <mô tả ngắn gọn nội dung đã làm>
```
**Các `<type>` thường dùng:**
- `feat`: thêm chức năng / endpoint / màn hình mới
- `fix`: sửa lỗi
- `test`: thêm testcase, script test, collection Postman
- `docs`: cập nhật SRS, plan, task, meeting log, report
- `chore`: cấu hình môi trường, cài đặt package

**Ví dụ:**
- `[SP1-T01] docs: add scrum guidelines and week1 task list`
- `[SP1-T02] test: add backend auth endpoints to postman`

---

## 4. Chi tiết bắt buộc của một Task (Work-flow)
Mỗi task trong `docs/week<n>/tasks/` (hoặc Jira/Sheet) phải thể hiện đầy đủ các thông tin sau:

| Trường thông tin | Mô tả yêu cầu |
| :--- | :--- |
| **Task ID** | Mã task chuẩn (`SP1-T01`, ...) |
| **Reporter** | Người tạo / giao task (thường là Leader hoặc QA) |
| **Assignee** | Người trực tiếp thực hiện task |
| **Nội dung chi tiết** | Mô tả rõ công việc cần làm, phạm vi FE/BE/QA |
| **Status** | `To Do` / `In Progress` / `Testing` / `Done` |
| **Start date** | Ngày bắt đầu (`YYYY-MM-DD`) |
| **Due date** | Hạn chót hoàn thành (`YYYY-MM-DD`) |
| **Comment** | Ghi chú trao đổi, vướng mắc, kết quả review |
| **GitHub Commit** | Đã push lên GitHub chưa? Ghi tên branch hoặc mã commit hash |
| **Testcase Key & Thực thi** | Key testcase (`TC-SP1-T01-01`), đầu ra thiết kế mong đợi và kết quả thực thi (`Pass`/`Fail`, người test) |

---

## 5. Cấu trúc thư mục mỗi Sprint (8 Sprint = 8 Tuần)
Mỗi tuần tạo/cập nhật đúng 3 thư mục con trong `docs/week<n>/`:

```text
docs/
├── common/
│   └── SCRUM_WORKFLOW.md      # File khuôn mẫu & luật lệ chung (file này)
└── week1/                     # Tương tự cho week2 .. week8
    ├── plans/                 # Kế hoạch Sprint (mục tiêu, phân công đầu tuần)
    ├── tasks/                 # Danh sách Task (.md / .csv) & Testcase chi tiết
    └── reports/               # Biên bản họp & Báo cáo cuối tuần
        ├── daily-meeting.md   # Họp nhanh hằng ngày
        ├── weekly-meeting.md  # Họp tổng kết tuần
        └── sprint-report.md   # Báo cáo nộp tối thứ 6 (để báo cáo ngày thứ 7)
```

---

## 6. Lịch họp & Deadline báo cáo
1. **Daily Meeting (hằng ngày, 10–15 phút):**
   Mỗi thành viên cập nhật ngắn gọn 3 ý vào `daily-meeting.md`:
   - Hôm qua đã làm gì? *(kèm `Task ID`)*
   - Hôm nay sẽ làm gì? *(kèm `Task ID`)*
   - Có vướng mắc (blocker) gì không?
2. **Weekly Meeting:** Họp rà soát tiến độ cả tuần, kiểm tra commit, testcase và chuẩn bị demo/báo cáo.
3. **Báo cáo cuối tuần:** **Sau tối thứ 6 bắt buộc phải có `sprint-report.md`** hoàn chỉnh để phục vụ buổi báo cáo vào **ngày thứ 7**.
