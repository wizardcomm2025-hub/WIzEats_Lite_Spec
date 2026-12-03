# Floors & rooms — data model

Sources: `db_script/pos_stage.sql` (re-checked 2026-12-03: no ROOM table changed), `app/Services/Room/RoomService.php`, `app/Models/Room.php`, `RoomFloor.php`. ROOM adds no tables or columns.

## `floors`

| Column | Type | Notes |
|---|---|---|
| `floorId` | binary(16) PK | new GUID on create |
| `restaurantId` | binary(16) null | the caller's restaurant |
| `floorName` | varchar(255) NOT NULL | unique per restaurant among non-deleted floors, any case, trimmed (ROOM-D3, since 2026-12-03; no lock against a parallel create) |
| `isActive` | tinyint NOT NULL, 1 | |
| `createdBy` | varchar null | the caller's role on create |
| `isDelete` | tinyint NOT NULL, 0 | |

## `rooms`

| Column | Type | Notes |
|---|---|---|
| `roomId` | binary(16) PK | new GUID on create |
| `restaurantId` | binary(16) null | |
| `floorId` | binary(16) null | converted from hex on create since 2026-11-16 (ROOM-D1). Checked against the caller's non-deleted floors (422 `Invalid floor`, ROOM-D3) and converted on update too, so a room can be moved (ROOM-D4) — both since 2026-12-03 |
| `roomName` | varchar(255) NOT NULL | unique per floor among non-deleted rooms, any case, trimmed (ROOM-D3, since 2026-12-03) |
| `capacity` | int NOT NULL | 1 to 2147483647 (since 2026-12-03) |
| `isActive` | tinyint NOT NULL, 1 | follows the floor when the floor is switched through the API |
| `status` | tinyint NOT NULL, 0 | 0 free · 1 occupied · 2 ordered — set by the Room Service order screen through `roomSave`, and by ORD / BILL |
| `version`, `createdBy` | | not set by ROOM |
| `isDelete` | tinyint NOT NULL, 0 | |

## Reads

| Reader | Returns |
|---|---|
| `getFloorDetails` | restaurant's floors, not deleted (active and inactive), plus `roomCount` = all room rows of the floor |
| `getRoomsDetails` | restaurant's rooms, not deleted, **active only** (inactive too with `includeInactive`, owner only — ROOM-D5, since 2026-12-03), left-joined with the highest running order per room (`orderId`; one row per room — ROOM-D4) |

## Rules

- Updates find the floor / room by hex ID within the caller's restaurant (since 2026-11-16). A miss is 404 (ROOM-D3, since 2026-12-03).
- Switching a floor sets `rooms.isActive` for all its rooms, including deleted ones.
- Deleting a floor also sets `isDelete = 1` on its rooms, in one transaction (ROOM-D3, since 2026-12-03).
- IDs are returned as 32-character hex.
