# SP3-T02 · Nguyễn Trọng Đăng

[Collection SP3-T02](../../../postman/collections/SP3-T02%20-%20Soil%20%26%20Advice.postman_collection.json) · [FR-02](../../common/SRS.md)

## Functional

Ngày 31/12/2026, chạy Collection Runner trong Postman với Smart Irrigation - Local và esp32-garden-01 tại localhost:3001. Kết quả ghi nhận 10/10 request trả đúng mã HTTP mong đợi, 16/16 assertion pass và 0 assertion fail. Thời gian phản hồi trung bình là 183,8 ms.

| Request | HTTP thực tế | Thời gian (ms) | Ghi chú |
| --- | --- | ---: | --- |
| 01A | 200 | 92 | Cập nhật loại đất hợp lệ |
| 01B | 400 | 7 | Từ chối loại đất không hợp lệ |
| 02A | 200 | 223 | Cập nhật ngưỡng mưa, 2/2 assertion pass |
| 02B | 400 | 6 | Từ chối ngưỡng mưa không hợp lệ |
| 03A | 200 | 143 | Đủ 6 khu vực, 2/2 assertion pass |
| 03B | 404 | 5 | Device not found, 2/2 assertion pass |
| 04A | 200 | 1336 | Áp dụng gợi ý cho 6 khu vực, 3/3 assertion pass |
| 04B | 404 | 9 | Device not found, 2/2 assertion pass |
| 05A | 200 | 14 | Gợi ý tưới khu vực T001, 3/3 assertion pass |
| 05B | 404 | 3 | Zone not found, 2/2 assertion pass |

Trong các lần chạy đầu, API lấy gợi ý tưới toàn vườn gặp lỗi Empty request URL, API áp dụng gợi ý gặp lỗi kiểm tra trường zones và API cập nhật ngưỡng mưa hợp lệ trả 400.

Sau khi sửa URL, sử dụng đúng trường applied và điều chỉnh Body JSON của ngưỡng mưa, cả 10 request đều trả đúng mã HTTP mong đợi. Toàn bộ 16 assertion được thực thi đều pass. Các case 01A, 01B và 02B cần bổ sung pm.test để hoàn thiện kiểm thử tự động.

## Performance

Chạy Performance Testing trong Postman với Smart Irrigation - Local, tải Fixed trong 60 giây mỗi lượt. Phạm vi kiểm thử gồm 10 request thuộc 5 API Soil, Rain & Advice.

