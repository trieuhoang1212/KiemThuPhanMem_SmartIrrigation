# Daily Meeting Log - Sprint 3 (Week 3)

Mỗi thành viên cập nhật ngắn gọn 3 ý hằng ngày:
1. **Hôm qua làm gì?** *(ghi rõ `Task ID`)*
2. **Hôm nay làm gì?** *(ghi rõ `Task ID`)*
3. **Vướng mắc (Blocker)?**

---

## Ngày 2026-12-28 *(Khởi tạo Tuần 3)*
- **Nguyễn Hoàng Triều (Leader - `SP3-T01`):**
  - Hôm qua: Tổng kết Sprint 2 trên nhánh `SP2` (`sprint-report.md`, `weekly-meeting.md`).
  - Hôm nay: Tạo nhánh `SP3`, dựng tài liệu [SRS.md](../../common/SRS.md), phân công Tuần 3 (`SP3-T01` → `SP3-T05`), tạo hướng dẫn Postman Performance & rà soát SRS; bắt đầu làm `SP3-T01`.
  - Vướng mắc: Không.
- **Nguyễn Trọng Đăng (`SP3-T02`):**
  - Hôm qua: Rà soát lại phần `SP2-T02` còn thiếu từ Tuần 2.
  - Hôm nay: Tách branch `feat/SP3-T02-perf-srs-soil-advice`, đối chiếu `SRS FR-02` với `config.ts`, sửa body `soil` tiếng Việt và viết `pm.test` cho 5 API Soil/Rain/Advice.
  - Vướng mắc: Không.
- **Nguyễn Quốc Huy (`SP3-T03`):**
  - Hôm qua: Hoàn tất `SP2-T03` (24/24 Pass).
  - Hôm nay: Tách branch `feat/SP3-T03-perf-srs-zones`, đối chiếu `SRS FR-03` với `zones.ts`/`uploads.ts`, bổ sung case biên nâng cao và chuẩn bị chạy Performance.
  - Vướng mắc: Không.
- **Nguyễn Minh Chung (`SP3-T04`):**
  - Hôm qua: Rà soát các case còn thiếu của `SP2-T04`.
  - Hôm nay: Tách branch `feat/SP3-T04-perf-srs-telemetry-cmd`, đối chiếu `SRS FR-04` với `telemetry.ts`/`commands.ts`, bổ sung case `200`/`202`/lỗi và viết `pm.test`.
  - Vướng mắc: Không.
- **Nguyễn Lê Gia Bảo (`SP3-T05`):**
  - Hôm qua: Đã nộp bù collection `SP2-T05` sau khi nhập viện.
  - Hôm nay: Tách branch `feat/SP3-T05-perf-srs-push`, đối chiếu `SRS FR-05` với `push.ts`/`alerts.ts` và chạy thực tế toàn bộ testcase Push Notifications.
  - Vướng mắc: Không.

---

## Ngày 2026-12-30 *(Nộp sớm `SP3-T03` & `SP3-T05`)*
- **Nguyễn Quốc Huy (`SP3-T03`):**
  - Hôm qua: Tách branch `feat/SP3-T03-perf-srs-zones` từ `SP3` và rà soát đối chiếu `SRS FR-03` với `zones.ts`, `uploads.ts`, `domain.ts`, Web `garden-api.ts` & `image.ts`.
  - Hôm nay: Nâng cấp & chạy Postman Functional đạt **49/49 requests, 99/99 assertions Pass** (`11.4 s`); chạy **Postman Performance** (`5 VUs`, `1 min`, `Fixed`) đạt `413` requests, `6.07 req/s`, Avg `675.56 ms`, P95 `2010.28 ms`, Error `0.00%`; xuất biểu đồ [SP3-T03-perf.png](./evidence/SP3-T03-perf.png), hoàn tất [SP3-T03-report.md](../tasks/SP3-T03-report.md), khôi phục `T001` và dọn sạch 40 file ảnh mồ côi.
  - Vướng mắc: Không.
