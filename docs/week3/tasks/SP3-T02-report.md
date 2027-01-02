# SP3-T02 · Nguyễn Trọng Đăng

[Collection SP3-T02](../../../postman/collections/SP3-T02%20-%20Soil%20%26%20Advice.postman_collection.json) · [FR-02](../../common/SRS.md)

## Functional

Ngày 31/12/2026, chạy Collection Runner trong Postman với Smart Irrigation - Local và esp32-garden-01 tại localhost:3001. Kết quả cuối cùng ghi nhận 10/10 test case đạt, 22/22 assertion pass và 0 assertion fail. Thời gian phản hồi trung bình là 183,9 ms.

| Request | HTTP thực tế | Thời gian (ms) | Ghi chú |
| --- | --- | ---: | --- |
| 01A | 200 | 124 | Cập nhật loại đất hợp lệ, 2/2 assertion pass |
| 01B | 400 | 7 | Từ chối loại đất không hợp lệ, 2/2 assertion pass |
| 02A | 200 | 226 | Cập nhật ngưỡng mưa, 2/2 assertion pass |
| 02B | 400 | 5 | Từ chối ngưỡng mưa không hợp lệ, 2/2 assertion pass |
| 03A | 200 | 160 | Đủ 6 khu vực, 2/2 assertion pass |
| 03B | 404 | 6 | Device not found, 2/2 assertion pass |
| 04A | 200 | 1298 | Áp dụng gợi ý cho 6 khu vực, 3/3 assertion pass |
| 04B | 404 | 3 | Device not found, 2/2 assertion pass |
| 05A | 200 | 7 | Gợi ý tưới khu vực T001, 3/3 assertion pass |
| 05B | 404 | 3 | Zone not found, 2/2 assertion pass |

Trong các lần chạy đầu, API lấy gợi ý tưới toàn vườn gặp lỗi Empty request URL, API áp dụng gợi ý gặp lỗi kiểm tra trường zones và API cập nhật ngưỡng mưa hợp lệ trả HTTP 400.

Sau khi sửa URL, sử dụng đúng trường applied, điều chỉnh Body JSON của ngưỡng mưa và bổ sung pm.test cho các case 01A, 01B và 02B, cả 10 test case đều đạt kết quả mong đợi. Toàn bộ 22 assertion pass, tương ứng tỷ lệ 100%.

## Performance

Chạy Performance Testing trong Postman với Smart Irrigation - Local, tải Fixed trong 60 giây mỗi lượt. Phạm vi kiểm thử gồm 10 request hợp lệ và không hợp lệ thuộc 5 API Soil, Rain & Advice.

Số liệu được lấy từ lần chạy #5 với 5 VUs và lần chạy #6 với 10 VUs.

