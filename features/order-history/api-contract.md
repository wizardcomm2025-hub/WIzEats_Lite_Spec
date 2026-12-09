# Order history — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-11, re-checked 2026-11-24 (API commit d54d6c8; history changed 2026-11-18) and 2026-12-07 (API commit `c3ad05f`: HIST-D2 server part, HIST-D3, HIST-D4 fixed). The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-07) | Use case |
|---|---|---|---|---|
| `POST /api/orders/orderHistoryLive` | `auth:sanctum`, `restaurant.tenant`, `role:owner,waiter` | none | owner, waiter | [01](./01-see-live-orders.md), [03](./03-filter-and-search.md) |
| `POST /api/orders/orderHistory` | same | none | owner, waiter | [02](./02-see-past-orders.md), [03](./03-filter-and-search.md) |

The role is compared in any letter case. Chefs → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }`. The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.`

## Request fields (both endpoints)

| Field | Rule |
|---|---|
| `startDate` | nullable date |
| `endDate` | nullable date, after or equal to `startDate` |
| `channelCode` | nullable string, must exist in `order_channels.channelCode` (since 2026-11-18; replaces `orderChannelId`) |
| `page` | nullable integer ≥ 1 |
| `perPage` | nullable integer 1–100 |
| `search` | nullable string ≤ 255 |
| `paymentType` | nullable, `CASH` or `UPI` |

Validation failure: 422 `{ "status": false, "message": "<first error>", "errors": { … } }`, e.g. `The selected channel code is invalid.` A field not in the rules (e.g. the old `orderChannelId`) is ignored.

## `POST /api/orders/orderHistoryLive`

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Live order history retrieved successfully", "data": [ <history row> ], "pagination": { currentPage, perPage, total, lastPage, from, to } }` — same row and paging as History (HIST-D5); newest first |
| Error | 500 | `{ "status": false, "message": "Failed to retrieve live order history", "data": null, "pagination": null }` |

Filters (since 2026-12-09, HIST-D5): the same as History — `startDate` + `endDate` (IST days), `channelCode`, `search`, `paymentType`, `page`, `perPage`. Only the order set differs: `orderStatus` 0 or 1. Before this (2026-12-07 to 2026-12-09) Live ignored dates, payment mode and paging.

## `POST /api/orders/orderHistory`

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Order history retrieved successfully", "data": [ <history row> ], "pagination": { currentPage, perPage, total, lastPage, from, to } }` — newest first |
| Page with no rows | 200 | same, `data: []`, `pagination: { currentPage, perPage, total, lastPage, from: 0, to: 0 }` (`lastPage` 0 when `total` is 0) |
| Error | 500 | `{ "status": false, "message": "Failed to retrieve order history", "data": null, "pagination": null }` |
