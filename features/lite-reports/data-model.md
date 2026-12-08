# WhizEats Lite reports — data model

Sources: `db_script/pos_stage.sql` (MySQL 8 stage dump, 2026-11-24), RPT's `ReportService` (API commit `c3ad05f`, 2026-12-07) and, since 2026-12-08, the built `LiteReportService` on top of the panel's `ProfileReports`.

Every report is **read only**. No table is written, unless LRP-Q3 adds columns to `order_items`. Every figure comes from values saved on the order, its lines and its payments, and is never recalculated from prices or rates (LRP-D4).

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
- **Total Revenue:** Σ(`receivedAmount` − `changeAmount`) of the counted orders' completed payments (LRP-D4).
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
| CGST | round(Total GST ÷ 2, 2), worked out on the group's total (the whole range, a day or a rate), as built 2026-12-08 |
| SGST | Total GST − CGST |
| Rounding | Σ `roundOff` (signed) |
| Total Revenue | as above (collected, LRP-D4). Taxable value + Total GST + Rounding = Σ `grandTotal`; this equals Total Revenue when every order was paid in full (LRP-Q2) |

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
  - revenue: the collected revenue of its orders;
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
- **Each point:** orders, revenue (collected, LRP-D4) and Avg Order Value.
- **Days with no orders:** they are zero points.
- **Availability:** see LRP-Q7.

## Items and categories

- **Lines:** `order_items` of the counted orders.
- **Grouping:** by `menuItemId` (lines without one, by `menuItemName`), showing the alphabetically last saved name (`MAX(menuItemName)`, as built 2026-12-08).
- **Figures:** Qty sold = Σ `quantity`, and Revenue = Σ `total` (LRP-D8).
- **Category:** today, only via `menu_items.categoryId` → `item_categories.itemCategoryName` (the current category). A missing item or category is returned as `null`; the app shows `Uncategorised` (proposed).
- **LRP-Q3** would add `order_items.categoryId binary(16) NULL` and `order_items.categoryName varchar(255) NULL`, filled from the item when the line is created. Reports would then use the saved category, falling back to the current one for older lines.
- **Items sold** (Category-wise): the count of distinct `menuItemId` with Qty sold > 0.

## Tax rates

- **By rate:** grouped by `orders.taxPercent`. Shown when the range has two or more distinct values (LRP-D12).
- **Heading:** the CGST and SGST headings show half the rate (`2.5%`).

## Discount

- **Discounted orders:** counted orders with `discountAmount` > 0.
- **Avg discount per discounted order:** Σ `discountAmount` ÷ discounted orders.
- **Discount as % of gross sales:** Σ `discountAmount` ÷ Σ `subTotal` × 100 (all counted orders).
- **Discount (%) of an order:** proposed `discountAmount` ÷ `subTotal` × 100 (LRP-Q8).

## Indexes

The existing indexes on `orders` (`restaurantId`) serve the queries. *Proposed when built:* an index on `orders (restaurantId, orderStatus, created_at)`, the range filter used by every report.
