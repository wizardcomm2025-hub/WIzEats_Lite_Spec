# Staff management — data model

Sources:

- `db_script/tables/tables.sql`
- `app/Services/Staff/StaffService.php` (`create`, `update`, `fetch`)
- `app/Http/Controllers/Admin/AdminController.php` (`userManagement`, `updateUser`)
- `app/Models/User.php`

STAFF adds no tables or columns.

## `users`

| Column | Type | Set by STAFF |
|---|---|---|
| `userId` | binary(16) PK | new GUID on create |
| `restaurantId` | binary(16) null | the caller's restaurant on create |
| `name` | varchar(255) null | create; app/API update; panel update |
| `phone` | varchar(255) NOT NULL, **unique across all restaurants** (`users_phone_unique`) | create only |
| `pin` | varchar(255) null, hashed | `123456` (hashed) on create (STAFF-D4) |
| `mustChangePin` | tinyint NOT NULL | 1 on create |
| `role` | varchar(255) null | create (as sent — the app sends `Chef` / `Waiter`); panel update (free text) |
| `status` | tinyint NOT NULL, 1 | 1 on create; API update; panel update |
| `createdBy` | varchar(255) null | the caller's role on create |
| `countryCode`, `email`, `phone_verified_at` | — | not touched |
| `created_at`, `updated_at` | timestamps | set by Eloquent on create and API update; **not** by the panel update |

## Rules

- **Uniqueness:** a phone can belong to one user only, across every restaurant. A duplicate gets 422 `This phone number is already registered.` (STAFF-D3, since 2026-12-02); the unique key still guards a race, and a lost race answers the same 422.
- **Roles:** the database stores any text (since 2026-12-02 the API accepts only `chef` / `waiter`, the panel only `owner` / `waiter` / `chef` — STAFF-D3, STAFF-D6). The app recognises `owner`, `waiter` and `chef` in any case. The staff list query matches `waiter` / `chef` regardless of case (`utf8mb4_unicode_ci`).
- **Responses:** `pin`, `password` and `remember_token` are hidden from JSON. IDs are returned as 32-character hex.
- **Limit:** at most one active chef and one active waiter — checked by the app's Add Staff sheet and, since 2026-12-02, by the server on create / switch-on, inside a transaction that locks the restaurant row (STAFF-D5), and since 2026-12-03 by the app's switch too. Panel exempt.
- **Isolation:**
  - the list is filtered by the caller's restaurant;
  - create always uses the caller's restaurant;
  - update is limited to waiters / chefs of the caller's restaurant (STAFF-D2, since 2026-12-02).
