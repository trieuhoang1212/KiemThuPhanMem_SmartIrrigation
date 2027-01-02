# Bảng Tổng Hợp Kiểm Thử Tĩnh SonarQube (`Before vs After` — Sprint 4)

- **Link SonarCloud / SonarQube Server:** *(Leader cập nhật sau khi chạy Baseline Scan)*
- **Link GitHub Actions Workflow:** [sonarcloud.yml](../../../.github/workflows/sonarcloud.yml)

---

## 1. Chỉ số tổng quan toàn Repository (`Before` đầu tuần vs `After` tối Thứ 6 `2027-01-08`)

| Chỉ số SonarQube | Baseline Scan (Before) | Re-scan (After) | Chênh lệch | Mục tiêu Quality Gate |
| :--- | :---: | :---: | :---: | :--- |
| **Quality Gate Status** | `Pending` | `Pending` | — | `Passed` |
| **Bugs (Reliability)** | `Pending` | `Pending` | — | `0 Blocker/Critical` |
| **Vulnerabilities (Security)** | `Pending` | `Pending` | — | `0` |
| **Security Hotspots** | `Pending` | `Pending` | — | `100% Reviewed` |
| **Code Smells (Maintainability)** | `Pending` | `Pending` | — | Giảm tối đa `Major/Critical` |
| **Duplicated Lines (%)** | `Pending` | `Pending` | — | `< 3%` |
| **Coverage (%)** | `Pending` | `Pending` | — | Có đo thử nghiệm từ unit test |

---

## 2. Tổng hợp theo từng thành viên (`SP4-T01` → `SP4-T05`)

| Task ID | Thành viên | Trụ cột phụ trách | Bugs | Security Hotspots | Code Smells | Rule ID tiêu biểu đã sửa / giải trình | Báo cáo chi tiết |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **SP4-T01** | Nguyễn Hoàng Triều | Quality Gate & CI/CD | `Pending` | `Pending` | `Pending` | *(Điền sau khi scan)* | `SP4-T01-report.md` |
| **SP4-T02** | Nguyễn Trọng Đăng | Maintainability / Complexity | `Pending` | `Pending` | `Pending` | *(Điền sau khi scan)* | `SP4-T02-report.md` |
| **SP4-T03** | Nguyễn Quốc Huy | Security Hotspots & Bugs SP3 | `Pending` | `Pending` | `Pending` | *(Điền sau khi scan)* | `SP4-T03-report.md` |
| **SP4-T04** | Nguyễn Minh Chung | Reliability / Async & SQL | `Pending` | `Pending` | `Pending` | *(Điền sau khi scan)* | `SP4-T04-report.md` |
| **SP4-T05** | Nguyễn Lê Gia Bảo | Duplications & Coverage | `Pending` | `Pending` | `Pending` | *(Điền sau khi scan)* | `SP4-T05-report.md` |
