# Waiter — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-11, re-checked 2026-11-24 (API commit d54d6c8 — no change) and 2026-12-04 (API commit `f55c63a`: WAIT-D3 and the server parts of WAIT-D1 and WAIT-D2 fixed). The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-04) | Use case |
|---|---|---|---|---|
| `POST /api/waiter/ready-kots` | `auth:sanctum`, `restaurant.tenant`, `role:waiter` | none | waiter | [01](./01-see-ready-orders.md), [02](./02-mark-kot-delivered.md) (Delivered tab) |
| `POST /api/waiter/updatePickedUpStatus/{kotId}` | same | none | waiter | [02](./02-mark-kot-delivered.md) |
| `POST /api/waiter/dashboard` | same | none | waiter | [03](./03-waiter-dashboard.md) |

The role is compared in any letter case. Others (chef, owner) → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` (since 2026-12-04, WAIT-D2). The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.` A path that isn't valid UTF-8 (raw bytes percent-encoded) is refused by Laravel's `ValidatePathEncoding` before routing: 400 `{ "message": "Malformed URL." }`.

---

## `POST /api/waiter/ready-kots`

| Field | Rule |
|---|---|
| `pickedUp` | optional boolean (`ReadyKotsRequest`, since 2026-12-04); `true` lists today's picked-up KOTs instead. Not a boolean → 422 `{ "status": false, "message": "<first error>", "errors": { … } }` |

| Situation | HTTP | Body |
|---|---|---|
| No ready, un-picked KOT in the restaurant | 200 | `{ "status": true, "message": "No ready KOTs found", "data": [] }` |
| KOTs found | 200 | `{ "status": true, "message": "Pending KOTs fetched successfully", "data": [ { kotId: "<hex>", kotNumber, orderNumber, kotNote, status: 4, tableName, zoneName, roomName, floorName, created_at, isPickedUp: 0, items: [ { menuItemName, quantity } ] } ] }` — newest first, no binary IDs (since 2026-12-04; before, any non-empty list answered 500 `Malformed UTF-8 characters`) |
| `{ "pickedUp": true }` | 200 | `{ "status": true, "message": "Picked up KOTs fetched successfully", "data": [ …same shape, isPickedUp: 1, pickedUp_at ] }` — the restaurant's KOTs picked up today (by `pickedUp_at`, server date), newest pick-up first; none → `message: "No picked up KOTs found"`, `data: []` |
| Unexpected error | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` — no `error` key |

## `POST /api/waiter/updatePickedUpStatus/{kotId}`

| Field | Rule |
|---|---|
| `{kotId}` (path) | 32 hex, dashes allowed; a KOT of the caller's restaurant (through `order_items`), locked `FOR UPDATE`. The body is ignored |

| Situation | HTTP | Body |
|---|---|---|
| Picked up | 200 | `{ "status": true, "message": "KOT picked up status updated successfully", "data": { "kotId": "<hex>", "kotNumber": <n>, "pickedUp_at": "<time>" } }` — this KOT only; only `isPickedUp` = 1 and `pickedUp_at` = now written (`status` stays 4) |
| Unknown / other restaurant's / malformed `kotId` | 404 | `{ "status": false, "message": "KOT not found", "data": null }` |
| KOT not in Ready | 409 | `{ "status": false, "message": "KOT is not ready for pickup", "data": null }` |
| Already picked up | 409 | `{ "status": false, "message": "KOT already picked up", "data": null }` |
| Unexpected error | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` |

Before 2026-12-04 (WAIT-D1, WAIT-D2): the path text was used as is — a hex ID never matched, raw bytes matched any restaurant's KOT in any stage, again and again — and the reply listed every restaurant's picked-up KOTs (500 when there was one).

## `POST /api/waiter/dashboard`

No body (ignored).

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Dashboard data fetched successfully", "data": { "totalOrders": <int>, "totalRevenue": <0 or decimal string>, "averageOrderValue": <number>, "tableTurnoverRate": <number>, "topSellingItems": [ { "menuItemName", "quantity" (string), "revenue" (decimal string) } ] } }` |
| Error | 500 | `{ "status": false, "message": "Failed to fetch dashboard data", "data": null }` — no `error` key (kept as the contract's text, decided 2026-12-04) |

Counts as in [data-model.md](./data-model.md#dashboard-sources) — over today's orders since 2026-12-04 (WAIT-D3; before, `totalOrders` and `totalRevenue` were all-time).
