# Báo Cáo Kiểm Thử `SP3-T03` — Quản lý Zone, Hồ sơ & Ảnh (`FR-03`)

- **Task ID:** `SP3-T03`
- **Assignee:** Nguyễn Quốc Huy
- **Branch:** `feat/SP3-T03-perf-srs-zones` *(tách từ `SP3`)*
- **Ngày thực thi:** `2026-12-30`
- **Postman Functional Collection:** [SP2-T03-zones.postman_collection.json](../../../postman/collections/SP2-T03-zones.postman_collection.json)
- **Postman Performance Collection:** [SP3-T03-zones-performance.postman_collection.json](../../../postman/collections/SP3-T03-zones-performance.postman_collection.json)
- **Environment:** [Smart Irrigation - Local.postman_environment.json](../../../postman/environments/Smart%20Irrigation%20-%20Local.postman_environment.json)
- **Fixtures:** `sample-zone.png` (`136 B`), `sample-zone.jpg` (`632 B`), `sample-zone.webp` (`38 B`), `sample-zone-near-4mb.jpg` (`4,100,000 B`), `sample-zone-over-4mb.jpg` (`4,250,000 B`)
- **Môi trường test:** Backend local `http://localhost:3001` (`database.ok: true` Neon PostgreSQL Singapore, `mqtt: true` HiveMQ broker), chạy bằng Postman CLI `v1.104.0`.

---

## 1. Kiểm thử Chức năng (Functional Testing — `pm.test`)

**Tổng kết:** **49/49 requests, 49/49 test scripts, 99/99 assertions — 100% PASS (0 Failed)**
- **Total run duration:** `11.4 s`
- **Average response time:** `147 ms` *(min: `1 ms`, max: `1273 ms`, s.d.: `305 ms`)*
- **Data received:** `8.32 KB (approx)`
- **Khôi phục dữ liệu:** Request cuối `TC-SP3-T03-05E` tự động đưa `T001` về cấu hình gốc (`threshold: 60`, `stopThreshold: 80`, `flowLitersPerHour: 48`, `targetLiters: 0.8`, `name: "Rau muống"`, `crop: "Chậu ẩm liên tục"`, `group: "Rau ăn lá"`, `plantedAt: null`, `harvestDays: null`, `notes: ""`, `photoUrl: null`).

### Bảng chi tiết 49 Test Cases đã thực thi