- **Nguyễn Lê Gia Bảo (`SP3-T05`):**
  - Hôm qua: Rà soát xong mục `FR-05` trong `SRS.md` so với `src/http/routes/push.ts` & `src/alerts.ts`, cập nhật [srs-review-checklist.md](../tasks/srs-review-checklist.md).
  - Hôm nay: Cấu hình kết nối Neon DB (SSL), chạy hoàn tất Postman Performance Test (`5 VUs`, `1 min`, 4 request an toàn `01`, `02A`, `02B`, `03A`) đạt `2,540` requests, `41.73 req/s`, Avg `71.09 ms`, P95 `259.43 ms`, Error `0.00%`; lưu bằng chứng [SP3-T05-perf.png](./evidence/SP3-T05-perf.png).
  - Vướng mắc: Docker Desktop bị treo nên chuyển sang dùng Neon DB cloud (đã xử lý xong); không có blocker.

---

## Ngày 2026-12-31 *(Hoàn tất `SP3-T01`, `SP3-T02`, `SP3-T04`)*
- **Nguyễn Hoàng Triều (Leader - `SP3-T01`):**
  - Hôm qua: Chuẩn hóa collection 14 case Functional, 4 request Performance và gộp Master collection 22 endpoints.
  - Hôm nay: Chạy xong `14/14 Pass` (`TC-SP3-T01-01..14`), đo xong Performance `5 VUs` (`5,325` req, `88.71 req/s`, P95 `95.02 ms`, `0%` lỗi) & `10 VUs` (`7,769` req, `129.31 req/s`, P95 `105.74 ms`, `0%` lỗi), rà soát Kiến trúc/NFR/FR-01 và cập nhật [SRS.md](../../common/SRS.md) lên `v1.1` cùng [SP3-T01-report.md](../tasks/SP3-T01-report.md).
  - Vướng mắc: `test.mosquitto.org:1883` bị `ETIMEDOUT` khi test nên phải chạy kèm MQTT broker cục bộ (`127.0.0.1:18883`) để kiểm 200 OK và cổng đóng (`19999`) để kiểm 503.
- **Nguyễn Minh Chung (`SP3-T04`):**
  - Hôm qua: Hoàn thiện `SP3-T04-telemetry-commands.postman_collection.json` với `pm.test` và case `06D` (`503` MQTT).
  - Hôm nay: Chạy đạt **14/14 case (28/28 kiểm tra Pass)**, đo xong Performance `5 VUs` (`11,457` req, `190.41 req/s`, P95 `3.79 ms`, `0%` lỗi) & `10 VUs` (`14,563` req, `242.05 req/s`, P95 `7.11 ms`, `0%` lỗi), rà soát `FR-04` + `NFR` tại [SP3-T04-report.md](../tasks/SP3-T04-report.md).
  - Vướng mắc: Lần đầu `06D` trả `202`/`404` do URL/kết nối MQTT; đã sửa URL và chạy route thử nghiệm với MQTT mất kết nối (`503` Pass).
- **Nguyễn Trọng Đăng (`SP3-T02`):**
  - Hôm qua: Sửa lại URL, field `applied`, body JSON ngưỡng mưa và bổ sung `pm.test` trong `SP3-T02 - Soil & Advice.postman_collection.json`.
  - Hôm nay: Chạy đạt **10/10 case (22/22 assertions Pass)**, đo Performance `5 VUs` (`931` req, `15.58 req/s`, Error `0.43%`, Failure `0%`) & `10 VUs` (`1,860` req, `30.16 req/s`, Error `0.11%`, Failure `0%`), hoàn tất rà soát `FR-02` tại [SP3-T02-report.md](../tasks/SP3-T02-report.md).
  - Vướng mắc: `04A` (`advice/apply`) có độ trễ cao (`~2.38s`) do ghi DB + publish MQTT nên một vài request chưa kịp trả trước lúc kết thúc 60s.

---

## Ngày 2027-01-01 *(Họp Weekly Meeting tối Thứ 6)*
- **Cả nhóm (5/5 thành viên):**
  - Hôm qua: Cả 5 bạn hoàn tất push branch `SP3-T01` → `SP3-T05` đúng hạn hết `2026-12-31`.
  - Hôm nay: Họp Weekly Meeting tổng kết toàn bộ **Postman Functional + Performance + Rà soát SRS**; xác nhận 5/5 người đều hoàn thành phần Postman.
  - Vướng mắc: Leader chưa công bố task SonarQube cho ngày Thứ 6 nên phần SonarQube chuyển sang đầu Tuần 4.
