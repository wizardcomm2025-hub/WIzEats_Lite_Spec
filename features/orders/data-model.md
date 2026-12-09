# Take an order & send KOTs — data model

Sources:

- `db_script/pos_stage.sql` (re-checked 2026-11-24: no ORD table changed)
- `app/Services/Order/KotService.php` (`createOrderWithKot`, `addKotToOrder`, `getMergedBill` — 2026-12-01: joins `tables`, `zones` and `order_channels` for the names)
- `app/Models/Order.php`, `Kot.php`, `OrderItem.php`

## `orders` (columns ORD writes)

| Column | Value on create | Changed by ORD later |
|---|---|---|
| `orderId` | new GUID | — |
| `orderNumber` | `<restaurantCode>/<n>` (ORD-D3) | — |
| `restaurantId` | the caller's restaurant | — |
| `tableId`, `roomId` | `tableId` required on Dine In and `roomId` on Room Service (ORD-D7, since 2026-12-09); the sent table / room, checked to be the restaurant's, active and not deleted (since 2026-12-04, ORD-D1); a table / room holds at most one running order (ORD-D4) | — |
| `orderChannelId` | the posted channel, checked to be the restaurant's active channel (since 2026-12-04, ORD-D1) | — |
| `orderStatus` | 0 | — (BILL sets 1 / 2) |
| `taxPercent` | `restaurant_configs.taxPercent` or 0 | — |
| `subTotal` | Σ quantity × menu price (since 2026-12-04; before, the sent prices) | + each added KOT |
| `taxAmount`, `discount…`, `roundOff`, `grandTotal` | 0 (column defaults) | BILL |
| `customerName`, `customerPhone` | as sent, any channel; required for Delivery (since 2026-12-04, ORD-D3; before, never set) | — |
| `createdBy`, `createdByUserId` | caller's role and user ID | — |

## `kots`

`kotId` (GUID), `kotNumber` (text holding a number, ORD-D3), `kotNote`, `createdBy`, `status` 0 = pending (KITCH moves it). There is no `orderId` or `restaurantId` column: a KOT is tied to its order only through its `order_items`.

## `order_items`

| Column | Value |
|---|---|
| `orderItemId` | GUID |
| `restaurantId`, `orderId`, `kotId` | the order's |
| `menuItemId` | an active, not-deleted item of the restaurant in an active category (since 2026-12-04, ORD-D1) |
| `menuItemName` | the menu's name (since 2026-12-04; before, as sent) |
| `quantity` | int ≥ 1 |
| `price` | decimal(10,2), the menu's price (since 2026-12-04; before, as sent) |
| `total` | quantity × price |
| `taxPercent` | the order's |
| `taxAmount` | round(total × taxPercent / 100, 2) |

## Numbering (ORD-D3)

- **Order:** take today's orders of the restaurant ordered by `created_at` DESC (since 2026-11-16; before, by the random `orderId`) and keep the first. If its number is `<code>/<k>`, the new number is `<code>/<k+1>`, else `<code>/1`.
- **KOT:** take today's KOTs of the restaurant (through `order_items`) ordered by `created_at` DESC and keep the first. If its number is numeric `k`, the new number is `k+1`, else `1`.
- Since 2026-12-04 (ORD-D3) create order and add KOT first lock the restaurant row (`SELECT … FOR UPDATE`) and then compute the number, so parallel requests of one restaurant are serialised and get different numbers. There is still no unique key on either column.

## Status side effects

- `tables.status = 2` / `rooms.status = 2` with the converted ID (since 2026-11-16; before, it never matched).
- The occupy / leave of a table (status 1 / 0) goes through TBL's `tableSave`, of a room through ROOM's `roomSave`.

## Transactions

- Create: one transaction; any failure leaves nothing.
- Add KOT: one transaction with `SELECT … FOR UPDATE` on the order.
