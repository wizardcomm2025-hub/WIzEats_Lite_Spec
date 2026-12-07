# Reports — data model

Sources: `app/Services/Report/ReportService.php` (changed 2026-11-18 / 19 and 2026-12-07: `istRange()`, `paidPaymentsQuery()`). Read only; no table is written. Every period, trend window and export range is in IST calendar days, converted to UTC bounds `[startUtc, endUtc)` on `created_at` (since 2026-12-07, RPT-D2; `get-all-orders` since 2026-11-19).

## Period filter (`istRange()` / `applyDateFilter`, on `created_at`)

| `filter_type` | IST days |
|---|---|
| `today` | today 00:00 – 24:00 IST |
| `yesterday` | yesterday IST |
| `last_7_days` | today − 6 days 00:00 … today 24:00 IST |
| `last_15_days` | today − 14 days 00:00 … today 24:00 IST |
| `last_30_days` | today − 29 days 00:00 … today 24:00 IST (was the calendar month until 2026-12-07) |

## Figures

| Endpoint | Source rows | Figures |
|---|---|---|
| `dashboard-summary` | `orders`, restaurant, status 2, period | `total_orders` = count; `total_revenue` = round(Σ(`receivedAmount` − `changeAmount`) of COMPLETED payments of those orders, 2) (since 2026-11-18); `avg_order_value` = round(revenue ÷ orders, 2); `table_turnover_rate` = round(orders with a `tableId` ÷ all `tables` rows, 2); `revenue_breakdown.cash` / `.upi` = the CASH / UPI parts of the revenue |
| `top-selling-items` | `order_items` of the period ⋈ `orders` (status 2) ⋈ completed payments per order (`paidPaymentsQuery()`), where Σ(received − change) ≥ `grandTotal` − 0.01 (since 2026-11-18) | per (`menuItemId`, `menuItemName`): `total_quantity`, `total_amount` (Σ `total`); most units first; no limit |
| `order-count-by-channel` | `orders` ⟕ `order_channels`, status 2, period | per channel: `orderChannelId` (upper-case hex), `orderChannel` (`channelCode`), `orderChannelName`, `total_orders`, `orderChannelpercentage` (2 dp) |
| `revenue-and-order-trend` | `orders`, status 2, window by type | `revenue` [`label`, `total_revenue` (Σ `grandTotal`), …], `orders` [`label`, `total_orders`, …] |
| `get-all-items` | `order_items` ⋈ `orders` (status 2) ⋈ the same paid-payments subquery as Top Selling, restaurant, IST range (default today) (since 2026-12-07, RPT-D1 / D2) | per `menuItemName`: `quantity`, `total`, `last_created`; newest first |
| `get-all-orders` | `orders` ⟕ `order_channels`, restaurant, IST range, any status | `orderId`, `tableId`, `roomId` (lower-case hex), `orderChannel`, `grandTotal` (the stored decimal, `"1050.00"` — since 2026-12-07, RPT-D3), `orderStatus`, `paymentStatus` (`Paid` if status 2 else `Unpaid`), `created_at` (IST); newest first |

## Trend windows

`created_at` is converted with `CONVERT_TZ(created_at, '+00:00', '+05:30')` before grouping (since 2026-12-07).

| `trend_type` | Window (IST) | Group / label | Order |
|---|---|---|---|
| `daily` | Monday 00:00 – Sunday 24:00 this week | `DAYNAME` (+ `day_number` = `WEEKDAY()` + 1, Monday = 1 — was `DAYOFWEEK`, Sunday = 1, until 2026-12-07) | `day_number` (Monday first) |
| `weekly` | first – last day of this month | `Week <CEIL(DAY/7)>` (accepted) | week number |
| `monthly` | 1 Jan – 31 Dec this year | `MONTHNAME` (+ `month_number`) | month number |