| VU | Tổng request | Req/s | TB (ms) | Min (ms) | Max (ms) | P90 (ms) | P95 (ms) | Lỗi (%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 931 | 15.58 | 277.45 | 0.79 | 2796.62 | 1663.95 | 2394.12 | 0.43 |
| 10 | 1860 | 30.16 | 280.36 | 0.56 | 3778.14 | 1804.56 | 2393.15 | 0.11 |

Khi tăng từ 5 lên 10 VUs, thông lượng tăng 93,58%, từ 15,58 lên 30,16 request/giây. Thời gian phản hồi trung bình tăng nhẹ khoảng 1,05%, từ 277,45 lên 280,36 ms.

Ở mức tải 5 VUs, Error Rate là 0,43%, tương ứng 4 request chưa nhận được phản hồi trước khi bài kiểm thử kết thúc. Ở mức tải 10 VUs, Error Rate là 0,11%, tương ứng 2 request chưa nhận được phản hồi. Failure Rate của cả hai lượt chạy đều bằng 0%.

| VU | P99 (ms) | CPU đỉnh | Bộ nhớ đỉnh |
| --- | --- | --- | --- |
| 5 | 2576.91 | 42.6% | 83.0% |
| 10 | 2628.91 | 46.2% | 84.4% |

| VU | Tổng assertion | Passed | Failed | Pass Rate |
| --- | --- | --- | --- | --- |
| 5 | 2032 | 2032 | 0 | 100% |
| 10 | 4131 | 4131 | 0 | 100% |

Tỷ lệ Pass được tính trên những assertion đã thực thi và không bao gồm các request chưa nhận được phản hồi.

### Kết quả chi tiết theo request

| VU | Request | Tổng request | Req/s | TB (ms) | Min (ms) | Max (ms) | Lỗi (%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 5 | 01A | 95 | 1.59 | 11.60 | 1.92 | 163.31 | 0.00 |
| 5 | 01B | 95 | 1.59 | 2.21 | 1.09 | 7.87 | 0.00 |
| 5 | 02A | 95 | 1.59 | 323.59 | 206.27 | 751.81 | 0.00 |
| 5 | 02B | 94 | 1.57 | 2.67 | 0.86 | 7.66 | 0.00 |
| 5 | 03A | 94 | 1.57 | 11.12 | 2.15 | 190.50 | 0.00 |
| 5 | 03B | 94 | 1.57 | 1.89 | 0.79 | 4.00 | 0.00 |
| 5 | 04A | 94 | 1.57 | 2381.86 | 1663.95 | 2796.62 | 4.26 |
| 5 | 04B | 90 | 1.51 | 2.36 | 0.80 | 6.91 | 0.00 |
| 5 | 05A | 90 | 1.51 | 5.48 | 2.22 | 13.14 | 0.00 |
| 5 | 05B | 90 | 1.51 | 1.93 | 0.97 | 4.33 | 0.00 |
| 10 | 01A | 189 | 3.07 | 15.90 | 1.24 | 239.72 | 0.00 |
| 10 | 01B | 189 | 3.07 | 2.81 | 0.62 | 17.16 | 0.00 |
| 10 | 02A | 189 | 3.07 | 353.55 | 208.48 | 1540.01 | 0.00 |
| 10 | 02B | 189 | 3.07 | 3.72 | 0.80 | 12.68 | 0.00 |
| 10 | 03A | 189 | 3.07 | 7.89 | 1.89 | 22.74 | 0.00 |
| 10 | 03B | 189 | 3.07 | 2.46 | 0.71 | 8.00 | 0.00 |
| 10 | 04A | 189 | 3.07 | 2361.14 | 1771.29 | 3778.14 | 1.06 |
| 10 | 04B | 179 | 2.90 | 2.75 | 0.56 | 9.03 | 0.00 |
| 10 | 05A | 179 | 2.90 | 7.22 | 2.23 | 20.08 | 0.00 |
| 10 | 05B | 179 | 2.90 | 2.32 | 0.78 | 11.07 | 0.00 |
## Rà soát FR-02
- **R-02.1 – Cấu hình đất.** `garden-settings-repository.ts` định nghĩa `SOIL_TYPES` gồm Đất phù sa, Đất đỏ bazan và Đất cát, thống nhất với SRS. Dữ liệu không thuộc danh sách trả HTTP 400 với thông báo `soil is not supported`. Hai case 01A và 01B đều đạt 2/2 assertion.

- **R-02.2 – Ngưỡng mưa.** `http/routes/config.ts` kiểm tra kiểu Number và `Number.isFinite()`. Hàm `clampRainThreshold()` trong `garden-settings-repository.ts` làm tròn và giới hạn giá trị trong khoảng 40..100 trước khi lưu DB. Backend thực hiện publish MQTT `SET_RAIN_THRESHOLD_<value>`. Case 02A và 02B trả đúng HTTP 200 và 400, đồng thời đạt 4/4 assertion.

- **R-02.3 – Gợi ý tưới toàn vườn.** `zone-advice.ts` tính ngưỡng tưới đề xuất dựa trên nhóm cây, loại đất, giai đoạn sinh trưởng và thời tiết. Quy tắc tuổi telemetry tối đa 30 phút được định nghĩa trong `http/config-view.ts`, không phải trực tiếp trong `zone-advice.ts`. Case 03A xác nhận trả đủ 6 khu vực.

- **R-02.4 – Áp dụng gợi ý tưới.** `http/routes/config.ts` gọi `saveZoneSetting()` để lưu ngưỡng đề xuất và sử dụng `deriveStopThreshold()` để tính ngưỡng dừng theo công thức `min(100, threshold + 20)`. Sau đó thực hiện publish MQTT `SET_THRESHOLD_<zoneId>_<value>`. Case 04A đạt 3/3 assertion.

- **R-02.5 – Gợi ý tưới từng khu vực.** `http/routes/config.ts` sử dụng `isZoneId()` để kiểm tra khu vực thuộc T001–T006. Zone không hợp lệ trả HTTP 404 với thông báo `Zone not found`. Case 05A và 05B đạt tổng cộng 5/5 assertion.
