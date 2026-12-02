# 03 — Switch a staff member on or off — developer cases

Use case: [03-switch-staff-on-off.md](../03-switch-staff-on-off.md). Contract: [api-contract.md](../api-contract.md#post-apistaffupdate). Fixtures: [README.md](./README.md#fixtures).

All requests: `POST /api/staff/update`, JSON, OWN-A's bearer token unless stated. Reset every user touched afterwards. "Updated" = 200 `{ status: true, message: "Staff member updated successfully", data: { …the user, no pin } }`. Cases tagged *Fails until … is fixed* assert the target; today's result is in brackets.

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| STAFF-03-D01 | — (happy path) | `{ "userId": "<WTR-A hex>", "name": "Waiter Two", "isActive": false }`; then WTR-A loginPin; then WTR-A's **old** token on `POST /api/restaurants/showDetails` | Updated, `data.name` `Waiter Two`, `data.status` false; loginPin refused (switched-off response, AUTH 02); the old token → 403 `Your account is inactive.` | WTR-A `name` `Waiter Two`, `status` 0, `updated_at` now |
| STAFF-03-D02 | Business rule (STAFF-D1 fixed 2026-11-17) | (a) what the app sends: `{ "userId": "<WTR-A hex>", "name": "<name>", "isActive": false }` (b) the old body `{ "userId": "<WTR-A hex>", "name": "<name>", "status": false }` | (a) Updated (b) 422 `The is active field is required.` | (a) WTR-A status 0 (b) unchanged |
| STAFF-03-D03 | Restaurant isolation — *Fails until STAFF-D2 is fixed* | `{ "userId": "<OWN-B hex>", "name": "Hacked", "isActive": false }`; then the same with WTR-B | 404 `{ status: false, message: "Staff member not found", data: null }` both (today: Updated) | OWN-B and WTR-B unchanged |
| STAFF-03-D04 | Role — *Fails until STAFF-D2 is fixed* | WTR-A's token: (a) `{ "userId": "<OWN-A hex>", "name": "Owner A", "isActive": false }` (b) the same for CHF-A | 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` both (today: Updated; OWN-A's next sign-in refused) | unchanged |
| STAFF-03-D05 | Business-rule bypass — *Fails until STAFF-D2 is fixed* | OWN-A switches **itself** off | 404 `{ status: false, message: "Staff member not found", data: null }` (today: Updated, OWN-A's current token still works) | OWN-A unchanged |
| STAFF-03-D06 | Input validation | `userId` = 32 hex chars of no user | 404 `{ status: false, message: "Staff member not found", data: null }` | unchanged |
| STAFF-03-D07 | Input validation / Injection / Error hygiene — *Fails until STAFF-D2 is fixed* | `userId` = (a) `"xyz"` (b) 31 hex chars (c) WTR-A's dashed UUID (d) `"' OR 1=1 --"` | 404 `{ status: false, message: "Staff member not found", data: null }` (X-D4; today: 500 `Failed to update staff member`, no `error` key, no SQL) | unchanged |
| STAFF-03-D08 | Input validation | (a) no `name` (b) `isActive: "yes"` (c) `isActive: 2` (d) no `userId` (e) `name` 256 chars (f) no `isActive` | 422: (a) `The name field is required.` (b)(c) `The is active field must be true or false.` (d) `The user id field is required.` (e) `The name field must not be greater than 255 characters.` (f) `The is active field is required.` | unchanged |
| STAFF-03-D09 | Over-posting | valid body for WTR-A plus `role: "owner"`, `phone: "<PH-NEW>"`, `restaurantId: "<REST-B hex>"`, `pin: "000000"`, `mustChangePin: true`, `status: true` (with `isActive: false`) | Updated | only `name` / `status` change, and `status` = 0 (from `isActive`); role, phone, restaurant, PIN, `mustChangePin` unchanged |
| STAFF-03-D10 | Authentication | (a) no token (b) `Bearer garbage` (c) `GET` | (a)(b) 401 `{ "message": "Unauthenticated." }` (c) 405 | unchanged |
| STAFF-03-D11 | Account state | An owner token taken before that owner was switched off: set CHF-A `isActive: false` | 403 `Your account is inactive.` | CHF-A unchanged |
| STAFF-03-D12 | Concurrency | Two parallel updates for WTR-A: `isActive: true` and `isActive: false` | Both Updated | `status` ∈ {0, 1}; no error |
| STAFF-03-D13 | Injection | `name` = `'); DROP TABLE users; --` | Updated | stored exactly; `users` intact |
| STAFF-03-D14 | Error hygiene | a valid update while the database is unreachable | 500 `{ status: false, message: "Failed to update staff member", data: null }` — nothing beyond the three keys | unchanged |
| STAFF-03-D15 | Rate limiting | 30 updates in one minute | All Updated; no 429 | last values |
| STAFF-03-D16 | Super-admin boundary | No bearer; ADMIN-1's panel session cookie | 401 `{ "message": "Unauthenticated." }` | unchanged |
| STAFF-03-D17 | Business rule — *Fails until STAFF-D5 is fixed* | CHF-A active, CHF-A2 inactive. (a) `{ "userId": "<CHF-A2 hex>", "name": "<name>", "isActive": true }` (b) switch CHF-A off, then repeat (a) (c) with both active (set in the database), switch CHF-A off | (a) 422 `You can have 1 active chef and 1 active waiter.` (today: Updated — two active chefs) (b) Updated (c) Updated — switching **off** is never limited | (a) CHF-A2 still 0 (b) CHF-A 0, CHF-A2 1 |
