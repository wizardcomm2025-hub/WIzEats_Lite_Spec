# Super-admin restaurant profile — HTTP contract

**Status: designed, not built (2026-12-08).** These are web routes in `routes/web.php`, inside the `web` middleware group (session, CSRF, `SetLocale`) and the `admin` prefix with `auth:admin`. They return Blade pages, a few JSON or HTML fragments, and files. The common rules are ADM's ([admin-panel/api-contract.md](../admin-panel/api-contract.md)), unchanged:
- a guest gets 302 → `/`;
- an API bearer token is ignored, so it is treated as a guest;
- a POST without CSRF gets 419;
- the wrong method gets 405;
- a server error is the standard 500 page (`Server Error`), with no exception text.

`{id}` is the restaurant ID, as 32-character hex or a dashed GUID, as in ADM. Route names, and the query parameter names marked *(proposed)*, may change in the plan. If they do, this file changes in the same commit.

## Shared query parameters

| Parameter | Values | Rule |
|---|---|---|
| `range` | `today` (the default), `yesterday`, `7d`, `15d`, `30d` | IST days; `7d` = today and the 6 days before, `15d` and `30d` likewise (ARP-D2). An unknown value means `today` (proposed, ARP-Q12) |
| `from`, `to` | `YYYY-MM-DD` | Custom range, both inclusive IST days. When both are present and valid they win over `range`. An unreadable date, `from` > `to`, or `to` after today (IST) → treated as `today` (proposed, ARP-Q12) |

Every link inside the profile (tabs, report list, sub-tabs, pagination) carries the current `range` or `from`/`to`, so the range is kept (ARP-D2).

## Directory

| Route | Query | Response |
|---|---|---|
| `GET /admin` | `status` *(proposed)* = `active` / `inactive` / `pending` (the clicked count; none = all); `q` *(proposed)*: search text; `sort` *(proposed)* = `last_order` (default) / `name`; `dir` = `desc` (default for `last_order`) / `asc` (default for `name`); `page` (25 a page) | 200 HTML ([01](./01-browse-directory.md)). An unknown `status` / `sort` / `dir` is ignored (the default applies). `page` beyond the last → an empty table with the footer, as today |

Search is server-side over **all** onboarded restaurants. It matches name, owner, phone, or restaurant ID (hex, with or without dashes, any letter case). The `q` text is used as a bound value.

## Profile