| Testcase | API / Kịch bản kiểm thử | Mong đợi | Thực tế | Time | Kết quả | Ghi chú |
| :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| `TC-SP3-T03-01A` | `PUT .../zones/T001` — cập nhật đầy đủ hợp lệ | 200 | 200 | 1257 ms | Pass | Đủ field setting, `profile` & 4 cờ MQTT (`boolean`) |
| `TC-SP3-T03-01B` | `PUT .../zones/T001` — `threshold: 95` (clamp trên) | 200 | 200 | 642 ms | Pass | Kẹp `threshold=90`, tự nâng `stopThreshold=100` |
| `TC-SP3-T03-01C` | `PUT .../zones/T001` — `threshold: 5` (clamp dưới) | 200 | 200 | 857 ms | Pass | Kẹp `threshold=10`, giữ nguyên `stopThreshold=100` |
| `TC-SP3-T03-01D` | `PUT .../zones/zone-1` — sai `zoneId` | 404 | 404 | 3 ms | Pass | `Zone not found` |
| `TC-SP3-T03-01E` | `PUT .../devices/esp32-not-found/.../T001` | 404 | 404 | 2 ms | Pass | `Device not found` |
| `TC-SP3-T03-02A` | `PUT .../zones/T001` — body rỗng `{}` | 400 | 400 | 3 ms | Pass | `No configuration fields provided` |
| `TC-SP3-T03-02B` | `PUT .../zones/T001` — `threshold: "abc"` | 400 | 400 | 2 ms | Pass | `threshold must be a number` |
| `TC-SP3-T03-02C` | `PUT .../zones/T001` — `threshold: 60, stopThreshold: 65` | 400 | 400 | 33 ms | Pass | `stopThreshold must be between 70 and 100 ...` |
| `TC-SP3-T03-02D` | `PUT .../zones/T001` — `threshold: 60, stopThreshold: 70` (gap=10) | 200 | 200 | 734 ms | Pass | Đúng biên khoảng cách tối thiểu `10` |
| `TC-SP3-T03-02E` | `PUT .../zones/T001` — `threshold: 60, stopThreshold: 101` | 400 | 400 | 45 ms | Pass | Vượt trần `100` |
| `TC-SP3-T03-02F` | `PUT .../zones/T001` — `stopThreshold: "abc"` | 400 | 400 | 3 ms | Pass | `stopThreshold must be a number` |
| `TC-SP3-T03-02G` | `PUT .../zones/T001` — `flowLitersPerHour: 48.5` | 400 | 400 | 2 ms | Pass | `flowLitersPerHour must be an integer` |
| `TC-SP3-T03-02H` | `PUT .../zones/T001` — `flowLitersPerHour: 0` | 400 | 400 | 2 ms | Pass | `flowLitersPerHour must be between 1 and 200` |
| `TC-SP3-T03-02I` | `PUT .../zones/T001` — `flowLitersPerHour: 201` | 400 | 400 | 1 ms | Pass | `flowLitersPerHour must be between 1 and 200` |
| `TC-SP3-T03-02J` | `PUT .../zones/T001` — `targetLiters: 0.05` | 400 | 400 | 3 ms | Pass | `targetLiters must be between 0.1 and 20` |
| `TC-SP3-T03-02K` | `PUT .../zones/T001` — `targetLiters: 25` | 400 | 400 | 1 ms | Pass | `targetLiters must be between 0.1 and 20` |
| `TC-SP3-T03-02L` | `PUT .../zones/T001` — `flow: 200, target: 0.1` (`1.8s`) | 400 | 400 | 42 ms | Pass | `run time between 10 and 600 seconds` |
| `TC-SP3-T03-02M` | `PUT .../zones/T001` — `flow: 36, target: 0.1` (**biên `10s`**) | 200 | 200 | 566 ms | Pass | Chấp nhận đúng biên dưới `10s` |
| `TC-SP3-T03-02N` | `PUT .../zones/T001` — `flow: 40, target: 0.1` (**cận `9s`**) | 400 | 400 | 44 ms | Pass | Chặn ngay dưới `10s` |
| `TC-SP3-T03-02O` | `PUT .../zones/T001` — `flow: 60, target: 10` (**biên `600s`**) | 200 | 200 | 572 ms | Pass | Chấp nhận đúng biên trên `600s` |
| `TC-SP3-T03-02P` | `PUT .../zones/T001` — `flow: 119, target: 20` (**cận `605s`**) | 400 | 400 | 44 ms | Pass | Chặn ngay trên `600s` |
| `TC-SP3-T03-03A` | `PUT .../zones/T001` — `name: "   "` | 400 | 400 | 2 ms | Pass | `name must be 1-60 characters` |
| `TC-SP3-T03-03B` | `PUT .../zones/T001` — `name` đúng `1` ký tự (`"A"`) | 200 | 200 | 128 ms | Pass | Biên dưới `name` |
| `TC-SP3-T03-03C` | `PUT .../zones/T001` — `name` đúng `60` ký tự | 200 | 200 | 131 ms | Pass | Biên trên `name` |
| `TC-SP3-T03-03D` | `PUT .../zones/T001` — `name` `61` ký tự | 400 | 400 | 1 ms | Pass | `name must be 1-60 characters` |
| `TC-SP3-T03-03E` | `PUT .../zones/T001` — `crop` đúng `160` ký tự | 200 | 200 | 92 ms | Pass | Trả trong `profile.description` (`len=160`) |
| `TC-SP3-T03-03F` | `PUT .../zones/T001` — `crop` `161` ký tự | 400 | 400 | 2 ms | Pass | `crop must be at most 160 characters` |
| `TC-SP3-T03-03G` | `PUT .../zones/T001` — `group: "Cây không hợp lệ"` | 400 | 400 | 2 ms | Pass | `group is not supported` |
| `TC-SP3-T03-03H` | `PUT .../zones/T001` — `notes` đúng `500` ký tự | 200 | 200 | 91 ms | Pass | Biên trên `notes` |
| `TC-SP3-T03-03I` | `PUT .../zones/T001` — `notes` `501` ký tự | 400 | 400 | 2 ms | Pass | `notes must be at most 500 characters` |
| `TC-SP3-T03-03J` | `PUT .../zones/T001` — `harvestDays: 1, plantedAt: null` | 200 | 200 | 99 ms | Pass | Biên dưới `harvestDays=1`, xóa `plantedAt` |
| `TC-SP3-T03-03K` | `PUT .../zones/T001` — `harvestDays: 365` | 200 | 200 | 87 ms | Pass | Biên trên `harvestDays=365` |
| `TC-SP3-T03-03L` | `PUT .../zones/T001` — `harvestDays: 400` | 400 | 400 | 4 ms | Pass | `harvestDays must be an integer from 1 to 365` |
| `TC-SP3-T03-03M` | `PUT .../zones/T001` — `harvestDays: 15.5` | 400 | 400 | 3 ms | Pass | Từ chối số thập phân |
| `TC-SP3-T03-03N` | `PUT .../zones/T001` — `plantedAt: -1` | 400 | 400 | 2 ms | Pass | `plantedAt must be a timestamp or null` |
| `TC-SP3-T03-04A` | `POST .../T001/photo` — upload PNG (`136 B`) | 200 | 200 | 67 ms | Pass | Trả `/uploads/esp32-garden-01-T001-*.png` |
| `TC-SP3-T03-04B` | `POST .../T001/photo` — upload JPEG (`632 B`) | 200 | 200 | 77 ms | Pass | Trả `*.jpg`, xóa ảnh cũ |
| `TC-SP3-T03-04C` | `POST .../T001/photo` — upload WebP (`38 B`) | 200 | 200 | 74 ms | Pass | Trả `*.webp`, xóa ảnh cũ |
| `TC-SP3-T03-04D` | `POST .../T001/photo` — **sát `4MB` (`4,100,000 B` JPEG)** | 200 | 200 | 86 ms | Pass | Chấp nhận `< 4 MiB` (`4,194,304 B`) |
| `TC-SP3-T03-04E` | `POST .../T001/photo` — **vượt `4MB` (`4,250,000 B` JPEG)** | 413 | 413 | 24 ms | Pass | Chặn vượt `4mb` *(body trả `Internal server error` — xem mục 3)* |
| `TC-SP3-T03-04F` | `POST .../T001/photo` — `image/gif` | 400 | 400 | 2 ms | Pass | `Photo must be a JPEG, PNG or WebP image` |
| `TC-SP3-T03-04G` | `POST .../T001/photo` — `image/png` rỗng | 400 | 400 | 2 ms | Pass | `Photo must be a JPEG, PNG or WebP image` |
| `TC-SP3-T03-04H` | `POST .../zone-1/photo` — sai `zoneId` | 404 | 404 | 3 ms | Pass | `Zone not found` |
| `TC-SP3-T03-04I` | `POST .../esp32-not-found/.../T001/photo` | 404 | 404 | 2 ms | Pass | `Device not found` |
| `TC-SP3-T03-05A` | `DELETE .../T001/photo` — xóa ảnh thành công | 200 | 200 | 61 ms | Pass | `photoUrl: null` |
| `TC-SP3-T03-05B` | `DELETE .../T001/photo` — xóa lặp khi đã `null` | 200 | 200 | 59 ms | Pass | Idempotent, vẫn `200 { photoUrl: null }` |
| `TC-SP3-T03-05C` | `DELETE .../zone-1/photo` — sai `zoneId` | 404 | 404 | 1 ms | Pass | `Zone not found` |
| `TC-SP3-T03-05D` | `DELETE .../esp32-not-found/.../T001/photo` | 404 | 404 | 3 ms | Pass | `Device not found` |
| `TC-SP3-T03-05E` | `PUT .../zones/T001` — khôi phục cấu hình gốc | 200 | 200 | 1273 ms | Pass | Khớp nguyên trạng `T001` ban đầu |

