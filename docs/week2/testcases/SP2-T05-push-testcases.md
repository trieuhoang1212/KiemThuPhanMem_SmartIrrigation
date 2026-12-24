# SP2-T05 - Push Notifications Testcases

Collection: [SP2-T05-push.postman_collection.json](../../../postman/collections/SP2-T05-push.postman_collection.json)

Set `baseUrl` and `deviceId` before running the collection. A real Expo push token is required for registration and platform-validation requests. `POST .../notifications/test` sends a real notification whenever the device has registered tokens; run the success case only when that side effect is intended.

| Testcase Key | Endpoint / scenario | Expected result | Execution |
| --- | --- | --- | --- |
| TC-SP2-T05-01 | `GET /api/devices/:deviceId/push-tokens` | `200`; response has `deviceId`, numeric `count`, and `platforms` array | Pending |
| TC-SP2-T05-02 | `POST /api/devices/:deviceId/push-tokens` with a valid Expo token and `android` platform | `201`; response includes token, platform, and count | Pending |
| TC-SP2-T05-02A | Register with an invalid Expo token | `400`; token validation error | Pending |
| TC-SP2-T05-02B | Register with an unsupported platform (`web`) and a valid Expo token | `400`; `platform must be ios or android` | Pending |
| TC-SP2-T05-03 | `DELETE /api/devices/:deviceId/push-tokens?token=...` for a registered token | `200`; `removed` is `true` | Pending |
| TC-SP2-T05-03A | Delete without a query or body token | `400`; `token is required` | Pending |
| TC-SP2-T05-04 | `POST /api/devices/:deviceId/notifications/test` when no token is registered | `409`; `No push tokens registered` | Pending |
| TC-SP2-T05-04A | Send the notification when at least one token is registered | `200`; response reports `targeted`, `sent`, and `invalid` | Pending |

Execution is pending until the backend is running and the requests are exercised in Postman. Do not report a passing result from the expected response alone.
