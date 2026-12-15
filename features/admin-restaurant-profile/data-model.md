# Super-admin restaurant profile — data model

**Status: designed, not built (2026-12-08).** Sources: `db_script/pos_stage.sql` (checked 2026-12-08), the ADM, RPT, BILL and ORD data models. ARP mostly **reads** existing tables. It adds one table (the download log). The directory's status switch writes `restaurants.status` (ARP-D19). The forms under Menu, Tables & Zones, Users and Settings write what their own features specify.

## Tables

| Table | Primary key | Used for | Created / altered / relied on |
|---|---|---|---|
| `restaurants` | `restaurantId` binary(16) | Directory rows, header identity, compliance, approval, `status`, `created_at` (ARP-Q5) | relied on |
| `restaurant_configs` | `configId` binary(16) | Setup chips (`enableDelivery`, `enableRoomService`, `enableKOT`, `enableTakeAway`), Settings → Configuration | relied on |
| `order_channels` | `orderChannelId` binary(16) | Channel of an order (`channelCode`, `channelName`); a channel is **enabled** when its row has `isActive` = 1 and `isDelete` = 0 | relied on |
| `orders` | `orderId` binary(16) | Every figure; Live Orders (unpaid); History (paid) | relied on |
| `order_items` | `orderItemId` binary(16) | Item lines, Items Sold, item and category figures, live amount so far | relied on |
| `payments` | `paymentId` binary(16) | Payment time (ARP-Q7), payment mode, CASH / UPI parts | relied on |
| `menu_items`, `item_categories` | `menuItemId`, `categoryId` | Category of a sold item (Category-wise report), Menu tab | relied on |
| `zones`, `tables` | `zoneId`, `tableId` | Table Turnover, Tables in use, Tables & Zones tab | relied on |
| `users` | `userId` binary(16) | Users count, Users tab, "Taken by" / waiter (`orders.createdByUserId`) | relied on |
| `super_admins` | `id` bigint | The admin who downloads | relied on |
| `admin_report_downloads` | `id` bigint | The download log (ARP-D10) | **created** (ARP-Q13) |

## Counting rules (ARP-D4, ARP-D5)

These are the rules the shared report endpoints follow. The figures of each report come from the Lite Reports Spec (ARP-Q1).

