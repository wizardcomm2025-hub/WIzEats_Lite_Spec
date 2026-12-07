# Public QR ordering — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-12, re-checked 2026-11-24 (API commit d54d6c8 — no change) and 2026-12-07 (API commit `c3ad05f`: PUB-D1 to PUB-D3 fixed). The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

| Endpoint | Middleware | Rate limit (per IP, since 2026-12-07) | Use case |
|---|---|---|---|
| `POST /api/public/menu` | `throttle:publicMenu` (`api` group only, no auth) | 60 / min → 429 `{ "message": "Too Many Attempts." }` with `Retry-After` | [01](./01-load-public-menu.md) |
| `POST /api/public/order` | `throttle:publicOrder` | 10 / min | [02](./02-place-public-order.md) (no `orderId`), [03](./03-add-to-public-order.md) (with `orderId`) |

No token is needed or read. `GET` → 405. A validation failure on either endpoint → 422 `{ "status": false, "message": "<first error>", "errors": { … } }`. No reply carries an `error` key, SQL, a file path or the customer's data; each failure is logged once to the Google Sheet log (PUB-D3).

---

## `POST /api/public/menu`

| Field | Rule |
|---|---|
| `restaurantId` | required, string; a 32-char hex ID (any case, dashes allowed) |
| `tableId`, `roomId` | nullable, string; ignored |

| Situation | HTTP | Body |
|---|---|---|
| Approved, active restaurant | 200 | `{ "status": true, "message": "Menu items retrieved successfully", "data": { "restaurantName", "restaurantConfig": { "taxPercent" }, "orderChannel": "<active channel codes, comma-separated>", "items": [ { menuItemId, categoryId, name, description, price, isVeg, imageUrl, itemCategoryName, itemCategoryDescription } ] } }` — only active, not-deleted items in active, not-deleted categories; IDs hex |
| Unknown or malformed ID, restaurant not approved (`isApproved` ≠ 1) or switched off (`status` 0) | 404 | `{ "status": false, "message": "Restaurant not found", "data": null }` |
| Exception | 500 | `{ "status": false, "message": "Failed to retrieve public menu items", "data": null }` |

## `POST /api/public/order`

| Field | Rule |
|---|---|
| `orderId` | nullable string. Missing, `""` or `null` → create; otherwise add. Not a string → 422 `The order id field must be a string.`; not 32 hex characters (dashes allowed) → 422 `The order id field must be 32 hexadecimal characters.` |
| `restaurantId` | required, string; an approved, active restaurant → else 404 `Restaurant not found` |
| `channelCode` | required on create (`The channel code field is required.`); an active channel of the restaurant → else 422 `Invalid channel`. Ignored on add |
| `tableId` | nullable string (the key may be left out); required for `DINE_IN`: an active table of the restaurant → else 422 `Invalid table` |
| `roomId` | nullable string; required for `ROOM_SERVICE`: an active room of the restaurant → else 422 `Invalid room` |
| `kotNote` | nullable string (the key may be left out) |
| `items` | required array ≥ 1; `items.*.menuItemId` required string (`The items.0.menu item id field is required.`), an active item of the restaurant in an active category → else 422 `Menu item not available`; `quantity` integer ≥ 1; `menuItemName` / `price` optional and ignored (taken from the menu) |
| `customerName`, `customerAddress` | nullable string ≤ 255; required for `DELIVERY` (`Customer name is required for delivery orders` / `Customer address is required for delivery orders`) |
| `customerPhone` | nullable string, `^[6-9][0-9]{9}$` (`The customer phone field format is invalid.`); required for `DELIVERY` (`Customer phone is required for delivery orders`) |
| `orderChannelId`, `paymentStatus`, any other field | ignored |
| header `Idempotency-Key` | honoured like ORD-D4: the same key and body return the first answer, nothing new written; the same key with a different body → 422 `Idempotency-Key reused with a different request`. Keys are scoped by the caller's IP and the restaurant |

Validation runs before any lookup.

| Situation | HTTP | Body |
|---|---|---|
| Created | 201 | `{ "status": true, "message": "Order created successfully", "data": { "orderId": "<hex>", "orderNumber": "<restaurantCode>/<n>", "kotId": "<hex>", "kotNumber": <n>, "subTotal": <number> } }` |
| KOT added | 201 | `{ "status": true, "message": "KOT added successfully", "data": { orderId, orderNumber, kotId, kotNumber, subTotal } }` |
| Add: no in-progress public order (`createdBy` `customer`) of the restaurant with that ID | 404 | `{ "status": false, "message": "Order not found", "data": null }` |
| Add: order billed or paid | 409 | `{ "status": false, "message": "Bill already generated, cannot add items to this order", "data": null }` (staff get 400 from ORD) |
| Create: table / room has a running order | 409 | `{ "status": false, "message": "This table already has a running order", "data": null }` (`This room …`) — no `orderId` given out |
| Business checks above | 422 / 404 | as listed |
| Over the limit | 429 | `{ "message": "Too Many Attempts." }` |
| Unexpected | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` |
