# WhizEats Lite reports — API contract

**Built 2026-12-08 (API, not committed yet), on the LRP-Q6 proposal.** The code is `LiteReportController`, `LiteReportRequest` and `LiteReportService`, which takes its figures from the panel's `ProfileReports` (one source, ARP-D4). Today's six RPT endpoints ([RPT api-contract](../reports/api-contract.md)) stay until the app has switched to these, and are then removed. The app switched on 2026-12-09 (`POS_APP` commit `25d6a1e`) and no longer calls them, so they can be removed. `{report}` accepts only the nine slugs. Any other value gives 404.

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Figures: [data-model.md](./data-model.md).

| Endpoint | Middleware | Roles | Use case |
|---|---|---|---|
| `POST /api/reports/sales-summary` | `auth:sanctum`, `restaurant.tenant`, `role:owner` | owner | [03](./03-sales-summary.md) |
| `POST /api/reports/sales-trend` | same | owner | [04](./04-sales-trend.md) |
| `POST /api/reports/payment-mode` | same | owner | [05](./05-payments-and-channels.md) |
| `POST /api/reports/order-channel` | same | owner | [05](./05-payments-and-channels.md) |
| `POST /api/reports/day-wise-sales` | same | owner | [06](./06-day-wise-and-tax.md) |
| `POST /api/reports/tax` | same | owner | [06](./06-day-wise-and-tax.md) |
| `POST /api/reports/item-wise-sales` | same | owner | [07](./07-items-and-categories.md) |
| `POST /api/reports/category-wise-sales` | same | owner | [07](./07-items-and-categories.md) |
| `POST /api/reports/discount` | same | owner | [08](./08-discount-report.md) |

The figures come from a report service that takes the restaurant ID and the range, so ARP's panel can call it with the URL's restaurant (ARP-D4, ARP-Q1).

## Common parameters

| Field | Rule |
|---|---|
| `from` | required, date `Y-m-d`, an IST day |
| `to` | required, date `Y-m-d`, ≥ `from`, ≤ today (IST); the range at most 366 days (built on the LRP-Q7 proposal). `from` is also ≤ today |

