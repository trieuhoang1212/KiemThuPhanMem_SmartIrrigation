# Tổng Hợp Tiến Độ Các Sprint (`SP1` → `SP4`), Bài Học Rút Ra & Bảng Chấm Điểm Thành Viên

- **Dự án:** Smart Irrigation System IoT (`KiemThuPhanMem_SmartIrrigation`)
- **Nhánh tổng hợp:** `main` *(chi tiết artifact từng tuần lưu tại các nhánh riêng: `docs/SP1-T01-scrum-workflow`, `SP2`, `SP3`, `SP4`)*
- **Ngày tổng kết:** `2027-01-02`
- **Tài liệu tiêu chuẩn chung đi kèm:** [SRS.md (`v1.2`)](./common/SRS.md) · [TESTING_CHARTER_RULES.md](./common/TESTING_CHARTER_RULES.md) · [QA_BUG_FIX_RULE.md](./common/QA_BUG_FIX_RULE.md) · [WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md](./common/WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md)

---

## 1. Đã làm được gì qua từng Sprint?

| Sprint | Thời gian | Folder tóm tắt trên `main` | Nhánh chi tiết | Kết quả chính đã hoàn thành |
| :--- | :---: | :--- | :--- | :--- |
| **Sprint 1 (`SP1`)** | `2026-12-14` → `2026-12-19` | [week1/](./week1/sp1-summary.md) · [CSV](./week1/sp1-grading.csv) | `docs/SP1-T01-scrum-workflow` | - Dựng repo GitHub, phân quyền đủ 5 thành viên.<br>- Cài đặt & chạy thành công Backend/Frontend trên **`5/5` máy cá nhân**.<br>- Chuẩn hóa quy trình Scrum (`SCRUM_WORKFLOW.md`) và `SRS v0.1`. |
| **Sprint 2 (`SP2`)** | `2026-12-21` → `2026-12-26` | [week2/](./week2/sp2-summary.md) · [CSV](./week2/sp2-grading.csv) | `SP2` | - Bao phủ đủ **`22/22` REST API** trên Postman (`54` requests; `41/54` chạy Pass, `40` requests có `pm.test`).<br>- Lập `SRS v0.2` đặc tả 22 endpoints.<br>- Hợp nhất `5/5` nhánh thành viên vào `SP2`. |
| **Sprint 3 (`SP3`)** | `2026-12-28` → `2027-01-02` | [week3/](./week3/sp3-summary.md) · [CSV](./week3/sp3-grading.csv) | `SP3` | - Vá dứt điểm phần thiếu Tuần 2 (`T02`, `T04`, `T05`); **`5/5` cụm đều có kết quả Functional Pass** & **Performance (`5/10 VUs`)**.<br>- Gộp **Master Collection `22/22` API** (`Smart-Irrigation-All-22-Endpoints`).<br>- Rà soát đối chiếu toàn bộ Code ↔ `SRS.md` (`v1.2`), phát hiện **4 nhóm bug/điểm nghẽn thực tế** trong Backend. |
| **Sprint 4 (`SP4` — Kế hoạch)** | `2027-01-04` → `2027-01-09` | [week4/](./week4/sp4-summary.md) · [CSV](./week4/sp4-tasks.csv) | `SP4` | - Tích hợp **SonarQube / SonarCloud + GitHub Actions CI/CD** (`sonar-project.properties`, `sonarcloud.yml`).<br>- Chuyển sang chu trình **`Test → Fix Bug → Re-test (After < Before)`**, giao trực tiếp các bug lộ ra từ Tuần 3 cho từng thành viên sửa và đo Unit Test Coverage (`node --test`). |

---

## 2. Đánh giá mức độ hoàn thành & Tiến độ chung
- **Đánh giá tiến độ đến `2027-01-02`:** **ĐẠT & ĐÚNG HẠN (`OK`)** đối với mục tiêu trọng tâm của Tuần 1–3 (`5/5` thành viên đều hoàn tất phần **Postman Functional + Performance + Rà soát SRS** và đã hợp nhất lên `SP3`).
- **Các điểm còn thiếu / chưa hoàn hảo đang chuyển sang `SP4` xử lý:**
  1. Phần **SonarQube** dự kiến cho Thứ 6 (`2027-01-01`) chưa kịp công bố cho nhóm → chuyển làm trọng tâm Tuần 4 (`SP4`).
  2. Theo giáo trình **Chương II & III**, nhóm chưa có **Unit Test Coverage**, chưa có **E2E UI Testing** (Web/Mobile), và mới dừng ở *tìm ra bug* ở Tuần 3 chứ chưa *tự fix bug & chạy lại Regression* (đã khóa thành luật bắt buộc trong [TESTING_CHARTER_RULES.md](./common/TESTING_CHARTER_RULES.md)).
  3. Một số lỗi tồn đọng cá nhân ở Tuần 3: `T03` & `T05` mới chạy mốc `5 VUs` (chưa chạy `10 VUs`); `T05` thiếu file report riêng & lỗi cột CSV; `T01` phải chạy qua local MQTT broker do `test.mosquitto.org` timeout.

