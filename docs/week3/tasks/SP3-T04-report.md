# SP3-T04 · Nguyễn Minh Chung

[Collection SP3-T04 (v3)](../../../postman/collections/SP3-T04-telemetry-commands.postman_collection.json) · [FR-04](../../common/SRS.md#fr-04-telemetry-lịch-sử-tưới-lệnh-điều-khiển--realtime-sp3-t04)

## Functional

Ngày 31/12/2026, chạy từng request trong Postman với Smart Irrigation - Local và esp32-garden-01. Kết quả cuối cùng sau khi chạy lại 06D đúng điều kiện là 14/14 case đạt, 28/28 kiểm tra pass. Các case 01A–06C chạy tại localhost:3001. Case 06D chạy riêng tại 127.0.0.1:3011.

| Request | HTTP thực tế | Ghi chú |
| --- | --- | --- |
| 01A, 01B | 200, 404 | Snapshot 6 zone. Thiết bị sai trả Device not found |
| 02A, 02B | 200, 400 | limit=100, bucketMs=1000, count=0, samples=[] trong 24 giờ. Khoảng thời gian đảo ngược bị từ chối |
| 03A, 03B | 200, 404 | Đủ 6 zone. Thiết bị sai trả Device not found |
| 04A, 04B | 200, 400 | days=365 trả removed với cả 4 bộ đếm bằng 0. days=0 bị từ chối |
| 05A, 05B | 200, 404 | limit=100. Thiết bị sai trả Device not found |
| 06A, 06B | 202, 400 | MODE_AUTO được chấp nhận, có commandId và appliedRemotely=true. Action INVALID bị từ chối |
| 06C | 409 | Pump control requires manual mode |
| 06D | 503 | 2/2 kiểm tra pass. MQTT unavailable, 5 ms |

Lần đầu 06D trả 202 vì MQTT vẫn kết nối. Lần thử tiếp theo trả 404 do đường dẫn bị lặp. Sau khi sửa URL và dùng route thử nghiệm riêng với MQTT mất kết nối, Postman xác nhận cả mã 503 và nội dung JSON.

## Performance

Kiểm tra trước khi đo tại localhost:3001 ghi nhận 0 mẫu lịch sử trong 24 giờ và 4 lệnh. Ghi lại số mẫu tại thời điểm chạy để diễn giải kết quả.

Chọn 02A và 05A trong Postman, tải Fixed trong 60 giây mỗi lượt. Ghi số liệu sau khi chạy.

| VU | Tổng request | Req/s | TB (ms) | Min (ms) | Max (ms) | P90 (ms) | P95 (ms) | Lỗi (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 11457 | 190.41 | 2.28 | 0.75 | 150.74 | 3.26 | 3.79 | 0.00 |
| 10 | 14563 | 242.05 | 3.94 | 0.74 | 230.25 | 6.02 | 7.11 | 0.00 |

Khi tăng từ 5 lên 10 VUs, thông lượng tăng 27,1% và thời gian phản hồi trung bình tăng từ 2,28 lên 3,94 ms. Cả hai lượt đều có Error và Failure bằng 0%. Postman cảnh báo tài nguyên máy có thể giới hạn tải tạo được. Min và Max chung lấy từ giá trị nhỏ nhất và lớn nhất của hai request.

| VU | P99 (ms) | CPU đỉnh | Bộ nhớ đỉnh |
| --- | --- | --- | --- |
| 5 | 5.35 | 26.0% | 77.9% |
| 10 | 10.43 | 23.3% | 78.9% |

| VU | Request | Tổng request | Req/s | TB (ms) | Min (ms) | Max (ms) | Lỗi (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 02A | 5730 | 95.23 | 2.69 | 1.26 | 150.74 | 0.00 |
| 5 | 05A | 5727 | 95.18 | 1.87 | 0.75 | 48.58 | 0.00 |
| 10 | 02A | 7283 | 121.05 | 4.38 | 1.44 | 230.25 | 0.00 |
| 10 | 05A | 7280 | 121.00 | 3.50 | 0.74 | 36.38 | 0.00 |

## Rà soát FR-04 và NFR

- **Telemetry.** Wokwi `config.h` và `main.cpp` đặt chu kỳ điều khiển 2 giây, gọi publishTelemetry trong chu kỳ. `realtime/live-service.ts` ghi lịch sử khi mẫu mới cách lần ghi trước ít nhất 5 giây và không phải retained. Nên sửa NFR thành khoảng cách tối thiểu 5 giây. Với mẫu đều 2 giây, khoảng cách thực tế có thể là 6 giây.
- **Lỗi thiết bị.** `http/router.ts` trả 404 Device not found cho mọi route có deviceId sai. Bổ sung quy tắc chung vào SRS. Thiết bị hợp lệ chưa có snapshot trả 404 Telemetry not available tại `routes/telemetry.ts`.
- **History.** Khớp điều kiện from < to, kiểm tra zoneId, bucketMs tối thiểu 1000 và days nguyên từ 1 đến 365. Bổ sung limit mặc định 2000, giới hạn 1–10000 theo từng zone trong `telemetry-repository.ts`.
- **Watering.** `watering-repository.ts` tổng hợp lastRun, todayLiters và todayRuns. Route trả đủ 6 zone và tính đầu ngày theo giờ máy chủ. Nên ghi rõ múi giờ trong SRS.
- **Lệnh.** `routes/commands.ts` khớp 409 khi điều khiển bơm ở auto, 202 khi gửi thành công, 503 khi MQTT lỗi với lệnh thường. SET_THRESHOLD và SET_STOP đã lưu vẫn trả 202 với appliedRemotely=false. `realtime/commands.ts` đặt hạn xác nhận 12 giây. Bổ sung giới hạn nhật ký 1–500, mặc định 50 theo `command-log-repository.ts`.
- **WebSocket.** `server.ts` đăng ký /realtime. `live-service.ts` gửi telemetry, device-status và ping mỗi 30 giây. `realtime/commands.ts` phát command-result. Thử kết nối thực tế đã nhận telemetry và device-status. Chưa đo chu kỳ ping hoặc xác nhận command-result khi chạy.
