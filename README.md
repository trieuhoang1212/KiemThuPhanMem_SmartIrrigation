# KiemThuPhanMem_SmartIrrigation

Repository môn **Kiểm thử phần mềm** cho hệ thống **Smart Irrigation System IoT** (tưới cây tự động 6 khu vực `T001`–`T006` với ESP32/Wokwi, Mosquitto MQTT, Backend Express/TypeScript, PostgreSQL Neon, Web Next.js và Mobile Expo).

---

## 1. Tài liệu Tổng hợp & Tiêu chuẩn chung trên nhánh `main`
- **Tổng kết toàn bộ Sprint (`SP1` → `SP3`, định hướng `SP4`), đánh giá tiến độ & Bảng chấm điểm:** [SPRINT_SUMMARY_AND_GRADING.md](./docs/SPRINT_SUMMARY_AND_GRADING.md) · [SPRINT_GRADING.csv](./docs/SPRINT_GRADING.csv)
- **Đặc tả yêu cầu phần mềm (`v1.2`):** [SRS.md](./docs/common/SRS.md)
- **Bộ luật chung Kiểm thử (chuẩn Chương II & III):** [TESTING_CHARTER_RULES.md](./docs/common/TESTING_CHARTER_RULES.md)
- **Quy chuẩn Test → Fix → Verify:** [QA_BUG_FIX_RULE.md](./docs/common/QA_BUG_FIX_RULE.md)
- **Khuôn báo cáo cá nhân tuần (xuất `.pdf` & họp Weekly):** [WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md](./docs/common/WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md)
- **Quy trình Scrum:** [SCRUM_WORKFLOW.md](./docs/common/SCRUM_WORKFLOW.md)

---

## 2. Cấu trúc các nhánh Sprint (`SP1` → `SP4`)

| Giai đoạn | Thư mục tóm tắt (`main`) | Nhánh chi tiết | Nội dung trọng tâm |
| :--- | :--- | :--- | :--- |
| **Sprint 1 (Tuần 1)** | [docs/week1/](./docs/week1/sp1-summary.md) | `docs/SP1-T01-scrum-workflow` | Thiết lập repo, quy trình Scrum, `SRS v0.1`, cài đặt & chạy FE/BE trên `5/5` máy. |
| **Sprint 2 (Tuần 2)** | [docs/week2/](./docs/week2/sp2-summary.md) | `SP2` | Bộ Postman bước đầu cho `22/22` REST API (`54` requests), `SRS v0.2`, tổng kết Tuần 2. |
| **Sprint 3 (Tuần 3)** | [docs/week3/](./docs/week3/sp3-summary.md) | `SP3` | Hoàn thiện `pm.test`, chạy **Performance (`5/10 VUs`)**, rà soát toàn bộ **`SRS v1.2`**, gộp Master Collection `22/22` API. |
| **Sprint 4 (Tuần 4 — Kế hoạch)** | [docs/week4/](./docs/week4/sp4-summary.md) | `SP4` | Áp dụng **SonarQube / SonarCloud + GitHub Actions CI/CD**, tự fix toàn bộ bug lộ ra ở Tuần 3 (`After < Before`). |

---

## 3. Thành viên nhóm (5/5)
1. **Nguyễn Hoàng Triều** *(Leader / Scrum Master)* — Cụm Health & Garden Config (`T01`)
2. **Nguyễn Trọng Đăng** — Cụm Soil, Rain & Advice (`T02`)
3. **Nguyễn Quốc Huy** — Cụm Zones, Hồ sơ cây & Upload Ảnh (`T03`)
4. **Nguyễn Minh Chung** — Cụm Telemetry, Watering, Commands & WebSocket (`T04`)
5. **Nguyễn Lê Gia Bảo** — Cụm Alerts & Push Notifications (`T05`)
