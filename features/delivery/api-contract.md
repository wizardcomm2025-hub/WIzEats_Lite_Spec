# Delivery board — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-11, re-checked 2026-11-24 (API commit d54d6c8 — no change) and 2026-12-04 (API commit `f55c63a`: DLV-D1, DLV-D2 and the server part of DLV-D3 fixed). The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-04) | Use case |
|---|---|---|---|---|
| `POST /api/orders/channel/{orderChannelId}` | `auth:sanctum`, `restaurant.tenant`, `role:owner,waiter` | none | owner, waiter | [01](./01-open-delivery-board.md) |
| `POST /api/orders/update-status/{kotId}` | same | none | owner, waiter | [02](./02-move-delivery-order.md) |

Chefs → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` (since 2026-12-04). The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.`

---

## `POST /api/orders/channel/{orderChannelId}`

| Field | Rule |
|---|---|
| `{orderChannelId}` (path) | 32 hex, dashes allowed; must be the caller's restaurant's `DELIVERY` channel (not deleted) |

| Situation | HTTP | Body |
|---|---|---|
| Listed | 200 | `{ "status": true, "message": "Delivery orders retrieved successfully", "data": [ { orderId: "<hex>", orderNumber, orderChannelId: "<hex>", customerName, customerPhone, customerAddress, grandTotal, kotId: "<hex>", kotStatus, kotNumber, items: [ { menuItemName, quantity } ] } ] }` — one row per order (its first KOT's stage), newest first by `created_at`; orders whose KOT is Completed (3) left out |
| Another restaurant's channel, not the `DELIVERY` channel, or a malformed path (`3`, `NaN`, `' OR 1=1 --`) | 404 | `{ "status": false, "message": "Channel not found", "data": null }` |
| Unexpected error | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` |

Before 2026-12-04 (DLV-D1): the query filtered on the missing column `orders.orderChannel`, so a valid hex path answered 200 `{ "status": true, "data": { "status": false, "message": "Failed to retrieve delivery orders", "code": 500 } }` (an empty board), and a malformed path 404 with the `hex2bin()` text.

## `POST /api/orders/update-status/{kotId}`

| Field | Rule |
|---|---|
| `{kotId}` (path) | 32 hex, dashes allowed; a KOT of the caller's restaurant on a Delivery-channel order (found through `order_items` → `orders` → `order_channels`, locked `FOR UPDATE`) |
| `status` | required integer, 0–4, and an allowed change |

| Situation | HTTP | Body |
|---|---|---|
| Updated | 200 | `{ "status": true, "message": "KOT status updated successfully", "data": { "kotId": "<hex>", "status": <int> } }` — only `status` and `updated_at` written; then the WhatsApp text for 1 / 3 / 4 to the order's `customerPhone` (DLV-D3) |
| `status` missing / not an integer | 422 | `{ "status": false, "message": "Validation error", "errors": { "status": [ … ] } }` |
| `status` outside 0–4 | 422 | `{ "status": false, "message": "The selected status is invalid.", "errors": { "status": [ … ] } }` |
| Unknown / other restaurant's / non-delivery / malformed `kotId` (`0`, `NaN`, 32 zeros, `1 OR 1=1`) | 404 | `{ "status": false, "message": "KOT not found", "data": null }` |
| Change not in Pending→Accepted (0→1), Pending→Rejected (0→2), Accepted→Out for Delivery (1→4), Out for Delivery→Completed (4→3) | 409 | `{ "status": false, "message": "Invalid status change", "data": null }`; nothing written |
| Unexpected error | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` — never SQL or exception text, even with `APP_DEBUG=true` |

Before 2026-12-04 (DLV-D2): the path was cast with `(int)`, so it matched no KOT (400 `KOT not found`) or any restaurant's KOT, and errors answered 400 with the SQL text (or 500 `Server Error`).
