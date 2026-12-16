# WhizEats Lite reports — data model

Sources: `db_script/pos_stage.sql` (MySQL 8 stage dump, 2026-11-24), RPT's `ReportService` (API commit `c3ad05f`, 2026-12-07) and, since 2026-12-08, the built `LiteReportService` on top of the panel's `ProfileReports`.

Every report is **read only**. No table is written (LRP-Q3: no new column on `order_items`). Every figure comes from values saved on the order, its lines and its payments, and is never recalculated from prices or rates (LRP-D4).

## Tables read

| Table | Columns used |
|---|---|
| `orders` | `orderId`, `orderNumber`, `restaurantId`, `tableId`, `orderChannelId`, `orderStatus` (0 in progress, 1 bill generated, 2 paid), `subTotal`, `taxPercent`, `taxAmount`, `isDiscountPercent`, `discountPercent`, `discountAmount`, `roundOff`, `grandTotal`, `created_at` |
| `order_items` | `orderId`, `menuItemId`, `menuItemName`, `quantity`, `total` (price × quantity, before the order discount) |
| `payments` | `orderId`, `paymentType` (`CASH` / `UPI`), `paymentStatus` (completed), `receivedAmount`, `changeAmount`, `created_at`. The leg `amount` column is missing (BILL schema part) |
| `order_channels` | `orderChannelId`, `channelCode` (`DINE_IN`, `TAKEAWAY`, `DELIVERY`, `ROOM_SERVICE`), `channelName` |
| `order_channels` (`isActive`, `isDelete`) | which channels show: an active channel, or one with counted orders (LRP-D5, as the panel) |
| `menu_items` | `menuItemId`, `categoryId` (the item's current category) |
| `item_categories` | `itemCategoryId`, `itemCategoryName` |
| `tables` | count of the restaurant's tables with `isDelete` 0 (turnover) |
| `restaurants` | `restaurantName` (the PDF header) |

## Counting rules

- **Counted orders:** `orders` of the token's restaurant with `orderStatus` = 2 and `created_at` in [`from` 00:00 IST, `to` + 1 day 00:00 IST), converted to UTC bounds (LRP-D3).
  - The document's rule, the payment time, would use the `created_at` of the order's last completed payment (LRP-Q1).
- **Total Orders:** the count of counted orders.
- **Total Revenue:** Σ `grandTotal` of the counted orders (LRP-D4, LRP-Q2).
- **Avg Order Value:** Total Revenue ÷ Total Orders, rounded to 2 dp. It is 0 when there are no orders.
- **Percentages:** to 2 dp. Rounding is not adjusted, so a column of percentages may add up to 99.99 or 100.01.
- **A day's figures:** the counted orders whose `created_at` falls on that IST day.

## Bill terms

| Term | Formula (over counted orders) |
|---|---|
| Gross sales | Σ `subTotal` |
| Discount | Σ `discountAmount` |
| Taxable value | Gross sales − Discount |
| Total GST | Σ `taxAmount` |
| CGST | round(Total GST ÷ 2, 2), worked out on the group's total (the whole range, a day or a rate) |
| SGST | equal to CGST (since 2026-12-10, as the admin panel — ARP-D13); before: Total GST − CGST. Together they can be a paisa more than Total GST |
| Rounding | Σ `roundOff` (signed) |
| Total Revenue | Σ `grandTotal` = Taxable value + Total GST + Rounding (LRP-D4, LRP-Q2 decided 2026-12-09) |
| Total collected | Σ(`receivedAmount` − `changeAmount`) of the completed payments; equals Total Revenue when every order was paid in full |

## Payment mode

For each counted order, take its completed legs. A leg's amount is `receivedAmount` − `changeAmount` (LRP-D6). A UPI leg stored without `receivedAmount` counts as ₹0, which is accepted, as on today's dashboard and in the panel.

| Order type | Rule |
|---|---|
| Cash only | completed CASH leg(s) only |
| UPI only | completed UPI leg(s) only |
| Split | at least one completed CASH leg and one completed UPI leg |

- **Cash (collected by method):** Σ of the CASH legs of all counted orders.
- **UPI:** Σ of the UPI legs.
- **Split cash part / UPI part:** the same sums restricted to Split orders.

## Channels

- **One row per channel** that is active in `order_channels` or has counted orders in the range (LRP-D5), in the order Dine In, Takeaway, Delivery, Room Service; an unknown channel shows as `Other`.
- **Per channel:**
  - orders;
  - % of orders;
  - revenue: Σ `grandTotal` of its orders;
  - % of revenue;
  - Avg Order Value.
- **Table Turnover (Dine In row only):**
  - counted `DINE_IN` orders ÷ the restaurant's tables (`isDelete` 0), to 2 dp, shown as `<x.x>x` (as the panel, built 2026-12-08);
  - `null` when the restaurant has no tables or the range has no Dine In orders (LRP-D7, LRP-Q8);
  - today's RPT counts every counted order with a `tableId`, whatever the channel.

## Trend grouping

- **Daily:** one point per IST day of the range.
- **Weekly:** Monday–Sunday weeks, clipped to the range.
- **Monthly:** calendar months, clipped to the range.
- **Labels:** an edge period carries its own dates (`1–2 Nov`).
- **Each point:** orders, revenue (Σ `grandTotal`, LRP-D4) and Avg Order Value.
- **Days with no orders:** they are zero points.
- **Availability:** see LRP-Q7.

## Items and categories

- **Lines:** `order_items` of the counted orders.
- **Grouping:** by `menuItemId` (lines without one, by `menuItemName`), showing the alphabetically last saved name (`MAX(menuItemName)`, as built 2026-12-08).
- **Figures:** Qty sold = Σ `quantity`, and Revenue = Σ `total` (LRP-D8).
- **Category:** today, only via `menu_items.categoryId` → `item_categories.itemCategoryName` (the current category). A missing item or category is returned as `null`; the app shows `Uncategorised` (proposed).
- **Decided 2026-12-09 (LRP-Q3):** no new columns. A moved item counts under its current category. Saving `categoryId` / `categoryName` on each order line stays a possible later change.
- **Items sold** (Category-wise): the count of distinct `menuItemId` with Qty sold > 0.

## Tax rates

- **By rate:** grouped by `orders.taxPercent`. Shown when the range has two or more distinct values (LRP-D12).
- **Heading:** the CGST and SGST headings show no percentage (LRP-D24, to fix). *Before: they showed half the rate (`2.5%`).*

## Discount

- **Discounted orders:** counted orders with `discountAmount` > 0.
- **Avg discount per discounted order:** Σ `discountAmount` ÷ discounted orders.
- **Discount as % of gross sales:** Σ `discountAmount` ÷ Σ `subTotal` × 100 (all counted orders).
- **Discount (%) of an order:** proposed `discountAmount` ÷ `subTotal` × 100 (LRP-Q8).

## KOT, Zone/Table and Cash (LRP-D19)

Read only, from the same service as the panel (`ProfileReports`):

- **KOT report:** every `kots` row created in the range (IST days), paid order or not. A KOT has no `restaurantId` or `orderId`; it reaches its order through `order_items.kotId`. `item_count` = lines with that `kotId`, `qty` = Σ `quantity`, `order_paid` = the order's `orderStatus` is 2. There is no status field in the response.
- **Zone/Table:** counted Dine In orders by `orders.tableId` → `tables.zoneId` → `zones`; active tables and any table with orders; Dine In orders without a table under `No table`. Turnover = orders ÷ (tables × days). Time occupied is not stored, so it is `null`.
- **Cash:** COMPLETED CASH `payments` with `receivedAmount` > 0 of the counted orders; cash part = received − change; net cash = Σ cash parts = Cash in the Payment mode report. A payment is split when its order also has a UPI leg.

## Indexes

The existing indexes on `orders` (`restaurantId`) serve the queries. *Proposed when built:* an index on `orders (restaurantId, orderStatus, created_at)`, the range filter used by every report.
