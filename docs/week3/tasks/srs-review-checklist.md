# Bảng Rà Soát SRS (`docs/week3/tasks`)

- **Tài liệu đối chiếu:** [SRS.md](../../common/SRS.md)
- **Mục tiêu:** Mỗi thành viên kiểm tra trực tiếp giữa **SRS ↔ Code Backend/Frontend ↔ Bộ Postman Testcases** của cụm mình, ghi rõ trạng thái `Khớp`, `Lệch` hoặc `Thiếu` để cập nhật lại SRS và testcase cho chính xác 100%.

| Mục SRS | Người rà soát | File code cần đối chiếu | Tình trạng (`Khớp` / `Lệch` / `Thiếu`) | Chi tiết phát hiện & Đề xuất chỉnh sửa |
| :--- | :--- | :--- | :--- | :--- |
| **1. Kiến trúc & Mục 3 NFR** *(2s/5s, 12s timeout, 10 phút, 30 ngày, CORS, 16kb/4mb)* | Nguyễn Hoàng Triều (`SP3-T01`) | `server.ts`, `config.ts`, `retention.ts`, `realtime/*`, `README.md` | `Pending` | *(cập nhật kết quả đối chiếu)* |
| **2. FR-01: Health & Garden Config** *(4 API)* | Nguyễn Hoàng Triều (`SP3-T01`) | `server.ts`, `http/router.ts`, `http/routes/config.ts`, `http/config-view.ts`, `zone-settings-repository.ts` | `Pending` | *(cập nhật kết quả đối chiếu)* |
| **3. FR-02: Soil, Rain & Advice** *(5 API)* | Nguyễn Trọng Đăng (`SP3-T02`) | `http/routes/config.ts`, `garden-settings-repository.ts`, `zone-advice.ts`, Web/Mobile config UI | `Khớp` | *( Khớp `SOIL_TYPES`, clamp mưa `40..100`, telemetry tối đa `30 phút`. Functional đạt 10/10 case, 22/22 assertion pass. Đã chạy Performance 5 và 10 VUs, Failure Rate 0%. Cần xác minh Mobile UI và kiểm thử giá trị biên.)* |
| **4. FR-03: Quản lý Zone, Hồ sơ & Ảnh** *(3 API)* | Nguyễn Quốc Huy (`SP3-T03`) | `http/routes/zones.ts`, `domain.ts`, `uploads.ts`, `zone-profile-repository.ts`, `zone-settings-repository.ts` | `Pending` | *(kiểm tra `T001`–`T006`, `10–600s`, `CROP_GROUPS`, `4mb`, Cloudinary vs local)* |
| **5. FR-04: Telemetry, Tưới, Lệnh & WS `/realtime`** *(6 API + WS)* | Nguyễn Minh Chung (`SP3-T04`) | `http/routes/telemetry.ts`, `http/routes/commands.ts`, `telemetry-repository.ts`, `watering-repository.ts`, `realtime/*` | `Pending` | *(kiểm tra `bucketMs >= 1000`, `days 1..365`, `409 manual mode`, `503 MQTT`, WS messages)* |
| **6. FR-05: Alerts & Push Notifications** *(4 API + alerts)* | Nguyễn Lê Gia Bảo (`SP3-T05`) | `http/routes/push.ts`, `push.ts`, `push-repository.ts`, `alerts.ts`, Mobile Settings | `Pending` | *(kiểm tra `Expo.isExpoPushToken`, `ios`/`android`, `409` chưa có token, các ngưỡng/cooldown alert)* |
