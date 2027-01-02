# Báo cáo chi tiết SP3-T05: Alerts & Push Notifications

- **Người thực hiện:** Nguyễn Lê Gia Bảo (`SP3-T05`)
- **Nhánh Git:** `feat/SP3-T05-perf-srs-push`
- **Phạm vi:** 4 API Push Notifications (`GET`, `POST`, `DELETE`, `POST /notifications/test`), `alerts.ts`, và rà soát `SRS FR-05`.

## 1. Môi trường kiểm thử
- **Backend:** Kết nối database Cloud **Neon PostgreSQL** (`DATABASE_URL` trong `.env`, `DATABASE_SSL=true`) do Docker local bị treo.
- **Công cụ:** Postman Desktop.

## 2. Kết quả Performance Test (Postman Desktop)
- **Cấu hình:** `Fixed`, `5 Virtual Users`, `1 min` (chọn 4 request an toàn: `01`, `02A`, `02B`, `03A` để tránh spam push thật).
- **Tổng số request:** `2,540`
- **Thông lượng (Throughput):** `41.73 req/s`
- **Độ trễ trung bình (Avg):** `71.09 ms`
- **P95 latency:** `259.43 ms`
- **Tỷ lệ lỗi (Error rate):** `0.00%`
- **Minh chứng:** `docs/week3/reports/evidence/SP3-T05-perf.png`

## 3. Rà soát SRS (`FR-05`)
Đã đối chiếu với `http/routes/push.ts`, `push.ts`, `push-repository.ts`, `alerts.ts` và cập nhật trạng thái **Khớp (đã vá SRS v1.2)** trong `docs/week3/tasks/srs-review-checklist.md`:
- Khớp `GET`, `POST` (`isExpoPushToken`, `ios`/`android`, `201`/`400`), `DELETE` (`query` ưu tiên `body`, `400`/`200`), `POST /notifications/test` (`409` khi chưa có token).
- Đã bổ sung: `notifications/test` hardcode nội dung `Greenflow`, ngưỡng dự báo mưa `>= 40%`, gộp thiếu ẩm/tưới, và cooldown trên RAM (`1m/5m/10m/30m/60m`). 
