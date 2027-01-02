# Weekly Meeting Log - Sprint 3 (Tuần 3)

- **Thời gian họp:** Tối Thứ 6, `2027-01-01`
- **Thành phần tham dự:** 5/5 thành viên (Nguyễn Hoàng Triều - Leader, Nguyễn Trọng Đăng, Nguyễn Quốc Huy, Nguyễn Minh Chung, Nguyễn Lê Gia Bảo)
- **Mục tiêu:** Tổng kết Sprint 3 trước buổi báo cáo Thứ 7 (`2027-01-02`), kiểm tra kết quả **Postman Functional + Performance + Rà soát SRS** của từng cụm và thống nhất kế hoạch Tuần 4.

---

## 1. Kết quả kiểm tra tiến độ từng thành viên

| Thành viên | Task ID | Tình trạng nộp bài | Đánh giá kết quả thực tế |
| :--- | :---: | :---: | :--- |
| **Nguyễn Hoàng Triều** | `SP3-T01` | Đúng hạn (`2026-12-31`) | Đạt `14/14` Functional, Performance `5/10 VUs` (`0%` lỗi), gộp Master `22/22 API`, rà soát NFR + `FR-01` (`SRS v1.1`). |
| **Nguyễn Trọng Đăng** | `SP3-T02` | Đúng hạn (`2026-12-31`) | Đã vá dứt điểm phần thiếu Tuần 2 (`10/10 Pass`, `22/22` assertions), đo xong `5/10 VUs`, rà soát xong `FR-02`. |
| **Nguyễn Quốc Huy** | `SP3-T03` | Nộp sớm (`2026-12-30`) | Đạt `49/49` Functional (`99/99` assertions), chạy `5 VUs` phát hiện bug thứ tự ghi DB ở `zones.ts:169-186` và race condition tạo 40 ảnh mồ côi khi ghi/xóa đồng thời. |
| **Nguyễn Minh Chung** | `SP3-T04` | Đúng hạn (`2026-12-31`) | Vá đủ case thiếu (`06D` `503` MQTT), `14/14 Pass`, đo xong `5/10 VUs`, rà soát chi tiết `FR-04` + `NFR`. |
| **Nguyễn Lê Gia Bảo** | `SP3-T05` | Nộp sớm (`2026-12-30`) | Đạt `Pass` phần Functional & đo `5 VUs` (`2,540` req, `0%` lỗi) kèm ảnh bằng chứng; rà soát `FR-05` chi tiết (`Greenflow` hardcode, ngưỡng mưa `>=40%`, bảng cooldown RAM). *(Còn thiếu file `SP3-T05-report.md` riêng & file collection mới).* |

---

## 2. Hạn chế & Điểm cần rút kinh nghiệm
1. **Chưa kịp triển khai phần SonarQube vào ngày Thứ 6:** Leader đã dựng sẵn cấu hình (`sonar-project.properties`, `.github/workflows/sonarcloud.yml`) và bảng phân công Scrum trên nhánh `feat/SP3-sonarqube-ci`, nhưng chưa công bố chính thức cho cả nhóm trong ngày `2027-01-01`.
2. **Thói quen cập nhật tài liệu chung:** Một số thành viên (`T02`, `T04`) mới cập nhật báo cáo riêng và `srs-review-checklist.md`, chưa đồng bộ trạng thái sang `week3-tasks` và `sprint-report.csv` (Leader đã hỗ trợ chuẩn hóa lại khi merge về `SP3`).
3. **Chưa đồng nhất số mức tải ở 2 cụm (`T03`, `T05` mới đo `5 VUs`):** Nhóm thống nhất ở các vòng kiểm thử sau mọi cụm chạy đủ cả 2 mức `5 VUs` và `10 VUs`.

---

## 3. Hành động tiếp theo (Tuần 4 / Sprint 4)
1. Hợp nhất toàn bộ nhánh `SP3-T01..T05` lên `SP3` và nộp báo cáo tổng kết tại [sprint-report.md](./sprint-report.md).
2. Công bố chính thức kế hoạch **SonarCloud + GitHub Actions Automation** (`SP3-SQ-01` → `SP3-SQ-05` trên `feat/SP3-sonarqube-ci`) làm mục tiêu trọng tâm đầu Tuần 4, kết hợp xử lý bug `zones.ts` và race condition upload ảnh đã phát hiện trong Sprint 3.