| VU | Tổng request | Req/s | TB (ms) | Min (ms) | Max (ms) | P90 (ms) | P95 (ms) | Lỗi (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 870 | 14.33 | 290.12 | 0.57 | 3287.95 | 471.17 | 2527.53 | 0.00 |
| 10 | 1766 | 29.10 | 289.49 | 0.76 | 3168.87 | 1429.82 | 2493.83 | 0.34 |

Khi tăng từ 5 lên 10 VUs, thông lượng tăng 103,07% và thời gian phản hồi trung bình giảm nhẹ từ 290,12 xuống 289,49 ms.

Ở mức tải 5 VUs, Error Rate và Failure Rate đều bằng 0%. Ở mức tải 10 VUs, Error Rate là 0,34%, tương ứng 6 request chưa nhận được phản hồi trước khi kết thúc bài kiểm thử. Failure Rate vẫn bằng 0%.

| VU | P99 (ms) | CPU đỉnh | Bộ nhớ đỉnh |
| --- | --- | --- | --- |
| 5 | 2744.63 | 29.0% | 82.0% |
| 10 | 2631.86 | 43.8% | 82.5% |

| VU | Tổng assertion | Passed | Failed | Pass Rate |
| --- | --- | --- | --- | --- |
| 5 | 1380 | 1380 | 0 | 100% |
| 10 | 2794 | 2794 | 0 | 100% |

| VU | Request | Tổng request | Req/s | TB (ms) | Min (ms) | Max (ms) | Lỗi (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 01A | 89 | 1.47 | 11.65 | 1.35 | 161.94 | 0.00 |
| 5 | 01B | 89 | 1.47 | 1.86 | 0.88 | 6.87 | 0.00 |
| 5 | 02A | 89 | 1.47 | 369.42 | 214.44 | 1115.48 | 0.00 |
| 5 | 02B | 89 | 1.47 | 2.16 | 0.87 | 12.93 | 0.00 |
| 5 | 03A | 88 | 1.45 | 9.76 | 2.32 | 176.28 | 0.00 |
| 5 | 03B | 88 | 1.45 | 1.83 | 0.57 | 5.25 | 0.00 |
| 5 | 04A | 85 | 1.40 | 2546.95 | 2194.49 | 3287.95 | 0.00 |
| 5 | 04B | 85 | 1.40 | 1.63 | 0.80 | 3.34 | 0.00 |
| 5 | 05A | 84 | 1.38 | 4.12 | 2.28 | 8.88 | 0.00 |
| 5 | 05B | 84 | 1.38 | 1.61 | 0.60 | 3.32 | 0.00 |
| 10 | 01A | 180 | 2.97 | 19.71 | 1.49 | 323.78 | 0.00 |
| 10 | 01B | 180 | 2.97 | 3.36 | 0.83 | 18.13 | 0.00 |
| 10 | 02A | 180 | 2.97 | 349.63 | 217.16 | 1112.42 | 0.00 |
| 10 | 02B | 180 | 2.97 | 5.02 | 0.90 | 32.37 | 0.00 |
| 10 | 03A | 180 | 2.97 | 9.08 | 2.34 | 36.63 | 0.00 |
| 10 | 03B | 178 | 2.93 | 3.84 | 0.76 | 15.19 | 0.00 |
| 10 | 04A | 178 | 2.93 | 2460.17 | 1414.72 | 3168.87 | 3.37 |
| 10 | 04B | 170 | 2.80 | 4.66 | 0.88 | 24.61 | 0.00 |
| 10 | 05A | 170 | 2.80 | 9.34 | 1.87 | 34.25 | 0.00 |
| 10 | 05B | 170 | 2.80 | 3.79 | 0.84 | 13.39 | 0.00 |

## Rà soát FR-02 và NFR

- **Loại đất.** `garden-settings-repository.ts` định nghĩa `SOIL_TYPES` gồm Đất phù sa, Đất đỏ bazan và Đất cát. Loại đất mặc định là Đất phù sa. `http/routes/config.ts` kiểm tra kiểu dữ liệu và danh sách loại đất được hỗ trợ, trả 400 nếu dữ liệu không hợp lệ.

- **Ngưỡng mưa.** `garden-settings-repository.ts` quy định ngưỡng mưa mặc định là 100, giới hạn từ 40 đến 100. Hàm `clampRainThreshold()` làm tròn và tự giới hạn giá trị trong khoảng 40..100. Nên ghi rõ trong SRS rằng giá trị số ngoài phạm vi được điều chỉnh về giới hạn thay vì bị từ chối.

- **Telemetry.** `http/config-view.ts` định nghĩa `ADVICE_TELEMETRY_MAX_AGE_MS = 30 * 60_000`. Telemetry có tuổi không quá 30 phút được sử dụng để tính gợi ý tưới. Dữ liệu quá hạn hoặc không tồn tại sẽ bị bỏ qua khi tính gợi ý thời tiết.

- **Gợi ý tưới.** `zone-advice.ts` tính ngưỡng tưới dựa trên loại đất, nhóm cây trồng, giai đoạn sinh trưởng, nhiệt độ, độ ẩm không khí, lượng mưa và mùa. Ngưỡng độ ẩm đề xuất nằm trong khoảng 10–90%. Hệ thống hỗ trợ gợi ý toàn vườn và từng khu vực.

- **Áp dụng gợi ý.** `http/routes/config.ts` lưu ngưỡng tưới đề xuất vào PostgreSQL và đồng bộ cấu hình qua MQTT. Khi MQTT mất kết nối, cấu hình vẫn được lưu và API trả HTTP 200 với `appliedRemotely=false`.

- **Lỗi thiết bị và khu vực.** `http/router.ts` trả 404 Device not found khi deviceId không hợp lệ. `http/routes/config.ts` trả 404 Zone not found khi zoneId không hợp lệ. Các case 03B, 04B và 05B đều đạt kết quả mong đợi.

- **Web UI.** `garden-data.ts` sử dụng danh sách loại đất tiếng Việt thống nhất với Backend. `WeatherCard.tsx` và `useMqtt.ts` giới hạn ngưỡng mưa từ 40–100. `GardenSoilPlan.tsx` hỗ trợ thay đổi loại đất, xem và áp dụng gợi ý tưới.

- **Mobile UI.** Phiên bản mã nguồn đã rà soát hỗ trợ chức năng chặn tưới khi mưa và phân tích độ ẩm. Cần xác minh đầy đủ chức năng cấu hình loại đất, ngưỡng mưa và Advice trên nhánh SP3.
