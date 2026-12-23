# Daily Meeting Log - Sprint 2 (Week 2)

Mỗi thành viên cập nhật ngắn gọn 3 ý hằng ngày:
1. **Hôm qua làm gì?** *(ghi rõ `Task ID`)*
2. **Hôm nay làm gì?** *(ghi rõ `Task ID`)*
3. **Vướng mắc (Blocker)?**

---

## Ngày 2026-12-21
- **Nguyễn Hoàng Triều (Leader - `SP2-T01`):**
  - Hôm qua: Tổng kết Sprint 1 (`SP1-T01`), họp chốt hạn chế cần đọc sâu code Backend.
  - Hôm nay: Chia đều 22 endpoint cho cả 5 thành viên (`SP2-T01` → `SP2-T05`), tạo branch `feat/SP2-T01-postman-health-config` làm cụm Health & Garden Config.
  - Vướng mắc: Không.
- **Nguyễn Trọng Đăng (`SP2-T02`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T02-postman-soil-advice`, đọc `config.ts` và add 5 endpoint Soil/Rain/Advice vào Postman.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Quốc Huy (`SP2-T03`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T03-postman-zones`, đọc `zones.ts` và add 3 endpoint Zone & Photo vào Postman.
  - Vướng mắc: Không.
- **Nguyễn Minh Chung (`SP2-T04`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T04-postman-telemetry-cmd`, đọc `telemetry.ts` & `commands.ts`, add 6 endpoint Telemetry & Commands vào Postman.
  - Vướng mắc: *(cập nhật nếu có)*
- **Nguyễn Lê Gia Bảo (`SP2-T05`):**
  - Hôm qua: Hoàn thành chạy project Tuần 1.
  - Hôm nay: Tạo branch `feat/SP2-T05-postman-push`, đọc `push.ts` và add 4 endpoint Push Notifications vào Postman.
  - Vướng mắc: *(cập nhật nếu có)*

## Ngày 2026-12-23
- **Nguyễn Quốc Huy (`SP2-T03`):**
  - Hôm qua: Đọc sâu code `zones.ts`, `domain.ts`, `uploads.ts`, `zone-settings-repository.ts`, `zone-profile-repository.ts` (`SP2-T03`).
  - Hôm nay: Hoàn thành Postman collection `SP2-T03-zones.postman_collection.json`, thực thi 24/24 testcase Pass (49/49 assertions) cho 3 endpoint Quản lý Zone & Ảnh, khôi phục nguyên trạng `T001`, cập nhật `week2-tasks.md` và commit trên nhánh `feat/SP2-T03-postman-zones` (`SP2-T03`).
  - Vướng mắc: Không (lưu ý `zoneId` hợp lệ trong code là `T001`..`T006` thay vì `zone-1`).
