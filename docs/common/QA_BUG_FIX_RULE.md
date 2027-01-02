# Quy Chuẩn Kiểm Thử & Sửa Lỗi Chung Của Nhóm (`Test → Fix → Verify`)

- **Phạm vi áp dụng:** Bắt buộc từ **Sprint 4 (`SP4`)** trở đi cho toàn bộ 5 thành viên trong nhóm.
- **Bộ luật đầy đủ (chuẩn Chương II & III):** Xem chi tiết 7 điều luật tại [TESTING_CHARTER_RULES.md](./TESTING_CHARTER_RULES.md).
- **Mục tiêu cốt lõi:** Kiểm thử không chỉ dừng ở việc *tìm ra lỗi và ghi báo cáo*, mà nhằm **làm giảm thực chất số lượng Bug, lỗ hổng và lỗi nghiệp vụ trong mã nguồn sản phẩm**.

---

## 1. Nguyên tắc bắt buộc đối với mỗi thành viên
1. **Phát hiện ở đâu — Sửa ngay ở đó:** Khi thành viên chạy kiểm thử (Postman Functional, Performance, rà soát SRS, SonarQube, CodeceptJS...) và phát hiện bug/lỗi/cảnh báo trong phạm vi module mình phụ trách, **chính thành viên đó có trách nhiệm sửa lỗi trực tiếp trên code** *(trừ trường hợp False Positive hoặc cần đổi kiến trúc chung phải báo Leader)*.
2. **Bắt buộc chứng minh giảm lỗi (`Before > After`):** Trong mỗi báo cáo `SPx-T0y-report.md`, thành viên phải ghi nhận rõ:
   - Số lượng lỗi/bug/cảnh báo **trước khi sửa (`Before`)**.
   - Commit sửa code cụ thể.
   - Số lượng lỗi/bug/cảnh báo **sau khi sửa (`After`)** phải **giảm xuống** (mục tiêu `0 Blocker/Critical/Major`).
3. **Không gây lỗi dây chuyền (Zero Regression):** Sau khi sửa bug, bắt buộc chạy kiểm tra biên dịch/lint (`npx tsc --noEmit`, `npm run lint`) và **chạy lại toàn bộ bộ test Postman/E2E** liên quan trước khi mở Pull Request.

---

## 2. Quy trình 4 bước khép kín (`Test → Fix → Verify → Merge`)
1. **Test & Detect:** Chạy quét tĩnh (SonarQube) / test động (Postman, Performance, E2E) → ghi nhận danh sách bug kèm vị trí file/dòng.
2. **Fix Bug Directly:** Tự tách nhánh `feat/SPx-T0y-...`, sửa bug trực tiếp trong `Smart-Irrigation-System-IoT/Code/*`.
3. **Re-test & Compare:** Chạy lại chính bộ công cụ đã phát hiện lỗi để xác nhận bug đã hết và các case cũ vẫn **Pass 100%**.
4. **Report & Cross-check:** Cập nhật kết quả `Before → After` vào báo cáo chuẩn và trình bày lại cách sửa trong buổi Weekly Meeting tối Thứ 6.
