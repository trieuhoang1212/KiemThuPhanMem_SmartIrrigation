# Hướng Dẫn Chi Tiết Tuần 2: Add Backend Endpoint Vào Postman & Kiểm Thử (5 Thành Viên)

Tài liệu này hướng dẫn từng bước để **cả 5 thành viên** thực hiện đúng toàn bộ yêu cầu của thầy (có branch riêng, add Backend & endpoint vào Postman, hiểu cốt lõi code, có `Task ID`, có Testcase Key + kết quả thực thi, có commit GitHub và báo cáo).

---

## Bước 1: Tạo branch riêng từ `main`
Trước khi làm việc, **không code/làm trực tiếp trên `main`**. Mở terminal trong thư mục `Project` và chạy:

```bash
git checkout main
git pull origin main
git checkout -b <ten-branch-cua-ban>
```

Tên branch quy định theo từng thành viên:
- **Triều (`SP2-T01`):** `feat/SP2-T01-postman-health-config`
- **Đăng (`SP2-T02`):** `feat/SP2-T02-postman-soil-advice`
- **Huy (`SP2-T03`):** `feat/SP2-T03-postman-zones`
- **Chung (`SP2-T04`):** `feat/SP2-T04-postman-telemetry-cmd`
- **Bảo (`SP2-T05`):** `feat/SP2-T05-postman-push`

---

## Bước 2: Đọc code Backend của cụm mình phụ trách
Để khắc phục hạn chế Tuần 1 (*chưa hiểu sâu cốt lõi code*), mỗi thành viên mở file tương ứng trong `Smart-Irrigation-System-IoT/Code/Backend/src/` trước khi tạo request Postman:

- **`SP2-T01` (Triều):** `src/server.ts` (`/api/health`), `src/http/routes/config.ts` (`/api/config`, `/config`, `/config/changes`)
- **`SP2-T02` (Đăng):** `src/http/routes/config.ts` (`/config/soil`, `/config/rain`, `/config/advice`, `/config/advice/apply`, `/config/zones/:zoneId/advice`)
- **`SP2-T03` (Huy):** `src/http/routes/zones.ts` (`PUT .../zones/:zoneId`, `POST/DELETE .../photo`)
- **`SP2-T04` (Chung):** `src/http/routes/telemetry.ts` và `src/http/routes/commands.ts`
- **`SP2-T05` (Bảo):** `src/http/routes/push.ts`

Khi đọc code, hãy chú ý 3 điểm:
1. **Method & URL** (có `:deviceId`, `:zoneId` hay query param như `?limit=`, `?days=` không?).
2. **Body đầu vào** (những field nào bắt buộc, kiểu dữ liệu gì, giới hạn min/max ra sao?).
3. **Status code & JSON trả về** (`200`/`201`/`202` khi đúng; `400`/`404`/`409`/`503` khi lỗi gì?).

---

## Bước 3: Chạy Backend & Add Endpoint vào Postman
1. **Khởi động Backend** trên máy (mặc định chạy ở `http://localhost:3001`, `DEFAULT_DEVICE_ID = esp32-garden-01`).
2. **Mở Postman**, tạo Environment chung (hoặc dùng biến collection):
   - `baseUrl` = `http://localhost:3001`
   - `deviceId` = `esp32-garden-01`
   - `zoneId` = `zone-1`
3. **Tạo Collection riêng cho task của bạn** (ví dụ `SP2-T02 - Soil & Advice`), add đủ các endpoint được giao, điền sẵn Header `Content-Type: application/json` và Body JSON mẫu cho các request `POST`/`PUT`/`DELETE`.
4. **Export Collection** ra file `.json` lưu vào thư mục `postman/collections/` (ví dụ `postman/collections/SP2-T02-soil-advice.postman_collection.json`).

---

## Bước 4: Thiết kế Testcase & Thực thi kiểm thử
Mỗi endpoint cần ít nhất **1 case thành công** và **1 case lỗi (validation/không tìm thấy)**:
1. Đặt **Key Testcase** chuẩn theo `Task ID`: `TC-SP2-T01-01`, `TC-SP2-T01-02`, ...
2. Bấm **Send** trên Postman cho từng case, kiểm tra Status Code & Response Body trả về có khớp với code Backend hay không.
3. Ghi lại kết quả (`Pass` / `Fail`), ngày chạy và ghi chú vào bảng trong [week2-tasks.md](../tasks/week2-tasks.md) (hoặc file testcase riêng của nhóm nếu tách file).

---

## Bước 5: Commit, Push lên GitHub & Cập nhật Daily Meeting
1. Kiểm tra lại file đã làm (`git status`), commit đúng chuẩn:
   ```bash
   git add postman/ docs/week2/
   git commit -m "[SP2-T0x] test: add <ten-cum> endpoints to postman and testcases"
   git push -u origin <ten-branch-cua-ban>
   ```
   *(Thay `SP2-T0x` bằng mã task của bạn, ví dụ `[SP2-T02]`)*
2. Cập nhật 3 câu hỏi ngắn vào [daily-meeting.md](../reports/daily-meeting.md) hằng ngày.
3. **Hạn chót làm Endpoint & Postman:** Hoàn thành toàn bộ trước **hết thứ 4 (`2026-12-23`)**. Sau tối thứ 6 (`2026-12-25`) Leader tổng hợp báo cáo cho ngày thứ 7.
