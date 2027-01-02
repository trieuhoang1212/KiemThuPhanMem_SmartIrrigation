# Hướng Dẫn Thực Hành SonarQube Cho Cả Nhóm (Tuần 4 — `SP4`)

Tài liệu này giúp **cả 5 thành viên** đều tự chạy được SonarQube, hiểu Dashboard báo gì, tự sửa được code và viết báo cáo chuẩn để trình bày với giảng viên vào Thứ 7 (`2027-01-09`).

---

## 1. Hiểu nhanh 5 khái niệm cốt lõi trên SonarQube

| Chỉ số trên SonarQube | Ý nghĩa dễ hiểu | Thành viên phụ trách thuyết minh |
| :--- | :--- | :--- |
| **Quality Gate** | "Cổng kiểm duyệt" Pass/Fail tự động (ví dụ: không được phát sinh Bug mới, Duplication < 3%, Coverage đạt chuẩn). | **Triều (`SP4-T01`)** |
| **Code Smells (Maintainability)** | Code vẫn chạy nhưng viết rối, hàm quá dài/lồng nhiều `if-else` (**Cognitive Complexity**), biến thừa, khó bảo trì. | **Đăng (`SP4-T02`)** |
| **Vulnerabilities & Security Hotspots** | *Vulnerability:* lỗ hổng bảo mật cần sửa ngay. *Security Hotspot:* đoạn code nhạy cảm (upload file, regex, CORS, SQL) cần người review xem có an toàn không. | **Huy (`SP4-T03`)** |
| **Bugs (Reliability)** | Đoạn code sai logic/kiểu dữ liệu có thể gây crash runtime, rò rỉ tài nguyên hoặc lỗi `async/promise` không bắt lỗi. | **Chung (`SP4-T04`)** |
| **Duplications & Coverage** | *Duplications:* % đoạn code copy-paste lặp lại ở nhiều chỗ. *Coverage:* % dòng code đã được phủ bởi unit test (`lcov.info`). | **Bảo (`SP4-T05`)** |

---

## 2. Hai cách tự chạy & xem kết quả SonarQube cho từng thành viên

### Cách 1 — Dùng GitHub Actions + SonarCloud *(Mỗi khi mở PR vào `SP4`)*
1. Leader thiết lập 1 lần:
   - Đăng nhập https://sonarcloud.io bằng GitHub → Import `trieuhoang1212/KiemThuPhanMem_SmartIrrigation`.
   - Đối chiếu `sonar.organization` và `sonar.projectKey` trong [sonar-project.properties](../../../sonar-project.properties).
   - Lấy token ở **Administration → Analysis Method → With GitHub Actions** và tạo GitHub Secret tên **`SONAR_TOKEN`** (tắt *Automatic Analysis* trên SonarCloud để khỏi đụng độ).
2. Các thành viên thực hành:
   - Tạo nhánh `feat/SP4-T0x-...` từ `SP4`, sửa code xong thì push lên và mở **Pull Request vào `SP4`**.
   - Vào tab **Actions** hoặc khung check dưới Pull Request → bấm vào link **SonarCloud Code Analysis** để xem các issue trong phần **New Code** và toàn dự án.

### Cách 2 — Tự chạy SonarQube Server ngay trên máy cá nhân bằng Docker *(Khuyên dùng cho máy RAM >= 16GB)*
*(Dựa trên repo chính thức `https://github.com/SonarSource/sonarqube`. Lưu ý: Nếu máy yếu RAM hoặc Docker Desktop bị treo, dùng **Cách 1 — GitHub Actions + SonarCloud** để chạy trực tiếp trên cloud miễn phí, không cần bật Docker.)*:
1. Mở Docker Desktop, chạy SonarQube Community:
   ```bash
   docker run -d --name sonarqube-sp4 -p 9000:9000 sonarqube:lts-community
   ```
2. Đợi 1–2 phút rồi mở trình duyệt `http://localhost:9000` (đăng nhập mặc định `admin` / `admin` rồi đổi mật khẩu).
3. Tạo Project Local → tạo Token → chạy `sonar-scanner` ngay tại thư mục gốc `Project`:
   ```bash
   npx @sonar/scan -Dsonar.host.url=http://localhost:9000 -Dsonar.token=<TOKEN_CUA_BAN>
   ```
4. Xem danh sách issue tại mục **Issues** và **Security Hotspots** trên `localhost:9000`, sửa code trong module của mình rồi chạy lại lệnh scan để thấy số issue giảm!

> **Mẹo cho `SP4-T05` (Unit Test & Coverage không cần cài Jest):** Backend đang dùng Node.js 22 nên có thể chạy unit test tích hợp sẵn bằng lệnh:
> `node --experimental-strip-types --test --experimental-test-coverage --test-reporter=lcov --test-reporter-destination=lcov.info <file.test.ts>`

---

## 3. Quy trình 5 bước hoàn thành task `SP4-T0x` cho mỗi thành viên
1. **Tách nhánh từ `SP4`:** `git checkout SP4 && git pull && git checkout -b feat/SP4-T0x-...`
2. **Chụp Before:** Lọc đúng thư mục module của mình trên SonarCloud/SonarQube local, ghi lại tổng số `Bugs / Vulnerabilities / Security Hotspots / Code Smells` ban đầu.
3. **Phân tích & Sửa thật (hoặc Review Hotspot):**
   - Chọn tối thiểu `2–3` cảnh báo thật (hoặc bug Sprint 3 được giao trong task), sửa code gọn sạch.
   - Với Security Hotspot hoặc cảnh báo không thể sửa do đặc thù IoT/ESP32, bấm **Mark as Safe / Won't Fix** kèm lý do kỹ thuật rõ ràng.
4. **Kiểm tra không vỡ hệ thống (Regression Check):**
   - Backend: `cd Smart-Irrigation-System-IoT/Code/Backend && npx tsc --noEmit`
   - Web/Mobile *(nếu có sửa UI)*: `npm run lint`
   - Chạy lại bộ **Postman (`SP3`)** của cụm mình và chụp kết quả Pass.
5. **Điền vào file báo cáo đã tạo sẵn `docs/week4/tasks/SP4-T0x-report.md` & mở PR vào `SP4`.**

---

## 4. Template thống nhất cho báo cáo từng thành viên (`SP4-report-template.md`)
Leader đã tạo sẵn [SP4-report-template.md](../tasks/SP4-report-template.md) và 5 file `SP4-T01-report.md` → `SP4-T05-report.md` theo đúng 1 mẫu chung gồm 6 mục (tiến độ B1–B5, bảng Before vs After, Rule ID + tự giải thích, sửa lỗi SP3, Regression Test và 3 ý thuyết minh T6). **Mỗi thành viên chỉ cần điền trực tiếp vào file được cấp sẵn, không tự tạo format riêng.**