| Rule | Definition |
|---|---|
| Restaurant | Every query filters on the profile's `restaurantId` (from the URL; the session is a super admin's) |
| Counted order | `orders.orderStatus` = 2 (paid) and its **payment time** inside the range. Payment time = `created_at` of the order's last COMPLETED `payments` row (proposed, ARP-Q7; RPT uses `orders.created_at` today) |
| Range | IST calendar days, converted to UTC bounds `[startUtc, endUtc)`; grouping by day uses `CONVERT_TZ(…, '+00:00', '+05:30')`, as RPT |
| Total Revenue | Σ `grandTotal` of counted orders, or the money collected as in RPT (ARP-Q8) |
| Total Orders | count of counted orders (₹0 orders included, ARP-Q3) |
| Items Sold | Σ `order_items.quantity` of the counted orders' lines |
| Avg Order Value | Total Revenue ÷ Total Orders, 2 decimals; `0.00` when there are no orders |
| Gross sales / Discount / Taxable value / CGST / SGST / Rounding | from `orders.subTotal`, `discountAmount`, `taxAmount` (CGST = SGST = `round(taxAmount ÷ 2, 2)`, both equal — ARP-D13, since 2026-12-10), `roundOff` (ARP-Q2) |
| Payment mode | per order: `Cash` (only CASH legs), `UPI` (only UPI legs), `Split` (both). The CASH / UPI parts need the per-leg amount (BILL-D1 schema part, ARP-Q2) |
| Channel | the order's `orderChannelId` → `order_channels`; a channel is listed if enabled or if it has counted orders in the range (ARP-D3) |
| KOT (KOT Report) | every KOT whose `kots.created_at` is in the range (IST days), paid order or not. A KOT has no `restaurantId` or `orderId`: it belongs to an order through `order_items.kotId`, and the order gives the restaurant, channel, table and zone. Items = lines with that `kotId`, qty = Σ `quantity`. Open = the order is not paid (`orderStatus` ≠ 2). No status is shown (ARP-D17) |
| Zone/Table Wise | counted Dine In orders grouped by `orders.tableId` → `tables.zoneId` → `zones`. Tables listed: active ones (`isActive` 1, `isDelete` 0) and any with orders in the range; Dine In orders without a table sit under `No table`. Turnover = orders ÷ (tables × days in the range). Time occupied is not stored anywhere, so it is not shown |
| Cash (Cash Report) | COMPLETED `payments` with `paymentType` CASH and `receivedAmount` > 0 of the counted orders (dated by the order's IST day). Cash part = `receivedAmount` − `changeAmount`; Net cash = Σ cash parts = Cash in the Payment Mode Report (the check line). Split = the order also has a UPI leg |
| Table Turnover | Dine In counted orders ÷ the restaurant's tables (`isDelete` = 0), 2 decimals; Dine In only |
| Item revenue | Σ `order_items.total`, before the order discount |
| Live order | `orderStatus` in (0, 1) (ARP-Q11), any age; amount so far = Σ `order_items.total` (before discount and tax) |
| Stale | a live order whose `orders.created_at` is more than 12 hours before now |
| Last order (directory, header) | the latest payment time of the restaurant's paid orders; none → `No orders yet` |
| Orders / Revenue this month (header) | counted orders and Total Revenue for the current IST calendar month, ignoring the range |
| Users (header) | count of the restaurant's `users` rows; the subtitle splits owner / staff |
| On WhizEats since | `restaurants.created_at` (IST date); the first order's date when `NULL` (proposed, ARP-Q5) |

## New table `admin_report_downloads`

ARP-D10 and ARP-D20. One row per download **request**; it is also the queue the background builder reads. The admin's rows have `superAdminId` set; the later owner / app rows will have `userId` set and `superAdminId` NULL. Rows are not deleted by the panel; an expired file's row stays (a later cleanup removes the file).

| Column | Type | Null | Default | Rule |
|---|---|---|---|---|
| `id` | bigint unsigned, auto-increment | no | — | primary key |
| `superAdminId` | bigint unsigned | yes | `NULL` | `super_admins.id` of the signed-in admin (NULL for owner requests) |
| `userId` | binary(16) | yes | `NULL` | the owner who asked (later step; NULL for admin requests) |
| `restaurantId` | binary(16) | no | — | the profile's restaurant |
| `report` | varchar(50) | no | — | the file key (`tax_report`, `order_history`, …) |
| `format` | varchar(10) | no | — | `pdf` / `csv` |
| `rangeFrom`, `rangeTo` | date | no | — | the IST dates of the range |
| `filters` | text | yes | `NULL` | JSON of the extra filters, sorted by key: History `status` and `q`, Sales Trend `group` |
| `status` | varchar(20) | yes | `NULL` | `queued` → `processing` → `ready` / `failed`; `expired` is shown when `expiresAt` is past. NULL = a row from before ARP-D20 (no file; not listed) |
| `attempts` | tinyint unsigned | no | 0 | builds started; at most 3 |
| `progress` | tinyint unsigned | no | 0 | 0–100, the server's file-creation progress |
| `fileName` | varchar(255) | yes | `NULL` | the download name, e.g. `the-wooddy-pizza_tax_report_2026-11-04_2026-12-03.csv` |
| `filePath` | varchar(500) | yes | `NULL` | on the private `reports` disk: `admin/<id>_<fileName>` for an admin, `<restaurantId hex>/<id>_<fileName>` for an owner (ARP-D21) |
| `error` | varchar(500) | yes | `NULL` | why a build failed |
| `readyAt`, `expiresAt` | timestamp | yes | `NULL` | when the file was ready, and `readyAt` + 7 days |
| `created_at`, `updated_at` | timestamp | yes | — | request time; last change (a `processing` row idle for 10 minutes is stuck) |

Indexes: `id` primary key with auto-increment, (`restaurantId`, `created_at`) and (`status`, `expiresAt`). Added by hand to existing databases: `ALTER TABLE admin_report_downloads ADD COLUMN progress TINYINT UNSIGNED NOT NULL DEFAULT 0 AFTER attempts, MODIFY filters TEXT NULL;` (and the key / index statements when the table lacks them). Migration: `database/migrations/<date>_create_admin_report_downloads_table.php`. The matching `CREATE TABLE IF NOT EXISTS` goes in `db_script/`.

## Row lifecycle

- **Menu, Tables & Zones and Users:** these lists show what today's panel pages show (deleted rows included, as in MENU-03 / TBL-03), now grouped and counted as 07 describes.
- **Restaurant status:** a restaurant switched off (`status` 0), pending (`isApproved` 0) or rejected (`isApproved` 2) still has a profile.

## Status values

| Column | Value | Meaning here |
|---|---|---|
| `restaurants.isApproved` | 0 / 1 / 2 | Pending (banner, `Pending approval` count) / Approved / Rejected |
| `restaurants.status` | 1 / 0 | Active / Inactive; set by the directory switch (ARP-D19). 0 refuses the restaurant's app users (X-D2) |
| `orders.orderStatus` | 0 / 1 / 2 | Live (in progress) / Live (bill generated) / Paid (History). No cancelled value exists (ARP-Q11) |

## Indexes that matter

- **Directory:** the `Last order` column and its default sort need the latest payment per restaurant. *Proposed:* an index on `payments (restaurantId, created_at)` or a computed subquery. The plan decides.
- **Live Orders:** an index on `orders (restaurantId, orderStatus)`.

## Seed data

None.
