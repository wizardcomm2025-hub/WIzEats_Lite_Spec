# Floors & rooms — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-10, re-checked 2026-11-24 (API commit d54d6c8; `RoomService` changed 2026-11-16 — ROOM-D1 fixed) and 2026-12-03 (API commit `e4aa9e2`: ROOM-D2 to ROOM-D5 fixed in the API). The app parts of ROOM-D3 and ROOM-D5, and ROOM-D6, were fixed in the app 2026-12-03.

## Endpoints

| Endpoint | Middleware | Rate limit | Used by | Roles (X-D1 / ROOM-D2, since 2026-12-03) | Use case |
|---|---|---|---|---|---|
| `POST /api/rooms/getFloorDetails` | `auth:sanctum`, `restaurant.tenant` | none | Floor / Room Management, Room Service order screen | owner, waiter | [01](./01-manage-floors.md), [02](./02-manage-rooms.md) |
| `POST /api/rooms/floorSave` | same | none | Floor Management | owner | [01](./01-manage-floors.md) |
| `POST /api/rooms/getRoomsDetails` | same | none | Room Management, Room Service order screen | owner, waiter (`includeInactive` owner only) | [02](./02-manage-rooms.md) |
| `POST /api/rooms/roomSave` | same | none | Room Management; Room Service order screen (`{ roomId, status }`) | owner any field; waiter only `{ roomId, status }` | [02](./02-manage-rooms.md) |

Roles as above (since 2026-12-03, ROOM-D2 / X-D1); otherwise 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }`. The Room Service setting stays unchecked. Common failures:

| Situation | HTTP | Body |
|---|---|---|
| No token or an invalid token | 401 | `{ "message": "Unauthenticated." }` |
| User has no `restaurantId` | 403 | `Restaurant context missing` |
| `GET` | 405 | Method Not Allowed |
| Validation | 422 | `{ "status": false, "message": "<first error>", "errors": {…} }` |

Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.`

---

## `POST /api/rooms/getFloorDetails`

| Field | Rule |
|---|---|
| `floorId` | optional; 32-char hex (dashes allowed) → that floor (ROOM-D4, since 2026-12-03); other values → 422 `Validation error` |

200 `{ "status": true, "message": "Room floors retrieved successfully", "data": [ { floorId, restaurantId, floorName, isActive, createdBy, isDelete, created_at, updated_at, roomCount } ] }` — not deleted, active and inactive. `roomCount` counts every room row of the floor.

## `POST /api/rooms/floorSave`

| Field | Create (no `floorId`) | Update (`floorId` filled) |
|---|---|---|
| `floorId` | — | string — 32-char hex, dashes and upper case allowed |
| `floorName` | required string, `max:255`, unique per restaurant among non-deleted floors (any case, trimmed) | sometimes, string (same rules) |
| `isActive` | optional boolean (default true) | optional boolean — also sets `isActive` on **all** the floor's rooms |
| `isDelete` | optional boolean (default false) | optional boolean — `true` also deletes the floor's rooms (since 2026-12-03) |

| Situation | HTTP | Body |
|---|---|---|
| Created | 200 | `{ "status": true, "message": "floor created successfully", "data": { …floor, createdBy: "<caller role>" } }` |
| Updated (since 2026-11-16) | 200 | `{ "status": true, "message": "floor updated successfully", "data": { …floor } }` |
| Unknown / other restaurant's / malformed `floorId`; a name over 255 characters | 500 | `{ "status": false, "message": "Failed to save floor", "data": null }` |
| unknown / deleted / other restaurant's / malformed `floorId` | 404 | `{ "status": false, "message": "Floor not found", "data": null }` |
| name over 255 | 422 | `The floor name field must not be greater than 255 characters.` |
| name used by another non-deleted floor (any case) | 422 | `{ "status": false, "message": "Floor name already exists.", "data": null }` |
| Validation | 422 | `The floor name field is required.` · `The floor name field must be a string.` · `The is active field must be true or false.` |

## `POST /api/rooms/getRoomsDetails`

| Field | Rule |
|---|---|
| `floorId` | optional; 32-char hex, dashes allowed; returns that floor's rooms (works since 2026-11-16). Malformed → 422 `Validation error` (since 2026-12-03) |
| `roomId` | optional; 32-char hex (dashes allowed) → that room (ROOM-D4, since 2026-12-03); other values → 422 `Validation error` |
| `includeInactive` | optional boolean, owner only (ROOM-D5, since 2026-12-03); `true` also returns inactive, non-deleted rooms |

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Rooms retrieved successfully", "data": [ { roomId, restaurantId, floorId, roomName, capacity, isActive, status, version, createdBy, isDelete, created_at, updated_at, orderId, status_key, status_color } ] }` — active, non-deleted rooms (with `includeInactive: true`, inactive ones too); one row per room, `orderId` = the highest running order (ROOM-D4, since 2026-12-03) |
| `roomId` | 200 | that room (or `[]`) |
| `includeInactive: true` from a waiter | 403 | permission body |

## `POST /api/rooms/roomSave`

| Field | Create (no `roomId`) | Update (`roomId` filled) |
|---|---|---|
| `roomId` | — | string — 32-char hex, dashes allowed |
| `roomName` | required string, `max:255`, unique per floor among non-deleted rooms (any case, trimmed) | sometimes, string (same rules) |
| `floorId` | required string — converted from hex; an own non-deleted floor, else 422 `Invalid floor` (ROOM-D3, since 2026-12-03) | sometimes, string — converted and checked, so a room can be moved (ROOM-D4, since 2026-12-03) |
| `capacity` | required integer, 1 to 2147483647 | sometimes, integer (same) |
| `isActive`, `isDelete` | optional boolean | optional boolean |
| `status` | optional, integer in 0, 1, 2 (strings `"0"`–`"2"` accepted) | same — the Room Service order screen sends `"1"` / `"0"` |

| Situation | HTTP | Body |
|---|---|---|
| Created | 200 | `{ "status": true, "message": "room created successfully", "data": { …room } }` |
| Updated (since 2026-11-16) | 200 | `{ "status": true, "message": "room updated successfully", "data": { …room } }` |
| Create with a `floorId` that is not a non-deleted floor of the caller's restaurant (valid hex of no own floor, another restaurant's, deleted, `abcd`, malformed) | 422 | `{ "status": false, "message": "Invalid floor", "data": null }` (ROOM-D3, since 2026-12-03; before, an orphan room or a 500) |
| Update of an unknown, deleted, other restaurant's or malformed `roomId` | 404 | `{ "status": false, "message": "Room not found", "data": null }` (a name over 255 or a capacity out of range: 422) |
| room name already on that floor (any case) | 422 | `{ "status": false, "message": "Room name already exists.", "data": null }` |
| `capacity` < 1 | 422 | `The capacity field must be at least 1.` |
| waiter sends any field besides `roomId`, `status` | 403 | permission body |
| Validation | 422 | `The room name field is required.` · `The floor id field is required.` · `The capacity field is required.` · `The capacity field must be an integer.` · `The selected status is invalid.` |
