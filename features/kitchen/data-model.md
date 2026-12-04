# Kitchen (chef) — data model

Sources:

- `db_script/pos_stage.sql` (`kots`; re-checked 2026-11-24: unchanged)
- `app/Services/Staff/StaffService.php` (`getPendingKots`, `updateKOTStatus`, `getChefKotStats`)

## `kots` (columns KITCH reads or writes)

| Column | Type | KITCH |
|---|---|---|
| `kotId` | `binary(16)` | lookup key; sent in lists as hex (since 2026-12-04; before, raw bytes — KITCH-D1) |
| `kotNumber` | varchar | in the list since 2026-12-04; the app's card still shows `kotId` (target: the number — KITCH-D1, app) |
| `kotNote` | varchar | shown on the card |
| `chefId` | `binary(16)` | set to the caller on accept / reject only (since 2026-12-04; before, on every change) |
| `status` | `tinyint(1)`, default 0 | 0 Pending, 1 Preparing, 2 Rejected, 3 Completed, 4 Ready; 0–4 along the allowed path only (since 2026-12-04, KITCH-D2; before, any −128…127) |
| `preparing_at` | timestamp | set on → 1 and kept (since 2026-12-04; before, NULL on any other change) |
| `rejected_at` | timestamp | set on → 2 and kept (since 2026-12-04) |
| `completed_at` | timestamp | set on → 3 and kept (since 2026-12-04) |
| `isPickedUp`, `pickedUp_at` | — | WAIT |
| `created_at` | timestamp | list order (newest first); dashboard "today" |
| `updated_at` | timestamp | now on every status change |

There is no "ready at" time. Moving to Ready (4) keeps the earlier stage times (since 2026-12-04; before, it cleared all three).

## Restaurant scope

`kots` has no `restaurantId`. The list reaches the restaurant through `order_items.restaurantId` (inner-join behaviour, because of the `WHERE`). Since 2026-12-04 the status update and the dashboard scope through `order_items` the same way (KITCH-D2, KITCH-D3; before, no restaurant filter).

## List row shape (per KOT)

`kotId` (hex), `kotNumber`, `orderNumber`, `kotNote`, `status` (label), `tableName`, `zoneName`, `roomName`, `floorName`, `created_at`, `items: [ { menuItemName, quantity } ]`; no raw IDs (since 2026-12-04; before, raw `kotId`, `tableId`, `roomId`, which broke the JSON). One item entry per `order_items` row, so the same dish sent twice appears twice. Place names are filled for app orders with a table or room since the ORD-D2 fix; Takeaway and Delivery KOTs have none (`N/A`).

## Dashboard counts

Since 2026-12-04: over the restaurant's KOTs created today (`DISTINCT kotId` through `order_items`): `total_received` = all; `total_accepted` = status 1, 3 or 4; `total_rejected` = status 2.
Before (KITCH-D3): `SELECT COUNT(*), SUM(status = 1), SUM(status = 2) FROM kots WHERE chefId = <caller> AND DATE(created_at) = today`.
