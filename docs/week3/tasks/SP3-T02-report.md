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

## Rà soát FR-02

-- **R-02.1 – Cấu hình đất.** `garden-settings-repository.ts` định nghĩa `SOIL_TYPES` gồm Đất phù sa, Đất đỏ bazan và Đất cát, thống nhất với SRS. Dữ liệu không thuộc danh sách trả HTTP 400 với thông báo `soil is not supported`. Case 01A và 01B trả đúng mã HTTP mong đợi.

- **R-02.2 – Ngưỡng mưa.** `http/routes/config.ts` kiểm tra kiểu Number và `Number.isFinite()`. Hàm `clampRainThreshold()` trong `garden-settings-repository.ts` làm tròn và giới hạn giá trị trong khoảng 40..100 trước khi lưu DB. Backend gửi lệnh MQTT `SET_RAIN_THRESHOLD_<value>`. Case 02A và 02B trả đúng HTTP 200 và 400.

- **R-02.3 – Gợi ý tưới toàn vườn.** `zone-advice.ts` tính ngưỡng tưới đề xuất dựa trên nhóm cây, loại đất, giai đoạn sinh trưởng và thời tiết. Quy tắc tuổi telemetry tối đa 30 phút được định nghĩa trong `http/config-view.ts`, không phải trực tiếp trong `zone-advice.ts`. Case 03A xác nhận trả đủ 6 khu vực.

- **R-02.4 – Áp dụng gợi ý tưới.** `http/routes/config.ts` gọi `saveZoneSetting()` để lưu ngưỡng đề xuất và sử dụng `deriveStopThreshold()` để tính ngưỡng dừng theo công thức `min(100, threshold + 20)`. Sau đó gửi MQTT `SET_THRESHOLD_<zoneId>_<value>`. Case 04A đạt 3/3 assertion.

- **R-02.5 – Gợi ý tưới từng khu vực.** `http/routes/config.ts` sử dụng `isZoneId()` để kiểm tra khu vực thuộc T001–T006. Zone không hợp lệ trả HTTP 404 với thông báo `Zone not found`. Case 05A và 05B đều đạt các assertion mong đợi.