---

## 3. Bài học rút ra trên nhánh chính (Retrospective 3 Tuần)
1. **Không có `pm.test` & dữ liệu thực tế thì test không có giá trị hồi quy:** Tuần 2 có bài chỉ tạo request rỗng hoặc sai kiểu (`soil: "loamy"`), sang Tuần 3 bắt buộc có `pm.test(...)` và đối chiếu code mới lộ ra bug thật.
2. **Kiểm thử tải (`Performance`) giúp bắt lỗi ẩn mà test đơn lẻ không thấy:** Chạy `5 VUs` ở `SP3-T03` mới phát hiện **Race Condition** sót 40 ảnh mồ côi trong `data/uploads/`, và `5/10 VUs` ở `SP3-T02` mới thấy điểm nghẽn `Avg ~2.38s` khi gọi MQTT tuần tự.
3. **Kiểm thử phải đi đôi với tự Fix Bug (`Test → Fix → Verify`):** Tìm ra bug (`zones.ts:169-186`, HTTP `413` `"Internal server error"`) mà không sửa ngay thì chất lượng sản phẩm không tăng. Từ Tuần 4, người test ra bug trên cụm mình sẽ trực tiếp sửa code và chứng minh số lỗi giảm (`After < Before`).
4. **Cần 1 khuôn mẫu báo cáo & kỷ luật FTR ngay từ đầu:** Ở Tuần 3 mỗi bạn trình bày một kiểu và vài người quên cập nhật file tổng hợp chung; từ giờ toàn nhóm dùng 1 mẫu duy nhất ([WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md](./common/WEEKLY_MEMBER_SRS_REPORT_TEMPLATE.md)) và họp Weekly tối Thứ 6 để kiểm tra chéo kiến thức.

---

## 4. Bảng Chấm Điểm & Trừ Điểm Hợp Lý Theo Từng Tuần (Thang `10.0`)

**Tiêu chí chấm mỗi tuần (tổng `10.0` điểm):**
- **Đúng hạn (`2.0`đ):** Nộp branch/PR đúng deadline *(trễ có phép `-0.5`đ, không phép `-1.0`đ+)*.
- **Đầy đủ kỹ thuật & chạy thực tế (`5.0`đ):** Đủ testcase/assertions, có kết quả chạy thật, hoàn thành đối chiếu code/SRS.
- **Quy trình Scrum, Git & Tài liệu (`3.0`đ):** Đúng thư mục/branch/format CSV/MD, không rác, cập nhật báo cáo chung & họp nhóm.

### 4.1. Bảng điểm tổng hợp qua 3 tuần (`SP1` – `SP3`)

| Thành viên | Vai trò / Cụm | Điểm `SP1` | Điểm `SP2` | Điểm `SP3` | **TB 3 Tuần** | Xếp loại |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Nguyễn Hoàng Triều** | Leader (`T01` — Health & Config) | `10.0` | `9.5` | `9.0` | **`9.50`** | Xuất sắc |
| **Nguyễn Quốc Huy** | Thành viên (`T03` — Zones & Photo) | `9.0` | `10.0` | `9.5` | **`9.50`** | Xuất sắc |
| **Nguyễn Minh Chung** | Thành viên (`T04` — Telemetry & Cmd) | `9.0` | `8.0` | `9.0` | **`8.67`** | Giỏi |
| **Nguyễn Lê Gia Bảo** | Thành viên (`T05` — Push & Alerts) | `9.0` | `6.5` | `7.5` | **`7.67`** | Khá |
| **Nguyễn Trọng Đăng** | Thành viên (`T02` — Soil & Advice) | `9.0` | `5.0` | `8.5` | **`7.50`** | Khá |

### 4.2. Chi tiết lý do chấm & trừ điểm từng tuần

#### Tuần 1 (`SP1`: `2026-12-14` → `2026-12-19`)
- **Nguyễn Hoàng Triều (`10.0/10`):** Setup repo, dựng khung Scrum, `SRS v0.1`, hướng dẫn `5/5` máy chạy thành công (`0` trừ điểm).
- **Đăng, Huy, Chung, Bảo (`9.0/10`):** Hoàn thành cài đặt & chạy FE/BE trên máy cá nhân đúng hạn; **`-1.0`đ chung** vì mới dừng ở mức chạy lên, chưa nắm sâu luồng code bên trong (đã ghi nhận tại Weekly Meeting `2026-12-18`).

