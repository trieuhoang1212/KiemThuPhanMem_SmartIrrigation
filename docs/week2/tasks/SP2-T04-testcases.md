# Testcases `SP2-T04` — Telemetry, Tưới & Lệnh bơm

- **Task ID:** `SP2-T04`
- **Assignee:** Nguyễn Minh Chung
- **Branch / Commit:** `feat/SP2-T04-postman-telemetry-cmd` (`9b80fee`)
- **Postman Collection:** [SP2-T04-telemetry-commands.postman_collection.json](../../../postman/collections/SP2-T04-telemetry-commands.postman_collection.json)

---

## Kết quả kiểm thử `SP2-T04` (`2026-12-22`)

| Testcase       | API / tình huống                            | Mong đợi | Thực tế | Kết quả | Ghi chú                             |
| -------------- | ------------------------------------------- | -------: | ------: | ------- | ----------------------------------- |
| TC-SP2-T04-01A | GET telemetry/latest — có telemetry         |      200 |     200 | Pass    |                                     |
| TC-SP2-T04-01B | GET telemetry/latest — device không tồn tại |      404 |     404 | Pass    | `Device not found`                  |
| TC-SP2-T04-02A | GET telemetry/history — mặc định 24 giờ     |      200 |     200 | Pass    | `samples` rỗng                      |
| TC-SP2-T04-02B | GET telemetry/history — `from=2000&to=1000` |      400 |     400 | Pass    | `from` phải nhỏ hơn `to`            |
| TC-SP2-T04-03A | GET watering                                |      200 |     200 | Pass    |                                     |
| TC-SP2-T04-04B | DELETE history — `days=0`                   |      400 |     400 | Pass    | Không xóa dữ liệu                   |
| TC-SP2-T04-05A | GET commands                                |      200 |     200 | Pass    |                                     |
| TC-SP2-T04-06B | POST commands — action không hợp lệ         |      400 |     400 | Pass    | `Invalid command or zoneId`         |
| TC-SP2-T04-06C | POST PUMP_ON — chế độ auto                  |      409 |     409 | Pass    | `Pump control requires manual mode` |

**Lưu ý cần bổ sung:** Thêm case thành công `200` cho `DELETE .../history`, `202` cho `POST .../commands` (chế độ `manual`), case lỗi cho `GET .../watering` & `GET .../commands`, và script `pm.test` trong collection.
