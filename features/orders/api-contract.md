# Take an order & send KOTs — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-11, re-checked 2026-11-24 (API commit d54d6c8; `KotService` changed 2026-11-16 / 17) and 2026-12-04 (API commit `41dd0f7`: ORD-D1, ORD-D4, ORD-D5 and the server part of ORD-D3 fixed). Rows marked **Target** describe agreed fixes that are not in the code yet.

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-04) | Use case |
|---|---|---|---|---|
| `POST /api/orders/getOrderChannels` | `auth:sanctum`, `restaurant.tenant`, `role:owner,waiter` | none | owner, waiter | [01](./01-choose-channel-and-table.md) |
| `POST /api/orders/createOrder` | same | none | owner, waiter | [02](./02-send-first-kot.md) |
| `POST /api/orders/kots/{orderId}` | same | none | owner, waiter | [03](./03-add-kot.md) |
| `POST /api/orders/{orderId}` | same | none | owner, waiter | [04](./04-view-running-order.md) |

Since 2026-12-04 (ORD-D4): chefs get 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` and nothing is written; `Idempotency-Key` is honoured (below). Unexpected errors on the four endpoints → 500 `{ "status": false, "message": "Something went wrong", "data": null }` (no `error` key, no exception text). The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.`

Route order matters: `/orders/orderHistory`, `/orderHistoryLive`, `/getOrderChannels`, `/createOrder`, `/kots/{id}`, `/generateBill/{id}` and `/update-status/{id}` are matched before `/orders/{orderId}`.

**`Idempotency-Key` (ORD-D4, since 2026-12-04)** on `createOrder` and `kots/{orderId}`: kept 24 hours per user and route (and order ID for `kots`), in Laravel's cache. The same key with the same body → the first answer (status and body) again, nothing written. The same key with a different body → 422 `{ "status": false, "message": "Idempotency-Key reused with a different request", "data": null }`. No header → no protection. Only successful (2xx) answers are stored: a refused request (4xx / 500) is not, so a retry with the same key runs again. A cache lock covers the request while it runs, so a parallel retry with the same key waits for the first answer.

---

## `POST /api/orders/getOrderChannels`

| Field | Rule |
|---|---|
| `channelId` | optional string — validated but never used (the service reads `orderChannelId`) |

200 `{ "status": true, "message": "Order channels retrieved successfully", "data": [ { orderChannelId, restaurantId, channelCode, channelName, description, isActive, createdBy, isDelete, created_at, updated_at } ] }` — **active** and not deleted, so only the channels switched on in the settings (RST-D1 fixed 2026-11-16). On error: 500 `{ status: false, message: "Failed to retrieve tables" }` (sic).

## `POST /api/orders/createOrder`

Since 2026-12-04 (ORD-D1, ORD-D3, ORD-D4). The checks run in this order: field validation → channel → table / room → items → Delivery customer fields → running order (409).

| Field | Rule |
|---|---|
| `orderChannelId` | required string; an active, not-deleted channel of the restaurant → else 422 `Invalid channel` (ORD-D1 / X-D8) |
| `tableId`, `roomId` | nullable string, left out for Takeaway and Delivery. **`tableId` is required when the channel is `DINE_IN`, `roomId` when it is `ROOM_SERVICE`** → else 422 `Table is required for dine in orders` / `Room is required for room service orders` (ORD-D7, since 2026-12-09). When sent: an active, not-deleted table / room of the restaurant → else 422 `Invalid table` / `Invalid room`; one with a running order → 409 (ORD-D4) |
| `kotNote` | nullable string |
| `items` | required array, ≥ 1 |
| `items.*.menuItemId` | required string; an active, not-deleted item of the restaurant in an active, not-deleted category → else 422 `Menu item not available` (ORD-D1) |
| `items.*.menuItemName` | nullable string — ignored; the menu's name is stored |
| `items.*.quantity` | required integer ≥ 1 |
| `items.*.price` | nullable numeric ≥ 0 — validated when sent, never stored; the menu's price is stored |
| `customerName`, `customerPhone` | nullable string, ≤ 255; saved when sent, any channel; both required for the `DELIVERY` channel (by `channelCode`) (ORD-D3) |

IDs are 32 hex characters (dashes allowed); a malformed ID gives the field's 422 above.