#### Tuần 2 (`SP2`: `2026-12-21` → `2026-12-26`)
- **Nguyễn Quốc Huy (`10.0/10`):** Nộp đúng hạn `2026-12-23`, đạt `24/24 Pass` (`49/49` assertions), đủ fixtures ảnh & bảng testcase chuẩn (`0` trừ điểm).
- **Nguyễn Hoàng Triều (`9.5/10`):** Đạt `8/8 Pass` đúng hạn, dựng `SRS v0.2` và merge gộp `SP2`; **`-0.5`đ** vì chưa hẹn được buổi họp nhóm chung tối Thứ 6 (`2026-12-25`).
- **Nguyễn Minh Chung (`8.0/10`):** Nộp sớm 1 ngày (`2026-12-22`), chạy `9/9 Pass`; **`-1.0`đ** vì chưa viết `pm.test` và **`-1.0`đ** vì thiếu case `200` (`DELETE history`), `202` (`POST commands`) & case lỗi `watering`/`commands`.
- **Nguyễn Lê Gia Bảo (`6.5/10`):** Bị ốm nhập viện từ `2026-12-23`, xin gia hạn nộp bù `2026-12-24` đã có viết collection + `pm.test`; **`-0.5`đ** trễ 1 ngày có phép và **`-3.0`đ** vì `8/8` testcase còn `Pending` chưa chạy thực tế trên Backend.
- **Nguyễn Trọng Đăng (`5.0/10`):** Nộp đúng hạn nhưng chưa đạt yêu cầu: **`-2.0`đ** vì lưu sai thư mục `Postman/` & sai body validate (`"soil": "loamy"`, `"threshold": null`), **`-2.0`đ** vì 0 `pm.test` & chưa chạy log kết quả, **`-1.0`đ** vì thiếu file bảng testcase.

#### Tuần 3 (`SP3`: `2026-12-28` → `2027-01-02`)
- **Nguyễn Quốc Huy (`9.5/10`):** Nộp sớm `2026-12-30`, `49/49 Pass` (`99/99` assertions), phát hiện được **bug thứ tự `zones.ts:169-186`** + **race condition 40 ảnh mồ côi** & dọn sạch, cập nhật đủ báo cáo chung; **`-0.5`đ** vì mới chạy tải `5 VUs`, chưa đo thêm mốc `10 VUs`.
- **Nguyễn Hoàng Triều (`9.0/10`):** `14/14 Pass` (`28/28` assertions), chạy đủ `5/10 VUs`, gộp Master `22/22` API, rà soát NFR + FR-01 (`SRS v1.1`→`v1.2`), hợp nhất sạch 5 nhánh; **`-0.5`đ** vì chạy qua local MQTT broker + Node runner thay cho Postman CLI do `test.mosquitto.org` timeout, **`-0.5`đ** vì chưa kịp công bố phần SonarQube dự kiến cho Thứ 6 (`2027-01-01`).
- **Nguyễn Minh Chung (`9.0/10`):** Vá triệt để phần thiếu Tuần 2 (`14/14 Pass`, có `503` MQTT), đo đủ `5/10 VUs`, rà soát sâu `FR-04` + NFR; **`-1.0`đ** vì chưa tự cập nhật trạng thái vào `week3-tasks`, `daily-meeting` và `sprint-report.csv`.
- **Nguyễn Trọng Đăng (`8.5/10`):** Tiến bộ rõ rệt, sửa toàn bộ lỗi Tuần 2 (`10/10 Pass`, `22/22` assertions), đo đủ `5/10 VUs`, rà soát `FR-02`; **`-0.5`đ** vì dính file rác `Code/Frontend/package-lock.json`, **`-1.0`đ** vì chưa cập nhật `week3-tasks`, `daily-meeting` và `sprint-report.csv`.
- **Nguyễn Lê Gia Bảo (`7.5/10`):** Nộp sớm `2026-12-30`, rà soát `FR-05` chi tiết (phát hiện hardcode `Greenflow`, ngưỡng mưa `>= 40%`, bảng cooldown RAM) & có ảnh đo `5 VUs` (`0%` err); **`-0.5`đ** vì mới chạy `5 VUs` (chưa có `10 VUs`), **`-1.0`đ** vì chưa tách file `SP3-T05-report.md` & collection cập nhật riêng, **`-1.0`đ** vì lỗi format thiếu 2 cột ở `sprint-report.csv`, dư dấu `-` ở `daily-meeting.md` & chưa cập nhật `week3-tasks`.
