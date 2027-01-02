# Daily Meeting Log - Sprint 4 (Week 4)

Mỗi thành viên cập nhật ngắn gọn 3 ý hằng ngày:
1. **Hôm qua làm gì?** *(ghi rõ `Task ID`)*
2. **Hôm nay làm gì?** *(ghi rõ `Task ID`)*
3. **Vướng mắc (Blocker)?**

---

## Ngày 2027-01-04 *(Khởi tạo Tuần 4 — Sprint Planning SonarQube)*
- **Nguyễn Hoàng Triều (Leader - `SP4-T01`):**
  - Hôm qua: Tổng kết & push xong Sprint 3 lên nhánh `SP3` (`9a78547`).
  - Hôm nay: Tạo nhánh `SP4`, cấu hình `sonar-project.properties` & `.github/workflows/sonarcloud.yml`, viết [huong-dan-sonarqube-tuan4.md](../plans/huong-dan-sonarqube-tuan4.md), phân công `SP4-T01` → `SP4-T05` để cả 5 bạn cùng thực hành SonarQube.
  - Vướng mắc: Không.
- **Nguyễn Trọng Đăng (`SP4-T02`):**
  - Hôm qua: Hoàn tất `SP3-T02` (`10/10 Pass`).
  - Hôm nay: Đọc hướng dẫn SonarQube, tách branch `feat/SP4-T02-sonar-maintainability-advice`, chạy thử scan hoặc xem Code Smells / Cognitive Complexity ở `zone-advice.ts`.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Quốc Huy (`SP4-T03`):**
  - Hôm qua: Hoàn tất `SP3-T03` (`49/49 Pass`) và phát hiện bug `zones.ts` + ảnh mồ côi.
  - Hôm nay: Tách branch `feat/SP4-T03-sonar-security-zones-web`, rà soát Security Hotspots ở `uploads.ts` & Web Next.js, lên phương án sửa 2 bug Sprint 3.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Minh Chung (`SP4-T04`):**
  - Hôm qua: Hoàn tất `SP3-T04` (`14/14 Pass`).
  - Hôm nay: Tách branch `feat/SP4-T04-sonar-reliability-realtime`, kiểm tra Reliability/Bugs trên `telemetry`, `commands`, `realtime/*`, `mqtt-gateway.ts`.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Lê Gia Bảo (`SP4-T05`):**
  - Hôm qua: Hoàn tất `SP3-T05` (`5 VUs`, `FR-05`).
  - Hôm nay: Tách branch `feat/SP4-T05-sonar-duplication-coverage-push`, kiểm tra Secrets/Duplications ở `alerts.ts`, `push.ts`, Mobile Expo và tìm hiểu cách đo Coverage (`lcov`).
  - Vướng mắc: *(cập nhật nếu có)*