---

## 2. Kiểm thử Hiệu năng (Postman Performance Testing)

### Cấu hình chạy
- **Công cụ:** Postman CLI `v1.104.0` (`postman performance run --runner local`)
- **Collection:** `SP3-T03-zones-performance.postman_collection.json` (3 request an toàn trên `T001`: `PUT /zones/T001` giữ nguyên ngưỡng `60/80`, `POST /photo` PNG `136 B`, `DELETE /photo`)
- **Load profile:** `Fixed`
- **Virtual Users:** `5`
- **Duration:** `1 phút` *(tổng thời gian chạy thực tế gồm drain: `68 s`)*
- **Run ID:** `4d5ae2b6-c831-4bb0-ab3e-978dc03f4c56`

### 6 chỉ số đo được

| Chỉ số | Giá trị |
| :--- | :--- |
| **Total requests** | **413** *(0 transport errors, 0 script errors, 0 assertion failures)* |
| **Throughput** | **6.07 req/s** |
| **Avg response time** | **675.56 ms** |
| **Min / Max response time** | **65.07 ms / 2131.90 ms** |
| **P90 / P95 (P99)** | **1936.18 ms / 2010.28 ms** *(P99: `2083.10 ms`)* |
| **Error %** | **0.00%** |

![Biểu đồ hiệu năng SP3-T03](../reports/evidence/SP3-T03-perf.png)

