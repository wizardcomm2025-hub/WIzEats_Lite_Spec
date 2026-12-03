# 02 — Manage rooms — developer cases

Use case: [02-manage-rooms.md](../02-manage-rooms.md). Contract: [api-contract.md](../api-contract.md#post-apiroomsroomsave). Fixtures: [README.md](./README.md#fixtures).

JSON with OWN-A's bearer token unless stated. "Failed" = 500 `{ status: false, message: "Failed to save room", data: null }`. No case is tagged any more (ROOM-D2 to ROOM-D5 fixed in the API 2026-12-03).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| ROOM-02-D01 | — (happy path) | `getRoomsDetails` `{}` | 200 `Rooms retrieved successfully`; rooms `101`, `102` only (`103` inactive is absent); `101` has RUN-R's `orderId`; `status_key` / `status_color` per status | — |
| ROOM-02-D02 | — (happy path; ROOM-D1 fixed) | `getRoomsDetails` `{ "floorId": "<FLOOR-G hex>" }` (what the app sends); then `{ "floorId": "<FLOOR-1 hex>" }` | 200 `101`, `102`; then `data: []` | — |
| ROOM-02-D03 | Input validation / Injection | `getRoomsDetails` (a) `{ "roomId": "<101 hex>" }` (b) `{ "roomId": "' OR 1=1 --" }` (c) `{ "floorId": "xyz" }` | (a) 200, [101] (b)(c) 422 `Validation error` | — |
| ROOM-02-D04 | — (happy path; ROOM-D1 fixed) | `roomSave` `{ "roomName": "201", "floorId": "<FLOOR-G hex>", "capacity": 2 }`; then `getRoomsDetails` with FLOOR-G | 200 `room created successfully`; `201` listed | one row on FLOOR-G, active, status 0 |
| ROOM-02-D05 | Business-rule bypass / Injection | `roomSave` create with `floorId` = (a) `"abcd"` (b) 32 hex of no floor (c) FLOOR-B (d) `"abc"` (e) `"' OR 1=1 --"` | 422 `{ status: false, message: "Invalid floor", data: null }` for all | no row |
| ROOM-02-D06 | Business rule (ROOM-D1 fixed) | `roomSave` (a) `{ "roomId": "<102 hex>", "roomName": "102A", "capacity": 4 }` (b) `{ "roomId": "<102 hex>", "isActive": false }` (c) `{ "roomId": "<103 hex>", "isActive": true }` | 200 `room updated successfully` each | (a) name `102A`, capacity 4 (b) `102` inactive, gone from `getRoomsDetails {}` (c) `103` active and listed |
| ROOM-02-D07 | Input validation | create with (a) no `roomName` (b) no `floorId` (c) no `capacity` (d) `capacity: "two"` (e) `status: 5` | 422: (a) `The room name field is required.` (b) `The floor id field is required.` (c) `The capacity field is required.` (d) `The capacity field must be an integer.` (e) `The selected status is invalid.` | none |
| ROOM-02-D08 | Business-rule bypass | create on FLOOR-G with `capacity` (a) 0 (b) -3 | 422 `The capacity field must be at least 1.` both | none |
| ROOM-02-D09 | Input validation | create on FLOOR-G with `roomName` 256 × `a` | 422 `The room name field must not be greater than 255 characters.` | none |
| ROOM-02-D10 | Role | (a) WTR-A creates a room on FLOOR-G (b) WTR-A `{ "roomId": "<102>", "roomName": "X" }` (c) CHF-A `getRoomsDetails {}` (d) CHF-A `{ "roomId": "<102>", "status": 1 }` | 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` for all | unchanged |
| ROOM-02-D11 | Restaurant isolation | (a) `getRoomsDetails {}` (b) `roomSave` update with `roomId` = ROOM-B1 hex | (a) no REST-B room (b) 404 `{ status: false, message: "Room not found", data: null }` | ROOM-B1 unchanged |
| ROOM-02-D12 | Authentication / Account state / Super-admin / Rate limit | both endpoints: no token → 401; `GET` → 405; OWN-P → 403 `Your restaurant is not approved.`; NOREST → 403; panel cookie only → 401; 60 calls/min → no 429 | as listed | — |
| ROOM-02-D13 | Over-posting | create on FLOOR-G plus `restaurantId: "<REST-B>"`, `version: 9`, `createdBy: "x"` | 200 | row in REST-A; `version` 0; `createdBy` NULL |
| ROOM-02-D14 | Business rule | Add a second running order on `101`; `getRoomsDetails {}` | `101` appears **once**, with the higher `orderId` | — |
| ROOM-02-D15 | Error hygiene | `roomSave` while the database is unreachable | 500 `{ status: false, message: "Failed to save room", data: null }` — no `error` key, no SQL | — |
| ROOM-02-D16 | Business rule | `roomSave` `{ "roomId": "<102 hex>", "floorId": "<FLOOR-1 hex>" }`; then `getRoomsDetails` with FLOOR-1 | 200 `room updated successfully`; `102` listed under First Floor | `102` on FLOOR-1 |
| ROOM-02-D17 | Business rule | (a) create `101` on FLOOR-G (b) create ` 101 ` on FLOOR-G (c) create `101` on FLOOR-1 (d) rename `102` to `101` | (a)(b)(d) 422 `{ status: false, message: "Room name already exists.", data: null }` (c) 200 — another floor | (c) one row only |
| ROOM-02-D18 | Role (Room Service order screen) | WTR-A: `{ "roomId": "<102>", "status": "1" }`, then `"0"` | 200 both (today and target) | `102` status 1, then 0 |
| ROOM-02-D19 | Business rule / Role | (a) OWN-A `getRoomsDetails` `{ "floorId": "<FLOOR-G>", "includeInactive": true }` (b) the same without the flag (c) WTR-A with the flag | (a) `101`, `102`, `103` (`103` `isActive` false) (b) `101`, `102` (c) 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` | — |
