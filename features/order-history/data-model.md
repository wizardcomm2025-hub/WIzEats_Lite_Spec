# Order history — data model

Sources:

- `app/Services/Order/OrderService.php` (`getOrderHistory`, `getOrderHistoryLive` — changed 2026-11-18; `getOrderHistory` joins `tables` and `zones` since 2026-12-01; 2026-12-07: Live without dates, shared `applySearch()`, payments as rows, `rooms` / `floors` joined)
- `app/Services/Bill/BillService.php` (`getBillByOrderId`), `app/Services/Order/KotService.php` (`getKotsByOrderId`)

Read only. No table is written.

## Live (status 0, 1)

`orders` ⋈ `order_items` ⟕ `order_channels` (same restaurant), restaurant = caller's, optional channel (by `channelCode`) and `search`; no date filter (since 2026-12-07, HIST-D2). Sorted by `created_at` DESC. Grouped per order; orders without lines are not listed.

| Field | Source |
|---|---|
| `orderId`, `orderChannelId` | hex |
| `orderNumber`, `subTotal`, `taxAmount`, `grandTotal`, `roundOff`, `isDiscountPercent`, `discountPercent`, `discountAmount` | `orders` |
| `orderChannel` | `order_channels.channelName` |
| `orderStatus` | int |
| `paymentStatus` | `Unpaid` (always, for status 0 / 1) |
| `orderDateTime` | `CONVERT_TZ(created_at, '+00:00', '+05:30')` — IST text, as in History (since 2026-12-07) |
| `menuItems` | lines grouped by `menuItemName` + `price`: `quantity` and `taxAmount` summed, `taxPercent` of the first |

## History (status 2)

1. Count the distinct matching paid orders.
2. Take page `page` of `perPage` order IDs, `created_at` DESC.
3. Load those orders with lines and channel; then one query loads the page's COMPLETED `payments` rows (`orderId` in the page's IDs, same restaurant, by `created_at`), grouped per order in PHP, amounts formatted with 2 decimals (since 2026-12-07, HIST-D3; the old `GROUP_CONCAT` text is gone).

Each row has the Live fields plus: `tableName`, `zoneName` (since 2026-12-01; `null` without a table), `roomName` (`rooms.roomName`), `floorName` (`floors.floorName`) (since 2026-12-07, HIST-D4; `null` without a room), `orderDateTime` (`CONVERT_TZ(created_at, '+00:00', '+05:30')`), `paymentStatus` (`Paid` / `Partial` / `Unpaid` from Σ(received − change) against the grand total), `payments` `[ { paymentType, receivedAmount, changeAmount } ]` (strings), `bill` (bill object or null — [BILL](../billing/api-contract.md)), `kots` `[ { kotId, kotNumber, kotStatus, kotNote, items } ]`.

## Filters

| Filter | Live | History |
|---|---|---|
| `startDate` + `endDate` (both needed) | ignored (since 2026-12-07) | `created_at` in [start 00:00 IST, end+1 00:00 IST), as UTC |
| `channelCode` | `order_channels.channelCode` = the code, upper-cased | same |
| `paymentType` | ignored | `EXISTS` a COMPLETED payment of that type |
| `search` | as History (since 2026-12-07) | `orderNumber LIKE %s%` OR (numeric) `grandTotal = s` |
| `page`, `perPage` | ignored | default 1 / 10 |