### Phân tích điểm nghẽn & vấn đề đồng thời phát hiện
1. **Độ trễ đuôi cao (`P90 = 1936 ms`, `P95 = 2010 ms`) nhưng `0%` lỗi:**
   - `PERF-01` (`PUT /zones/T001`) vừa ghi DB Neon PostgreSQL (Singapore) vừa publish **4 lệnh MQTT QoS-1 tuần tự** (`SET_THRESHOLD_`, `SET_STOP_`, `SET_FLOW_`, `SET_TARGET_`) qua `await gateway.publish(...)` nối broker công khai HiveMQ → chiếm phần lớn thời gian phản hồi so với `POST`/`DELETE` ảnh (`~60–86 ms`).
   - Đề xuất tối ưu: publish MQTT song song bằng `Promise.allSettled` hoặc chỉ gửi các trường thực sự thay đổi, và chỉ dùng `POST /photo` với ảnh nhỏ/đã nén (Web đã nén JPEG `<= 1280px`).
2. **Phát hiện Race Condition khi `POST /photo` và `DELETE /photo` chạy đồng thời trên cùng zone:**
   - Sau 413 request dưới `5 VUs`, dù DB của `T001` đã được khôi phục `photoUrl: null`, thư mục `Code/Backend/data/uploads/` vẫn còn sót **40 file ảnh mồ côi** (`esp32-garden-01-T001-*.png`).
   - Nguyên nhân: `getZoneProfile()` → `saveZonePhotoFile()` / `setZonePhoto()` → `removeUploadFile()` không chạy trong transaction/lock theo `zoneId`, nên request sau đọc `previous.photoFile` cũ trước khi request trước kịp ghi DB.
   - Đã dọn sạch toàn bộ 40 file ảnh mồ côi và xác minh `GET /api/devices/esp32-garden-01/config` khớp 100% snapshot ban đầu của `T001`.

---

## 3. Tóm tắt Rà soát SRS (`FR-03`)

Chi tiết đã cập nhật tại [srs-review-checklist.md](./srs-review-checklist.md). Tóm tắt các phát hiện chính:
- **Khớp:** Đầy đủ rule `:deviceId` (`404`), `:zoneId` (`T001`–`T006` → `404`), body rỗng (`400`), clamp `threshold` (`10..90`), `stopThreshold` (`[threshold+10, 100]`), `flowLitersPerHour` nguyên (`1..200`), `targetLiters` (`0.1..20`), thời gian chạy `[10, 600]s`, biên `name`/`crop`/`group`/`plantedAt`/`harvestDays`/`notes`, `POST /photo` (`JPEG/PNG/WebP`, tối đa `4mb`, chống path traversal), `DELETE /photo` (`photoUrl: null`).
- **Lỗi thứ tự ghi DB trong `zones.ts:169-186`:** `saveZoneProfile()` được gọi **trước** bước validate `stopThreshold` → gửi đồng thời profile hợp lệ + `stopThreshold` sai sẽ trả `400` nhưng profile vẫn bị ghi đè vào DB.
- **4 chi tiết SRS cần bổ sung:**
  1. `POST /photo` vượt quá `4mb` (`4,194,304 B`) trả HTTP **`413`**, nhưng error handler `server.ts:83-99` đang trả message `{ "error": "Internal server error" }` thay vì `Payload too large`.
  2. Khi chỉ gửi `threshold` (không gửi `stopThreshold`), code giữ nguyên `stopThreshold` hiện tại và chỉ nâng tối thiểu `threshold + 10` (`clampStopThreshold`), đồng thời publish cả `SET_THRESHOLD_` lẫn `SET_STOP_`.
  3. Khi MQTT lỗi, `PUT` vẫn trả `200` kèm 4 cờ `appliedRemotely` / `stopSynced` / `targetSynced` / `flowSynced = false`; field trả về trong `profile` tên là `description` (khác input `crop`).
  4. `POST /photo` chỉ kiểm tra header `Content-Type` (chưa kiểm tra magic bytes), không xóa ảnh Cloudinary cũ (dựa vào `overwrite: true`), và `DELETE /photo` mang tính idempotent (`200` ngay cả khi chưa có ảnh). Ngoài ra, khi `POST`/`DELETE` ảnh đồng thời có thể để lại file mồ côi trên local disk (phát hiện thực tế khi chạy Performance `5 VUs`).