| Situation | HTTP | Body |
|---|---|---|
| Created | 201 | `{ "status": true, "message": "Order created successfully", "data": { "orderId": "<hex>", "orderNumber": "<code>/<n>", "kotId": "<hex>", "kotNumber": <n>, "subTotal": <number> } }` |
| Validation | 422 | first error, e.g. `The items field is required.`, `The items.0.quantity field must be at least 1.`, `The items.0.price field must be at least 0.`, `The order channel id field is required.` |
| Item, channel, table or room not the restaurant's / not active / malformed (ORD-D1) | 422 | `{ "status": false, "message": "Menu item not available" \| "Invalid channel" \| "Invalid table" \| "Invalid room", "data": null }` |
| Dine In without a table / Room Service without a room (ORD-D7) | 422 | `{ "status": false, "message": "Table is required for dine in orders" \| "Room is required for room service orders", "data": null }` |
| Delivery without customer name / phone (ORD-D3) | 422 | `{ "status": false, "message": "Customer name is required for delivery orders", "data": null }` / `Customer phone is required for delivery orders` |
| Table / room already has a running order (status 0 or 1) (ORD-D4) | 409 | `{ "status": false, "message": "This table already has a running order", "data": { "orderId": "<hex>" } }` (`This room …`) |
| Any unexpected error (e.g. a total out of range for `decimal(10,2)`) | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` — nothing written (ORD-D4, X-D5). Before 2026-12-04: an `error` key with the exception text |

## `POST /api/orders/kots/{orderId}`

| Field | Rule |
|---|---|
| `{orderId}` | 32-char hex (dashes allowed); malformed → 404 `Order not found` |
| `kotNote` | nullable string, optional (since 2026-12-04; before, a missing key gave 400) |
| `items…` | as in createOrder: menu name and price (ORD-D1) |

| Situation | HTTP | Body |
|---|---|---|
| Added | 201 | `{ "status": true, "message": "KOT added successfully", "data": { orderId, orderNumber, kotId, kotNumber, subTotal } }` |
| Order not in the caller's restaurant / unknown / malformed ID | 404 | `{ "status": false, "message": "Order not found", "data": null }` (X-D4, since 2026-12-04; before, 400) |
| Status ≠ 0 | 400 | `message`: `Bill already generated, cannot add items to this order` |
| Validation | 422 | as createOrder |
| Unexpected error | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` (since 2026-12-04; before, 400 with the exception text) |

## `POST /api/orders/{orderId}`

| Situation | HTTP | Body |
|---|---|---|
| Status 0 | 200 | `{ "status": true, "data": { "source": "live", orderId, orderNumber, orderStatus: 0, subTotal, taxPercent, tableName, zoneName, roomName, floorName, orderChannelName, "kots": [ { kotId, kotNumber, items: [ { menuItemId, menuItemName (current menu name), totalQuantity, price, total, taxPercent, taxAmount } ] } ] } }` |
| Order of `kots` | — | oldest first by KOT `created_at`, then KOT number (shorter first), on every channel (ORD-D6, since 2026-12-09) |
| Status ≥ 1 with a bill | 200 | `data: { source: "bill", orderId, orderNumber, orderStatus, subTotal, taxPercent, tableName, zoneName, roomName, floorName, orderChannelName, billId, billNumber, billStatus, grandTotal, items: [ { menuItemName, quantity, price, total, taxPercent, taxAmount } ] }` — the bill fields are at the top level (no `bill` object) and the discount, tax amount and round-off are not included; Bill Payment reads the full bill from `POST /api/payments/bill/{orderId}` (BILL-D4, since 2026-12-14) |
| Not found / another restaurant / malformed ID | 404 | `{ "status": false, "message": "Order not found", "data": null }` (since 2026-12-04; before, no `data` key, and a bad hex gave the PHP warning text) |
| Unexpected error | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` |

Since 2026-12-01 (commit `a002cfd`) both shapes carry `tableName` and `zoneName` (the order's table and its zone; `null` when the order has no table) and `orderChannelName` (the channel's `channelName`). Since 2026-12-04 (ORD-D5) both shapes also carry `roomName` (`rooms.roomName`) and `floorName` (`floors.floorName`), `null` when the order has no room. The app doesn't read these fields yet (it looks the table up itself).
