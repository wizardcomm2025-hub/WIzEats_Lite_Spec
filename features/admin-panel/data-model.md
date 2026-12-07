# Super-admin panel — data model

Sources:

- `db_script/pos_stage.sql` (re-checked 2026-11-24: unchanged)
- `app/Http/Controllers/Admin/AdminAuthController.php`, `AdminController.php` (`index`, `analytics`, `applyDateFilter`, `orderhistory`, `itemhistory`)
- `config/auth.php`, `config/session.php`

## `super_admins`

| Column | Use |
|---|---|
| `id` | bigint |
| `name`, `email` | not shown anywhere |
| `username` | sign-in name |
| `password` | bcrypt hash; set by SQL only (ADM-D1) |
| `status` | 1 can sign in, 0 can't. Checked only at sign-in (ADM-D1) |
| `last_login_at` | set on each successful sign-in |
| `remember_token` | for "remember me" |

Sessions are rows in `sessions` (driver `database`, lifetime 120 min). The remember cookie `remember_admin_<hash>` lasts about 400 days (Laravel default).

## Restaurant list

`restaurants` where `isOnboardingDone` = 1, by `created_at` DESC, 10 per page. The counters count `status` = 1 / 0 among those.

## Overview queries (all filtered by the restaurant and the period on the order's `created_at`)

Since 2026-12-07 (ADM-D2): paid orders only, except Recent Orders.

| Figure | Query |
|---|---|
| Total Revenue | `SUM(orders.grandTotal)` where `orderStatus` = 2 |
| Total Orders | `COUNT(orders)` where `orderStatus` = 2 |
| Avg Order Value | revenue ÷ paid orders, rounded to 2 |
| Total Items Sold | `SUM(order_items.quantity)` of lines ⋈ paid orders (period on the order's `created_at`) |
| Order Channel | paid orders ⟕ `order_channels` (same restaurant), grouped by channel; percent = count ÷ total × 100, rounded to 2 |
| Popular Items | `order_items` ⋈ paid orders, grouped by `menuItemId`, `menuItemName`; `SUM(quantity)`, `SUM(total)`; by quantity DESC, `LIMIT 10` |
| Recent Orders | orders ⟕ `order_items`, grouped by order: `HEX(orderId)`, line count, `grandTotal`, `orderStatus = 2` → Paid; by `created_at` DESC, 10 |
| Revenue chart | `DATE(CONVERT_TZ(created_at, '+00:00', '+05:30'))`, `SUM(grandTotal)` where `orderStatus` = 2, by IST date; every IST date of the period listed, `0.00` when nothing was paid |

Periods (`normaliseFilter()`, `istPeriod()`, `applyDateFilter()`, since 2026-12-07): IST calendar days — `created_at >= <IST midnight of the first day, as UTC>` and `< <IST midnight after the last day, as UTC>`.

| `filter` | IST days |
|---|---|
| `today` (also missing, empty or unknown) | today |
| `yesterday` | yesterday |
| `7days` / `15days` / `30days` | today and the 6 / 14 / 29 days before (7 / 15 / 30 calendar days) |

Until 2026-12-07: UTC days, `n days` = n + 1 calendar days, an unknown value = all time.

## Order History / Item History

Both follow the period of `filter` (IST, as above) and page 25 rows (`paginate(25)->withQueryString()`) (since 2026-12-07, ADM-D2).

- **Order History:** every order of the period, newest first. Columns: `orderNumber`, `HEX(orderId)`, `channelName`, `grandTotal`, Paid = `orderStatus = 2`, `CONVERT_TZ(created_at, '+00:00', '+05:30')`.
- **Item History:** lines ⋈ paid orders (`orderStatus` 2; period on the order's `created_at`), grouped by `menuItemName`: `SUM(quantity)`, `SUM(total)`.
  - Sorts: `menuItemName`, `quantity` (default), `total`; direction `asc` / `desc` (default `desc`, case-insensitive). Other values fail validation (no query runs).

## Restaurant ID in the URL

`binId()`:
- dashes are removed;
- 16 characters are used as raw bytes;
- 32 hex characters go through `hex2bin`;
- anything else is used as given (so it matches nothing).
