# Weekly Meeting - Sprint 2 (Week 2)

- **Thời gian dự kiến:** Tối thứ 6, ngày `2026-12-25`
- **Trạng thái cuộc họp:** **Không tổ chức họp được** *(chưa hẹn được lịch họp nhóm chung cuối thứ 6 giữa 5 thành viên)*
- **Người tổng hợp báo cáo:** Nguyễn Hoàng Triều (Leader — tổng hợp kết quả từ GitHub vào nhánh `SP2` để báo cáo thầy ngày thứ 7 `2026-12-26`)

---

## 1. Nội dung rà soát tổng hợp trên nhánh `SP2`
Toàn bộ 5 nhánh (`feat/SP2-T01` → `feat/SP2-T05`) đã được gộp vào nhánh `SP2`, gom đủ **5 Postman Collection (54 requests phủ 22/22 API Backend)**, **1 Environment** và **3 file ảnh fixture**:

1. **`SP2-T01` (Nguyễn Hoàng Triều — Leader):** Hoàn thành đúng hạn `2026-12-23` (`1b9a1e6`). Đủ 4 endpoints, `8/8` testcase **Pass** ([SP2-T01-testcases.md](../tasks/SP2-T01-testcases.md)).
2. **`SP2-T02` (Nguyễn Trọng Đăng):** Nộp đúng hạn `2026-12-23` (`0f81104`). Đã có 5 requests cho 5 endpoints nhưng **chưa đạt**: ban đầu lưu sai thư mục `Postman/` *(đã chuẩn hóa về `postman/` khi gộp)*, body `"soil": "loamy"` và `"threshold": null` sai validate Backend, chưa tách case thành công/lỗi, chưa có `pm.test` và chưa có log testcase.
3. **`SP2-T03` (Nguyễn Quốc Huy):** Hoàn thành đúng hạn `2026-12-23` (`465f37c`). Đạt đầy đủ nhất: 3 endpoints với **24/24 testcase Pass (49/49 assertions)**, kèm fixtures ảnh và tài liệu đầy đủ ([SP2-T03-testcases.md](../tasks/SP2-T03-testcases.md)).
4. **`SP2-T04` (Nguyễn Minh Chung):** Nộp sớm `2026-12-22` (`9b80fee`). Đã chạy **9/9 testcase Pass** trong bảng ([SP2-T04-testcases.md](../tasks/SP2-T04-testcases.md)), nhưng còn thiếu case thành công `200` (`DELETE .../history`), `202` (`POST .../commands`), case lỗi (`GET .../watering`, `GET .../commands`) và chưa có `pm.test`.
5. **`SP2-T05` (Nguyễn Lê Gia Bảo):** Bị **ốm nhập viện từ `2026-12-23`**, xin gia hạn nộp bù ngày `2026-12-24` (`8866435`, trễ 1 ngày có phép). Đã tạo 8 requests + `pm.test` + [SP2-T05-push-testcases.md](../testcases/SP2-T05-push-testcases.md), nhưng 8 testcase hiện vẫn ở trạng thái **`Pending`** *(chưa chạy thực tế trên Backend)*.

---

## 2. Hạn chế & Điểm cần cải thiện (Retrospective)
1. **Chưa hẹn được buổi họp nhóm chung cuối thứ 6 (`2026-12-25`):** Cả nhóm chưa thống nhất được giờ họp cuối tuần để cùng rà soát trực tiếp trước khi báo cáo vào thứ 7.
2. **Chưa đánh giá được mọi người đã nắm rõ phần việc mình làm hay chưa:** Vì chưa họp rà soát và hỏi đáp trực tiếp được từng thành viên nên Leader chưa chắc chắn các bạn đã hiểu sâu code route/service và mục tiêu kiểm thử khi nhận task hay chưa (thể hiện qua việc một số bài nộp vẫn thiếu `pm.test`, thiếu case lỗi/thành công, dùng sai dữ liệu validate hoặc còn `Pending`).
3. **Trở ngại sức khỏe:** Thành viên Nguyễn Lê Gia Bảo bị ốm nhập viện đúng hạn `2026-12-23` nên phải nộp bù vào `2026-12-24` và chưa kịp chạy thử thực tế với Backend.

---

## 3. Hướng khắc phục cho Tuần 3
- Sắp xếp lại lịch họp cố định đầu tuần để kiểm tra trực tiếp từng thành viên xem đã nắm vững code & yêu cầu của phần việc đã nhận hay chưa.
- Yêu cầu bổ sung hoàn thiện các case & `pm.test` còn thiếu của `SP2-T02`, `SP2-T04` và chạy thực tế `SP2-T05` trước khi chuyển sang kiểm thử luồng chính ở Tuần 3.