The app sends both for every chip: `Today` sends today twice, and `7 days` sends today − 6 and today.

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "<report> fetched successfully", "data": { "range": { "from", "to" }, "order_count", … } }`. Money is a decimal string (`"1928.00"`), counts are integers and percentages are decimal strings (`"66.67"`) |
| Bad or missing date | 422 | `{ "status": false, "message": "<first error>", "errors": { … } }`, with Laravel's default texts: `The from field is required.`, `The from field must be a valid date.`, `The to field must be a date after or equal to from.`, `The to field must be a date before or equal to <today>.` A range over 366 days gives `The date range may not be longer than 366 days.` |
| Unknown `{report}` | 404 | Laravel's not-found response |
| No / invalid token | 401 | `{ "message": "Unauthenticated." }` |
| Waiter or chef | 403 | `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` (X-D1) |
| Switched-off or unapproved | 403 | `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.` (AUTH-D2) |
| `GET` | 405 | — |
| Error | 500 | `{ "status": false, "message": "Failed to fetch <report>", "data": null }`, with no exception text (X-D5) |

The OK messages are `Sales summary`, `Sales trend`, `Payment mode report`, `Order channel report`, `Day-wise sales`, `Tax report`, `Item-wise sales`, `Category-wise sales` and `Discount report`, each followed by `fetched successfully`. The 500 messages are `Failed to fetch ` followed by the same name in lower case (for example `Failed to fetch sales summary`).

`order_count` in every response feeds the range line. When it is 0, the app shows the empty state.

## `POST /api/reports/sales-summary`

`data`:

- `kpi`: `total_revenue`, `total_orders`, `items_sold` (integer, the sum of the quantities sold in the range; the panel's `ITEMS SOLD` card, ARP-D23), `avg_order_value`, `table_turnover_rate` (`null` when there are no tables, or none of the counted orders is Dine In; LRP-Q8).
- `revenue_breakdown`: `cash`, `upi`, `total` (Total collected = cash + UPI, the money collected), `split_orders`.
- `cash_box` (ARP-D23, the panel's Cash box card): `cash_received`, `change_given`, `net_cash`, `cash_payments` (a count). The same figures as `summary` of the `cash` report; `net_cash` equals `revenue_breakdown.cash`.
- `kpi.total_revenue` and `bill.total_revenue` are the bill total, Σ `grandTotal` (LRP-D4, decided 2026-12-09).
- `channels`: [ { `code`, `name`, `orders`, `orders_percent` } ], plus `most_popular` (code).
- `bill`: `gross_sales`, `discount`, `taxable_value`, `cgst`, `sgst`, `rounding`, `total_revenue`.
- `top_selling`: up to 5 of { `menuItemId` (hex), `name`, `qty`, `revenue` }.
- `trend`: as `sales-trend` with its default grouping.

Message `Sales summary fetched successfully`.

## `POST /api/reports/sales-trend`

Extra field: `group`, optional: `daily` / `weekly` / `monthly`. The default is `daily`. A group that isn't available for the range → 422 `The selected group is invalid.` A one-day range ignores `group`.

Available groups (the LRP-Q7 proposal):

- `daily` needs at least 2 days.
- `weekly` needs at least 8 days and two Monday–Sunday weeks.
- `monthly` needs at least 16 days and two calendar months.

Labels:

- daily: `Tue 8`;
- weekly: `2–8 Nov`, or `31 Oct–1 Nov` across a month boundary, or `8 Dec` for a one-day edge;
- monthly: `Nov`, or `Nov 2026` when the range spans two years.

`data`:

- `group`.
- `available_groups`: [ … ].
- `rows`: [ { `label` (`Sat 1`, `27 Oct–2 Nov`, `Oct`), `from`, `to`, `orders`, `revenue`, `avg_order_value` } ].
- `total_orders`, `total_revenue`.

A one-day range returns one row and `available_groups` [].

## `POST /api/reports/payment-mode`

`data`:

- `collected`: { `cash`, `upi`, `total` } (the money collected).
- Amounts in `by_type`, `total` and the channel / trend / day figures are bill totals (Σ `grandTotal`), so the `total` row equals Total Revenue.
- `by_type`: [ { `mode`: `CASH_ONLY` / `UPI_ONLY` / `SPLIT`, `orders`, `amount`, `percent`, `cash_part`, `upi_part` (Split only) } ]. The three rows are always listed, with zeros when empty. A fourth row, `NONE`, appears only when a counted order has no completed payment, so the counts still add up to Total Orders.
- `total`: { `orders`, `amount`, `percent` }.

## `POST /api/reports/order-channel`

`data`:

- `channels`: [ { `code`, `name`, `orders`, `orders_percent`, `revenue`, `revenue_percent`, `avg_order_value`, `table_turnover_rate` (Dine In only, else `null`) } ].
- `most_popular`.
- `total`: { `orders`, `revenue`, `avg_order_value` }.

## `POST /api/reports/day-wise-sales`

`data`:

- `days`: [ { `date`, `orders`, `gross_sales`, `discount`, `taxable_value`, `cgst`, `sgst`, `rounding`, `total_revenue`, `cash`, `upi` } ], one per day, oldest first.
- `total`: the same keys without `date`.

## `POST /api/reports/tax`

`data`:

- `summary`: { `taxable_value`, `cgst`, `sgst`, `total_gst` }.
- `by_rate`: [ { `rate`, `orders`, `taxable_value`, `cgst`, `sgst`, `total_gst` } ]. Always returned; the app shows it when it has two or more rows.
- `by_day`: [ { `date`, `orders`, `taxable_value`, `cgst`, `sgst`, `total_gst` } ].
- `total`.

## `POST /api/reports/item-wise-sales`

Extra field: `page` (optional integer ≥ 1, default 1; otherwise 422 `The page field must be at least 1.` / `The page field must be an integer.`). The page size is 20 (the LRP-Q8 proposal). `all: true` returns every row, for the CSV.

`data`:

- `items`: [ { `rank`, `menuItemId` (hex), `name`, `category`, `qty`, `revenue`, `revenue_percent` } ].
- `gross_sales`.
- `page`, `per_page`, `total_items`, `has_more`.

Items are ranked by quantity, then revenue, then name. `category` is the item's current category, or `null` (LRP-Q3).

## `POST /api/reports/category-wise-sales`

`data`:

- `categories`: [ { `categoryId` (hex or `null`), `name` (`null` for items without a category; the app shows its own label), `items_sold`, `qty`, `revenue`, `revenue_percent`, `items`: [ { `name`, `qty`, `revenue` } ] } ], by revenue, highest first.
- `total`.

## `POST /api/reports/discount`

Extra fields: `page`, and `all` as for item-wise.

`data`:

- `summary`: { `total_discount`, `discounted_orders`, `total_orders`, `avg_discount`, `discount_percent_of_gross` }.
- `orders`: [ { `orderId` (hex), `orderNumber`, `created_at` (IST, `Y-m-d H:i:s`), `channel` (channel code), `gross_bill`, `discount_amount`, `discount_percent`, `bill_after_discount` } ], newest first.
- `page`, `per_page`, `total_discounted`, `has_more`.

## `POST /api/reports/kot`

Extra fields: `page`, `all` (20 a page). **Fixed in code 2026-12-17 (LRP-D25, asked 2026-12-16; additive):** `channelCode` (optional; nullable string, must exist in `order_channels.channelCode`; otherwise 422 `The selected channel code is invalid.`). With it, `summary` and `kots` cover only KOTs of orders of that channel; without it (or null), all channels as today. A real channel with no KOTs in the range gives zeros and an empty list. Whether the CSV request carries it is open (LRP-Q16).

`data`:

- `summary`: { `kots_sent`, `orders_with_kots`, `paid_orders`, `open_orders`, `items_sent` (total quantity), `avg_kots_per_order` }.
- `kots`: [ { `kotId` (hex), `kot_number`, `orderId` (hex), `order_number`, `sent_at` (IST), `channel`, `zone`, `table`, `for` (`Main Hall · Table 2` or the channel name), `item_count`, `qty`, `order_paid`, `note`, `items`: [ { `name`, `qty` } ] } ], newest first.
- `page`, `per_page`, `total_kots`, `has_more`.
- *LRP-D25, fixed in code 2026-12-17:* `channel_code` (the chosen code or null), `all_kots` (KOTs of all channels in the range) and `channels`: [ { `code`, `name`, `kots` } ], the channels that have KOTs in the range, counted over the whole range so the app can draw its filter.

## `POST /api/reports/zone-table`

`data`:

- `summary`: { `dine_in_revenue`, `dine_in_orders`, `avg_order_value`, `avg_time_occupied_minutes` (always `null`) }.
- `zones`: [ { `zoneId`, `name`, `tables`, `orders`, `revenue`, `revenue_percent`, `avg_order_value`, `table_turnover_rate`, `avg_time_occupied_minutes`, `table_rows`: [ { `tableId`, `name`, `seats`, `orders`, `revenue`, `avg_order_value` (`null` when idle), `table_turnover_rate`, `idle` } ] } ], by revenue.
- `total`: { `tables`, `orders`, `revenue`, `avg_order_value`, `table_turnover_rate`, `avg_time_occupied_minutes` }.

## `POST /api/reports/cash`

Extra fields: `page`, `all`.

`data`:

- `summary`: { `cash_payments`, `cash_received`, `change_given`, `net_cash` }.
- `check`: { `matches`, `net_cash`, `payment_mode_cash` }.
- `by_day`: [ { `date`, `cash_payments`, `cash_received`, `change_given`, `net_cash` } ], newest first.
- `payments`: [ { `orderId`, `order_number`, `paid_at` (IST), `channel`, `bill_total`, `cash_part`, `cash_received`, `change_given`, `split` } ], newest first.
- `page`, `per_page`, `total_payments`, `has_more`.

## Downloads

**PDFs** are built by the app from the responses above (built 2026-12-09; LRP-Q6 still open). **CSVs** are made by the server since 2026-12-15 (LRP-D20, server part ARP-D21), through the three endpoints below. The phone builds a CSV only as a fallback.

### CSV requests (LRP-D20)

Owner only. Token as usual; `restaurantId` comes from the token. The behaviour of the server (queue, file, expiry) is in ARP-D21 and [ARP api-contract](../admin-restaurant-profile/api-contract.md).

| Call | Request | Response |
|---|---|---|
| `POST /api/reports/downloads/request` | `{report, from, to, group?}` | `{status, message, data:{id}}`. The app shows `message` as a success toast (`Report requested. Find it in My Downloads.`) |
| `POST /api/reports/downloads` | `{page}` | `{status, message, data:{rows:[{id, restaurant, report, range, requested, status, label, progress, ready, again, expiresAt}], pending, currentPage, lastPage}}` |
| `GET /api/reports/downloads/{id}/file` | — | the CSV; or 404 `{status:false, message:"File not found"}` |

How the app uses them:

- **Request:** sent for every report CSV: Sales Summary, Sales Trend, Day-wise, Payment Mode, Order Channel, Item-wise, Category-wise, Tax, Discount, Cash, Zone/Table and KOT. If it answers **404, 405 or 422 on `report`** (report not supported), the app builds the CSV on the phone; Sales Summary has no phone builder, so it shows `The CSV isn't available yet. Try again later.` (LRP-Q10: the slugs the app sends and these status codes need backend confirmation.)
- **List:** the row's `status` and `label` give the chip (`Ready`, `Failed`, `Expired`, `Waiting` / `Preparing`), `progress` the bar. The download icon shows only when `ready` is true. `again` and `expiresAt` are returned; how the app uses them is not reported. The app polls every 3 s while `pending` is greater than 0, then stops.
- **File:** fetched when the download icon is tapped, then saved to the phone's Downloads folder (LRP-Q11).
- **No owner retry endpoint.** A `Failed` or `Expired` row says `Request it again from the report.`