| Route | Response |
|---|---|
| `GET /admin/restaurants/{id}` | 302 → `/admin/restaurants/{id}/reports/sales-summary`, query kept |
| `GET /admin/restaurants/{id}/reports` | same as above |
| `GET /admin/restaurants/{id}/reports/{report}` | 200 HTML: header, tabs, report list, the report ([03](./03-view-a-report.md)). KOT report: `channel` (ARP-D25), a channel code; unknown or unused means All |
| `POST /admin/restaurants/{id}/reports/{report}/download` | **Changed (ARP-D20; was GET).** Saves a download request ([04](./04-download-a-report.md)); see [Downloads](#downloads) |
| `GET /admin/restaurants/{id}/orders` | 302 → `…/orders/live`, query kept |
| `GET /admin/restaurants/{id}/orders/live` | 200 HTML ([05](./05-watch-live-orders.md)). `channel` *(proposed)* = a channel code (`DINE_IN`, `TAKEAWAY`, `DELIVERY`, `ROOM_SERVICE`) or none (All). With `Accept: application/json`: 200 `{ "updatedAt", "summary": { … }, "orders": [ … ] }` for the 30-second refresh (fields in [05 → Platform notes](./05-watch-live-orders.md#pos-api)) |
| `GET /admin/restaurants/{id}/orders/history` | 200 HTML ([06](./06-browse-order-history.md)). `range` / `from` / `to`; `status` *(proposed)* = `paid` (default) / `cancelled` / `all`; `q` *(proposed)*: order number or order ID; `channel` (ARP-D25): a channel code (`DINE_IN`, `TAKEAWAY`, `DELIVERY`, `ROOM_SERVICE`); `payment` (ARP-D25): `cash` / `upi` / `split`; unknown values mean All; `page` (25 a page) |
| `POST /admin/restaurants/{id}/orders/history/download` | **Changed (ARP-D20; was GET).** Saves a request for the filtered list ([06](./06-browse-order-history.md)); see [Downloads](#downloads) |
| `GET /admin/restaurants/{id}/orders/{orderId}` | 200 HTML fragment: the order detail panel (live or closed, chosen by the order's state). `orderId` is hex |
| `GET /admin/restaurants/{id}/menu` | 302 → `…/menu/categories` |
| `GET /admin/restaurants/{id}/menu/categories` | 200 HTML ([07](./07-use-setup-tabs.md)) |
| `GET /admin/restaurants/{id}/menu/items` | 200 HTML. `category` *(proposed)*: a category ID (hex) or none; `q` *(proposed)*: item name |
| `GET /admin/restaurants/{id}/tables` | 302 → `…/tables/zones` |
| `GET /admin/restaurants/{id}/tables/zones` | 200 HTML |
| `GET /admin/restaurants/{id}/tables/tables` | 200 HTML: tables grouped by zone |
| `GET /admin/restaurants/{id}/users` | 200 HTML |
| `GET /admin/restaurants/{id}/settings` | 200 HTML ([08](./08-edit-settings.md)) |

The tabs without a range (Menu, Tables & Zones, Users, Settings) still carry `range` / `from` / `to` in their links, so going back to Reports keeps it. They ignore it otherwise.

**Unknown values (proposed, ARP-Q12):**
- an unknown, malformed or not-onboarded `{id}` → 404 page;
- an unknown `{report}` → 404;
- an `orderId` that doesn't exist or belongs to another restaurant → 404, and no order data is shown.

The report slugs are:

| `{report}` | Report | Download formats | File key |
|---|---|---|---|
| `sales-summary` | Sales Summary | PDF | `sales_summary` |
| `sales-trend` | Sales Trend Report | CSV | `sales_trend_report` |
| `day-wise-sales` | Day-wise Sales Report | CSV | `day_wise_sales_report` |
| `payment-mode` | Payment Mode Report | PDF, CSV | `payment_mode_report` |
| `order-channel` | Order Channel Report | PDF, CSV | `order_channel_report` |
| `item-wise-sales` | Item-wise Sales Report | CSV | `item_wise_sales_report` |
| `category-wise-sales` | Category-wise Sales Report | CSV | `category_wise_sales_report` |
| `tax` | Tax Report | PDF, CSV | `tax_report` |
| `discount` | Discount Report | PDF, CSV | `discount_report` |
| *(History download)* | Order History | CSV | `order_history` |

Report-specific query parameters:
- `sales-trend` takes `group` *(proposed)* = `daily` (default) / `weekly` / `monthly`.
- `item-wise-sales` takes `q` *(proposed)*: the item name, and `page`, at 50 a page.

## Old URLs (redirects)

Every redirect is 301. It maps the old `filter` to `range`: `today` → `today`, `yesterday` → `yesterday`, `7days` → `7d`, `15days` → `15d`, `30days` → `30d`. Any other `filter` is dropped.

| Old | New |
|---|---|
| `GET /admin/analytics/{id}` | `/admin/restaurants/{id}/reports/sales-summary` |
| `GET /admin/items/{id}` | `/admin/restaurants/{id}/reports/item-wise-sales` |
| `GET /admin/orders/{id}` | `/admin/restaurants/{id}/orders/history` (the old page listed all orders of a period) |
| `GET /admin/categories-management/{id}` | `/admin/restaurants/{id}/menu/categories` |
| `GET /admin/items-management/{id}` | `/admin/restaurants/{id}/menu/items` |
| `GET /admin/zones-management/{id}` | `/admin/restaurants/{id}/tables/zones` |
| `GET /admin/table-management/{id}` | `/admin/restaurants/{id}/tables/tables` |
| `GET /admin/user-management/{id}` | `/admin/restaurants/{id}/users` |
| `GET /admin/restaurant-management/{id}` | `/admin/restaurants/{id}/settings` |

`GET /dashboard` (the placeholder page, ADM-D3) is outside this feature.

## Saves (unchanged routes, changed rules)

The tabs post to today's panel routes, specified in [RST](../restaurant-settings/api-contract.md), [STAFF](../staff/api-contract.md), [TBL](../tables/api-contract.md), [MENU](../menu/api-contract.md) and [ONB](../onboarding/api-contract.md). ARP changes only these rules:

| Route | Change |
|---|---|
| `POST /admin/restaurant/settings` | **New (ARP-D24): the Settings tab's one Save.** Body `restaurantId` (32 hex, required) plus any of: `restaurantName`, `restaurantOwnerName` (required when sent), `restaurantContact`, `restaurantEmail` (empty or a valid email, max 255), `restaurantAddress`, `restaurantGstId` (empty or 15 characters), `restaurantFssaiId` (empty or 14 digits), the switches `enableRestaurant`, `enableTakeAway`, `enableDelivery`, `enableRoomService`, `enableKOT`, `enableKotGrouping`, `showKotInBill`, `enableDiscount` (boolean), `kotDisplayName` (max 100), `taxPercent`, `serviceChargePercent` (empty or 0–100), `invoicePrefix` (max 255). Saves `restaurants` and `restaurant_configs` in one transaction; a field that is not sent keeps its value; any invalid field → 422 and nothing is saved. `enableDelivery`, `enableRoomService` and `enableTakeAway` also set the `isActive` of the `DELIVERY`, `ROOM_SERVICE` and `TAKEAWAY` channels (RST-D5). A restaurant without a config row gets one. Other keys (`isApproved`, `status`, `restaurantCode`, `qr`) are ignored. Success `200 {success:true}`; unknown restaurant 404; guest or API token 302 → `/`; no CSRF token 419 |
| `POST /admin/restaurant/update` | Each Settings card saves only its own fields. A field that is **not sent** keeps its value (today a missing contact, GST, FSSAI or address is set to `NULL`). New checks: `restaurantGstId` empty or exactly 15 characters → 422 `The restaurant gst id field must be 15 characters.`; `restaurantFssaiId` empty or exactly 14 digits → 422 `The restaurant fssai id field must be 14 digits.` (Laravel's standard `size` / `digits` texts). Nothing is saved on 422 (ARP-Q10) |
| `POST /admin/restaurant/config/update` | A field that is not sent keeps its value (today an empty tax / service charge is stored `NULL` and a missing switch is a 422), so the Configuration card can send only the four switches (ARP-Q10) |
| `POST /admin/user/update` | The owner's `status` can't be set to `0`: 422, nothing saved; the message is open (`Blocked: ARP-Q12`) |
| `POST /admin/update-status/{id}` | Unchanged (ONB-03); also used by the pending banner on the profile |
| `POST /admin/restaurants/{id}/status` | **New (ARP-D19).** Body `isActive` (required, boolean). Sets `restaurants.status` and `updated_at`; approval is not changed. Success: 302 back to the previous page with the flash message `<name> is now Active.` / `<name> is now Inactive.` (`Restaurant` when the name is empty). A missing or non-boolean `isActive`: 302 back with a validation error, nothing saved. An unknown or malformed `{id}`: 404. Guest or API bearer token: 302 → `/`. No CSRF token: 419 |

## Downloads

| Rule | Detail |
|---|---|
| Query | `format` = `pdf` / `csv`, plus the range parameters (and `q` / `status` for History). A single-format report needs no `format` |
| Unsupported `format` for the report | 404 (proposed, ARP-Q12) |
| Response to the `POST` (ARP-D20) | With `Accept: application/json`: `200 {status:true, id, message:"Report requested. Find it in Downloads.", url}`; otherwise 302 → `/admin/downloads` with the same flash message. No file is returned. An unknown restaurant, report or format: 404; guest or API token: 302 → `/`; no CSRF token: 419 |
| Owner app (ARP-D21) | `POST /api/reports/downloads/request` `{report, from, to, group?}` → `{status:true, message:"Report requested. Find it in My Downloads.", data:{id}}`; `POST /api/reports/downloads` → `{status, message, data:{rows:[{id, restaurant, report, range, requested, status, label, progress, ready, again, expiresAt}], pending, currentPage, lastPage}}`; `GET /api/reports/downloads/{id}/file` → the CSV or 404 `{status:false, message:"File not found"}`. Owner role only (waiter / chef 403, no token 401); validation errors 422 `{status:false, message, errors}`; range at most 366 days. Files live in `reports/<restaurantId hex>/` |
| `GET /admin/downloads` | 200 HTML: the signed-in admin's own requests, newest first, 25 to a page. With `Accept: application/json`: `{rows:[{id, restaurant, report, range, requested, status, label, progress, ready, again}], pending}` for the live progress (polled every 3 seconds while `pending`) |
| `GET /admin/downloads/{id}/file` | 200 `text/csv; charset=UTF-8`, `Content-Disposition: attachment; filename="<name>"`, only for the admin's own `ready`, unexpired file that exists; otherwise 404 |
| `POST /admin/downloads/{id}/retry` | Own `failed` or `expired` row goes back to `queued`; 302 back with `Report requested again.`; otherwise 404 |
| Cleanup (ARP-D22) | `php artisan reports:cleanup`, daily at 5:00 AM IST: for each `ready` row with `expiresAt` in the past, deletes the file and the row; also deletes `failed` rows older than 7 days and `.part` files older than a day; never `queued` / `processing` |
| Building | `php artisan reports:process [--seconds=50]` takes `queued` rows one at a time (`processing`, attempts + 1), writes `admin/<id>_<file name>.part`, then moves it to its name and sets `ready`, `progress` 100, `readyAt`, `expiresAt` (+7 days). Scheduled every 5 seconds (needs the server's `schedule:run` cron). A `processing` row idle for 10 minutes is requeued, or `failed` after 3 attempts |
| File name | `<restaurant>_<file key>_<from>_<to>.<pdf/csv>`, for example `the-wooddy-pizza_tax_report_2026-11-04_2026-12-03.csv`. `<restaurant>`: the name in lower case, with every run of characters that are not letters or digits replaced by one hyphen and leading and trailing hyphens trimmed. Letters of other scripts (e.g. Devanagari) are kept (proposed, ARP-Q12). `<from>` / `<to>` are the IST dates of the range (both today for `Today`) |
| CSV | UTF-8, one header row, then the rows; numbers plain (`1050.00`, no `₹`, no grouping commas); every field quoted per RFC 4180 (inner quotes doubled); a cell starting with `=`, `+`, `-` or `@` gets a leading apostrophe (the same rule as RPT-D3's app part) |
| PDF | A4. Header: restaurant name, GST number (`Not added` when empty), report name, date range, `Generated by Super Admin` with the date and time (IST) |
| Empty range | The UI disables Download. A direct request returns the file with headers only (CSV) / the "No paid orders in this period" body (PDF) (proposed, ARP-Q12) |
| Log | One `admin_report_downloads` row per request (ARP-D10, ARP-D20) |
| Failure | A failed build leaves the row `failed` with `error`; the page shows `Failed` and `Try again` |
