# Báo Cáo Thực Thi `SP4-T04` — SonarQube & Quality Gate

- **Task ID:** `SP4-T04`
- **Thành viên:** Nguyễn Minh Chung
- **Nhánh Git:** `feat/SP4-T04-sonar-reliability-realtime`
- **Trụ cột SonarQube phụ trách:** **Reliability (`Bugs`, `Async/Promise` & Error Handling)**
- **Phạm vi file phụ trách:** `http/routes/telemetry.ts`, `http/routes/commands.ts`, `telemetry-repository.ts`, `command-log-repository.ts`, `watering-repository.ts`, `realtime/*`, `mqtt-gateway.ts`, `db.ts`
- **Trạng thái hiện tại:** `To Do`

---

## 1. Tiến độ thực hiện theo bước *(Leader theo dõi làm tới đâu)*

| Bước | Nội dung công việc | Trạng thái (`Pending`/`In Progress`/`Done`) | Ngày hoàn thành | Ghi chú / Link bằng chứng |
| :---: | :--- | :---: | :---: | :--- |
| **B1** | Tách nhánh `feat/SP4-T04-sonar-reliability-realtime` từ `SP4` & chạy được Backend + xem SonarQube | `Pending` | — | — |
| **B2** | Ghi nhận đủ số liệu **Before** (Bugs, Async/Promise issues, Major Smells) của cụm Telemetry/Realtime | `Pending` | — | — |
| **B3** | Tự tay sửa các cảnh báo Reliability (`async/await`, unhandled promise, null-check, SQL) | `Pending` | — | — |
| **B4** | Chạy lại `npx tsc --noEmit` + **14/14 Postman `SP3-T04`** & ghi số liệu **After** | `Pending` | — | — |
| **B5** | Điền đủ Mục 2–6 báo cáo này & mở Pull Request vào `SP4` | `Pending` | — | — |

---

## 2. Số liệu SonarQube của module (`Before` vs `After`)

- **Ảnh chụp Dashboard / PR Check:** *(lưu ảnh vào `docs/week4/reports/evidence/SP4-T04-before.png` & `SP4-T04-after.png`)*

| Chỉ số | Before (Baseline) | After (Sau khi sửa) | Chênh lệch | Ghi chú |
| :--- | :---: | :---: | :---: | :--- |
| **Bugs (Reliability)** | `Pending` | `Pending` | — | — |
| **Vulnerabilities (Security)** | `Pending` | `Pending` | — | — |
| **Security Hotspots** | `Pending` | `Pending` | — | — |
| **Code Smells (Maintainability)** | `Pending` | `Pending` | — | — |
| **Duplicated Lines (%)** | `Pending` | `Pending` | — | — |
| **Coverage (%)** | `Pending` | `Pending` | — | — |

---

## 3. Chi tiết các Rule ID đã phân tích & sửa / giải trình

| STT | Rule ID & Tên rule | File : Dòng | Mức độ | Giải thích bằng lời mình | Cách đã sửa / Giải trình & Commit |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `Pending` | — | — | *(điền sau khi quét)* | — |
| 2 | `Pending` | — | — | *(điền sau khi quét)* | — |

---

## 4. Xử lý lỗi tồn đọng từ Sprint 3

| Hạng mục tồn đọng | Tình trạng (`Fixed` / `N/A`) | Mô tả cách sửa & Commit |
| :--- | :---: | :--- |
| Kiểm tra & xử lý cảnh báo async/error trong luồng MQTT & WebSocket `/realtime` | `Pending` | *(điền sau khi fix)* |

---

## 5. Kết quả Regression Test

| Hạng mục kiểm tra | Lệnh / Bộ test sử dụng | Kết quả | Ghi chú số liệu |
| :--- | :--- | :---: | :--- |
| **Backend TypeScript Check** | `npx tsc --noEmit` | `Pending` | — |
| **Frontend Lint** | `N/A` | `N/A` | — |
| **Postman Functional (`SP3-T04`)** | `SP3-T04-telemetry-commands.postman_collection.json` | `Pending` | Mục tiêu `14/14 Pass` |
| **Unit Test / Coverage** | `N/A` | `N/A` | — |

---

## 6. Tóm tắt 3 ý trình bày 5 phút tại Weekly Meeting (`2027-01-08`)
1. **Nhóm Bugs (Reliability) trên SonarQube cảnh báo những lỗi nguy hiểm nào trong TypeScript/Node:** *(điền)*
2. **Ví dụ 1 cảnh báo `async/await` hoặc kiểm tra lỗi thực tế ở Telemetry/Realtime đã sửa:** *(điền)*
3. **Kết quả Before/After & re-test `SP3-T04`:** *(điền)*
