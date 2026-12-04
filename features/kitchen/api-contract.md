# Kitchen (chef) — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-11, re-checked 2026-11-24 (API commit d54d6c8 — no change) and 2026-12-04 (API commit `f55c63a`: the server parts of KITCH-D1 to KITCH-D3 fixed). The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-04) | Use case |
|---|---|---|---|---|
| `POST /api/chef/pending-kots` | `auth:sanctum`, `restaurant.tenant`, `role:chef` | none | chef | [01](./01-see-kots-by-stage.md) |
| `POST /api/chef/update-status/{kotId}` | same | none | chef | [02](./02-move-kot-through-stages.md) |
| `POST /api/chef/dashboard` | same | none | chef | [03](./03-chef-dashboard.md) |

The role is compared in any letter case (the app saves `Chef`). Others → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` (since 2026-12-04, KITCH-D2). The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.` A path that isn't valid UTF-8 (e.g. raw bytes percent-encoded) is refused by Laravel's `ValidatePathEncoding` before routing: 400 `{ "message": "Malformed URL." }`.

Validation failures (both `pending-kots` and `update-status` use `updateKOTStatusRequest`): 422 `{ "status": false, "message": "<first error>", "errors": { … } }` — `The status field is required.`, `The status field must be an integer.`, `The selected status is invalid.` (outside 0–4, since 2026-12-04). Unexpected errors on all three endpoints → 500 `{ "status": false, "message": "Something went wrong", "data": null }` — no `error` key (since 2026-12-04; before, `An error occurred while …` with the exception text in `error`).

---

## `POST /api/chef/pending-kots`

| Field | Rule |
|---|---|
| `status` | required integer, 0–4 (the stage to list) |

| Situation | HTTP | Body |
|---|---|---|
| No KOT of the restaurant in that stage | 200 | `{ "status": true, "message": "No pending KOTs found", "data": [] }` |
| KOTs found | 200 | `{ "status": true, "message": "Pending KOTs fetched successfully", "data": [ { kotId: "<hex>", kotNumber, orderNumber, kotNote, status: "<label>", tableName, zoneName, roomName, floorName, created_at, items: [ { menuItemName, quantity } ] } ] }` — newest first; no binary IDs (since 2026-12-04; before, any non-empty list answered 500 `Malformed UTF-8 characters`) |

The message says "pending" for every stage.

## `POST /api/chef/update-status/{kotId}`

| Field | Rule |
|---|---|
| `{kotId}` (path) | 32 hex, dashes allowed; a KOT of the caller's restaurant (through `order_items`), locked `FOR UPDATE` |
| `status` | required integer, 0–4, and an allowed change |

| Situation | HTTP | Body / effect |
|---|---|---|
| Allowed change | 200 | `{ "status": true, "message": "KOT status updated successfully", "data": { "kotStatus": "<label>" } }` |
| Unknown / other restaurant's / malformed `kotId` | 404 | `{ "status": false, "message": "KOT not found", "data": null }`; nothing written |
| Status outside 0–4 | 422 | `The selected status is invalid.`; nothing written |
| Change not in Pending→Preparing (0→1), Pending→Rejected (0→2), Preparing→Completed (1→3), Completed→Ready (3→4) — also the current status again | 409 | `{ "status": false, "message": "Invalid status change", "data": null }`; nothing written |

**Effect of an allowed change:** `status`, `updated_at`; the new stage's time (`preparing_at`, `rejected_at` or `completed_at` — Ready has none) set to now, earlier times kept; `chefId` = the caller on Pending→Preparing and Pending→Rejected only. Before 2026-12-04 the path text was used as is (a hex ID never matched, yet the answer was 200), any value was written, all three times were rewritten and `chefId` was set on every change.

## `POST /api/chef/dashboard`

No body (ignored).

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Chef KOT stats fetched successfully", "data": { "total_received": <int>, "total_accepted": <int>, "total_rejected": <int> } }` |
| Error | 500 | `{ "status": false, "message": "Something went wrong", "data": null }` |

Counts: the restaurant's KOTs created today (since 2026-12-04; before, by `chefId`) — see [data-model.md](./data-model.md#dashboard-counts).
