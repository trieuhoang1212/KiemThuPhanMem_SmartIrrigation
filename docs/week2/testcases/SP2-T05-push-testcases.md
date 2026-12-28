# SP2-T05 - Push Notifications Testcases

Collection: [SP2-T05-push.postman_collection.json](../../../postman/collections/SP2-T05-push.postman_collection.json)

| Testcase Key | Endpoint / scenario | Expected result | Execution |
| --- | --- | --- | --- |
| TC-SP2-T05-01 | `GET /api/devices/:deviceId/push-tokens` | `200`; response has `deviceId`, numeric `count`, and `platforms` array | Pass (2026-12-28) |
| TC-SP2-T05-02 | `POST /api/devices/:deviceId/push-tokens` with a valid Expo token and `android` platform | `201`; response includes token, platform, and count | Pass (2026-12-28) |
| TC-SP2-T05-02A | Register with an invalid Expo token | `400`; token validation error | Pass (2026-12-28) |
| TC-SP2-T05-02B | Register with an unsupported platform (`web`) and a valid Expo token | `400`; `platform must be ios or android` | Pass (2026-12-28) |
| TC-SP2-T05-03 | `DELETE /api/devices/:deviceId/push-tokens?token=...` for a registered token | `200`; `removed` is `true` | Pass (2026-12-28) |
| TC-SP2-T05-03A | Delete without a query or body token | `400`; `token is required` | Pass (2026-12-28) |
| TC-SP2-T05-04 | `POST /api/devices/:deviceId/notifications/test` when no token is registered | `409`; `No push tokens registered` | Pass (2026-12-28) |
| TC-SP2-T05-04A | Send the notification when at least one token is registered | `200`; response reports `targeted`, `sent`, and `invalid` | Pass (2026-12-28) |

Executed on 2026-12-28 against local backend (`http://localhost:3001`).