| Report | Formats | File key |
|---|---|---|
| Sales Summary | PDF, CSV (CSV since 2026-12-15, LRP-D20) | `sales_summary` |
| Sales Trend Report | CSV | `sales_trend_report` |
| Day-wise Sales Report | CSV | `day_wise_sales_report` |
| Payment Mode Report | PDF, CSV | `payment_mode_report` |
| Order Channel Report | PDF, CSV | `order_channel_report` |
| Item-wise Sales Report | CSV | `item_wise_sales_report` |
| Category-wise Sales Report | CSV | `category_wise_sales_report` |
| Tax Report | PDF, CSV | `tax_report` |
| Discount Report | CSV | `discount_report` |

| Rule | Detail |
|---|---|
| File name | `<file key>_<from>_<to>.<pdf/csv>`, the IST dates of the range |
| CSV | *Since 2026-12-15 made by the server (ARP-D20 / ARP-D21); the phone-built fallback follows the same rules.* UTF-8; one header row; plain numbers (`1928.00`); every field quoted per RFC 4180 (inner quotes doubled); a cell starting with `=`, `+`, `-` or `@` gets a leading apostrophe |
| CSV contents | Sales Trend: the table rows of the selected grouping. Day-wise: all columns, one row per day, then Total. Item-wise: all items, all columns. Category-wise: one row per category, then Total. Payment Mode: the collected block, then the by-type table. Order Channel: the table. Tax: the summary, the by-rate block (if shown) and by day. Discount: the summary rows, then one row per discounted order |
| PDF | A4. Header: restaurant name, report name, date range, generated date and time (IST). Charts as inline SVG with the period total above (LRP-D17). Sales Summary: all six sections |
| Where | The device's Downloads folder. A CSV is first in `My Downloads` on the server, then saved from there |
| Empty range | Not offered (button disabled) |

The panel's file names differ (restaurant prefix, ARP-04).
