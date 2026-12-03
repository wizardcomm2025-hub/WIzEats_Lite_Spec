# Staff management — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-10, re-checked 2026-11-24 (API commit d54d6c8) and 2026-12-02 (API commit `54aa1d8`: STAFF-D2, D3, D6, X-D1 on the list and the server part of STAFF-D5 fixed). No rows are open (the app part of STAFF-D5 was fixed 2026-12-03).

## Endpoints

| Endpoint | Middleware | Rate limit | Used by | Use case |
|---|---|---|---|---|
| `POST /api/staff/getStaffDetails` | `auth:sanctum`, `restaurant.tenant` | none | App | [01](./01-see-staff-list.md) |
| `POST /api/staff/create` | `auth:sanctum`, `restaurant.tenant` | none | App (owner) | [02](./02-add-staff.md) |
| `POST /api/staff/update` | `auth:sanctum`, `restaurant.tenant` | none | App (owner) — works since 2026-11-17 (STAFF-D1 fixed) | [03](./03-switch-staff-on-off.md) |
| `GET /admin/user-management/{restaurantId}` (web) | `web`, `auth:admin` | none | Panel | [04](./04-edit-users-in-panel.md) |
| `POST /admin/user/update` (web) | `web` (CSRF), `auth:admin` | none | Panel | [04](./04-edit-users-in-panel.md) |

Since 2026-12-02 (STAFF-D2, STAFF-D3 / X-D1) `create` and `update` are owner only (`role:owner`, checked before validation) → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }`; `getStaffDetails` every role, but a waiter / chef gets only their own row. The common failures of the three API endpoints:

| Situation | HTTP | Body |
|---|---|---|
| No token / invalid token | 401 | `{ "message": "Unauthenticated." }` |
| User has no `restaurantId` | 403 | `Restaurant context missing` |
| `GET` instead of `POST` | 405 | Method Not Allowed |
| Validation | 422 | `{ "status": false, "message": "<first error>", "errors": { … } }` |

Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.`

---

## `POST /api/staff/getStaffDetails`

| Field | Rule |
|---|---|
| `userId` | optional, string. Must be 32-character hex if present; otherwise 500 |

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Staff members fetched successfully", "data": [ …users ] }` — the caller's restaurant's users with role waiter / chef (any case), optionally only `userId`. Each user: `userId`, `restaurantId` (hex), `name`, `phone`, `role`, `status` (bool), `mustChangePin` (bool), `createdBy`, `countryCode`, `email`, `phone_verified_at`, `created_at`, `updated_at`. No `pin`. |
| `userId` of another restaurant, of the owner, or unknown | 200 | `data: []` |
| `userId` not hex / odd length | 500 | `{ "status": false, "message": "Failed to fetch staff members", "data": null }` |
| Caller is a waiter / chef | 200 | `data` = [the caller's own row] only, whatever `userId` is sent (X-D1, since 2026-12-02) |

---

## `POST /api/staff/create`

| Field | Rule | Message on failure |
|---|---|---|
| `name` | required, string, max 255 | `The name field is required.` / `The name field must be a string.` / `The name field must not be greater than 255 characters.` |
| `phone` | required, regex `^[6-9][0-9]{9}$` (a JSON number is accepted) | `The phone field is required.` / `The phone field format is invalid.` |
| `role` | required, string; `chef` or `waiter`, any case, stored as sent (STAFF-D3, since 2026-12-02) | `The role field is required.` / `The role field must be a string.` / `The selected role is invalid.` |

Other fields (`restaurantId`, `status`, `pin`, `mustChangePin`, `userId`) are ignored.

| Situation | HTTP | Body |
|---|---|---|
| Created | 200 | `{ "status": true, "message": "Staff member created successfully", "data": { userId, restaurantId, name, phone, role, status: true, mustChangePin: true, createdBy, created_at, updated_at } }` — no `pin` |
| Phone already used anywhere | 422 | `message: "This phone number is already registered."` (STAFF-D3, since 2026-12-02; a lost race on the unique key answers the same) |
| An active user of the restaurant with the same role exists (STAFF-D5, since 2026-12-02) | 422 | `{ "status": false, "message": "You can have 1 active chef and 1 active waiter.", "data": null }` — nothing written |

**Writes:** one `users` row — caller's restaurant, `status = 1`, PIN `123456` hashed (STAFF-D4), `mustChangePin = 1`, `createdBy` = caller's role.

---

## `POST /api/staff/update`

| Field | Rule | Message on failure |
|---|---|---|
| `userId` | required, string; used as 32-character hex | `The user id field is required.` |
| `name` | required, string, max 255 | `The name field is required.` … |
| `isActive` | required, boolean (was `status` until 2026-11-17) | `The is active field is required.` / `The is active field must be true or false.` |

The app sends exactly `{ userId, name, isActive }`. `status`, `role`, `phone` and `restaurantId` are ignored.

| Situation | HTTP | Body |
|---|---|---|
| Updated (a waiter or chef of the caller's restaurant) | 200 | `{ "status": true, "message": "Staff member updated successfully", "data": { …user, no pin } }` (until 2026-11-17 `data` was null) |
| Valid hex, no such user | 404 | `{ "status": false, "message": "Staff member not found", "data": null }` |
| Another restaurant's user, an owner, or the caller (STAFF-D2, since 2026-12-02) | 404 | same body |
| `userId` not 32 hex | 404 | `{ "status": false, "message": "Staff member not found", "data": null }` (X-D4, since 2026-12-02) |
| `isActive: true` while another active user has the same role (STAFF-D5, since 2026-12-02) | 422 | `{ "status": false, "message": "You can have 1 active chef and 1 active waiter.", "data": null }` — switching off is never limited |

**Writes:** `users.name`, `users.status` and `updated_at`.

---

## Panel routes (web)

### `GET /admin/user-management/{restaurantId}`

32-character hex or a dashed UUID. Lists all users of the restaurant (any role), 3 per page (`?page=n`), with `userId` as hex. An unknown or malformed ID gives 404 (since 2026-12-02, STAFF-D6 / X-D4).

### `POST /admin/user/update`

JSON `{ id, name, role, status }`, header `X-CSRF-TOKEN`.

| Situation | Result |
|---|---|
| Valid values | `name`, `role`, `status` set (`updated_at` not set); `{ "success": true }`. Validation (STAFF-D6, since 2026-12-02): `name` required (max 255); `role` in `owner` / `waiter` / `chef` (any case); `status` in `0` / `1`; else 422 `{ "message": "<first error>", "errors": {…} }` (the page sends `Accept: application/json`) |
| Unknown or malformed `id` | 404; nothing changes |
| `id` missing | 422 `The id field is required.` |
| `status` missing / empty / not `0` or `1` | 422 `The status field is required.` / `The selected status is invalid.`; nothing saved |
| `phone`, `pin`, `restaurantId` sent | Ignored |
| No panel session | 302 to `/`; JSON 401 `{ "message": "Unauthenticated." }` |
| No / wrong CSRF | 419 |
| POS bearer token | Same as no session |
