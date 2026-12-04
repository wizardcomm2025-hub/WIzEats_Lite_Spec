# Waiter — data model

Sources:

- `db_script/pos_stage.sql` (`kots`, `orders`, `order_items`, `tables`; re-checked 2026-11-24: unchanged)
- `app/Services/Staff/StaffService.php` (`getReadyKots`, `updateKOTPickedUpStatus`, `getDashboardData`)

## `kots` (columns WAIT reads or writes)

| Column | WAIT |
|---|---|
| `kotId` (`binary(16)`) | lookup key; sent as hex (since 2026-12-04; before, raw — WAIT-D1) |
| `kotNumber` | in the lists and the pick-up reply (since 2026-12-04) |
| `status` | read: 4 = Ready. Never changed by WAIT. Pick-up only from 4 (since 2026-12-04) |
| `isPickedUp` (tinyint, default 0) | set to 1, once (since 2026-12-04) |
| `pickedUp_at` | set once, with `isPickedUp` (since 2026-12-04; before, on every call that matched — WAIT-D2) |

`kots` has no `restaurantId`. The ready list scopes through `order_items.restaurantId`; since 2026-12-04 the pick-up and its reply use the same `order_items` scope (before, none — WAIT-D2).

## Ready list row (per KOT)

`kotId` (hex), `kotNumber`, `orderNumber`, `kotNote`, `status` (number 4), `tableName`, `zoneName`, `roomName`, `floorName`, `created_at`, `isPickedUp` (0), `items: [ { menuItemName, quantity } ]`; the `pickedUp: true` list adds `pickedUp_at` (since 2026-12-04; before, raw `kotId` and no numbers). Place names are filled for app orders with a table or room since the ORD-D2 fix; Takeaway and Delivery KOTs show `Takeaway` in the app.

## Pick-up reply rows

`{ kotId, kotNumber, pickedUp_at }` of the KOT just picked up (since 2026-12-04). Before: full `kots` rows with `isPickedUp` 1, from all restaurants.

## Dashboard sources

| Value | Before 2026-12-04 (WAIT-D3) | Since 2026-12-04 |
|---|---|---|
| `totalOrders` | `COUNT(orders)` where restaurant and `createdByUserId` = caller, any date | same, `created_at` today |
| `totalRevenue` | `SUM(grandTotal)` of those with `orderStatus` 2, any date | of today's |
| `averageOrderValue` | `totalRevenue / totalOrders` | same, over today's |
| `tableTurnoverRate` | count of those with status 2 and `created_at` today ÷ `COUNT(tables)` of the restaurant (all tables, active or not) | unchanged |
| `topSellingItems` | `order_items` joined to those orders, status 2, created today; `SUM(quantity)`, `SUM(total)`; top 10 | unchanged |
