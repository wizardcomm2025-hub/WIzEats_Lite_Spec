# Reports / analytics

The owner's **Dashboard** (drawer `Analytics` → `Dashboard`, tablet rail `Dashboard`) shows sales figures for a period (`Today`, `Yesterday`, `7 Days`, `15 Days`, `30 Days`): total revenue, orders, average order value, table turnover, the cash / UPI split, top-selling items and the channel mix. It also shows revenue and order trends (daily / weekly / monthly) and can export CSV files.

The spec records today's behaviour plus targets (re-synced 2026-11-24 against API commit d54d6c8 and `POS_APP-kot`; updated 2026-12-07 for API commit `c3ad05f` and 2026-12-09 for `POS_APP` commit `a5a9a11`, branch `dev_spec`). Payments are taken in the app now (BILL-D2 fixed), so the figures fill up. Since 2026-11-18 revenue is the money actually collected and Top Selling counts fully paid orders only; since 2026-11-19 the orders export works (hex IDs, IST days). Since 2026-12-07 the reports are owner only, use IST days everywhere, the items export counts fully paid orders only and the orders export has a plain `grandTotal` (RPT-D1, RPT-D2 fixed; RPT-D3 fixed on the server). Since 2026-12-09 the app quotes both CSV files and neutralises formulas (RPT-D3, app). RPT has no *To fix* left.

> **Replaced 2026-12-09.** The app's Dashboard and its CSV export are gone: LRP was built in the app (`POS_APP` commit `25d6a1e`), and the app no longer calls RPT's six endpoints, which can be removed. RPT-01 to RPT-03 are kept as history; their tests can no longer be run in the app.
>
> **Redesign (2026-12-08):** the WhizEats Lite Reports Spec of 4 Nov 2026 replaces this Dashboard with a Reports page of 9 reports: [LRP](../lite-reports/README.md) (designed, not built). This spec stays valid until LRP is built (its six endpoints still count revenue as the money collected; LRP's Total Revenue is the bill total, decided 2026-12-09); see [LRP → Replaces](../lite-reports/README.md#replaces).

**Feature code:** `RPT` (test IDs `RPT-01-T01`, `RPT-02-D04`, …)

## Use cases

| # | Use case | Actor | Tester file | Developer file |
|---|---|---|---|---|
| 01 | [View the dashboard](./01-view-dashboard.md) (replaced by LRP-03, 2026-12-09) | Owner (the API enforces it since 2026-12-07 — RPT-D3) | [tester](./test-cases/01-view-dashboard.tester.md) | [developer](./test-cases/01-view-dashboard.developer.md) |
| 02 | [See revenue and order trends](./02-see-trends.md) (replaced by LRP-04, 2026-12-09) | same | [tester](./test-cases/02-see-trends.tester.md) | [developer](./test-cases/02-see-trends.developer.md) |
| 03 | [Export the report](./03-export-report.md) (replaced by LRP-09, 2026-12-09) | same | [tester](./test-cases/03-export-report.tester.md) | [developer](./test-cases/03-export-report.developer.md) |

## Key concepts

- **Paid order** — `orders.orderStatus` 2. Only these count for revenue, orders, turnover, channel mix and trends; Top Selling (since 2026-11-18) and the items export (since 2026-12-07, RPT-D1) also require the payments to cover the grand total.
- **Period** — `filter_type`: `today`, `yesterday`, `last_7_days` (today + 6 days before), `last_15_days` (today + 14), `last_30_days` (today + 29; since 2026-12-07 — RPT-D2). Days are IST calendar days (since 2026-12-07).
- **Trend type** — `daily` (this Monday–Sunday), `weekly` (this month, weeks 1–5 by `CEIL(day / 7)`), `monthly` (this January–December).
- **Revenue (collected)** — since 2026-11-18: Σ(`receivedAmount` − `changeAmount`) of the completed payments of the period's paid orders, all payment types; the **breakdown** shows the CASH and UPI parts.

## Documents

- [data-model.md](./data-model.md) · [api-contract.md](./api-contract.md) · [ui-ux.md](./ui-ux.md) · [test-cases/README.md](./test-cases/README.md) · [developer-guide.html](./developer-guide.html)
- Implementation: `laravel-pos-api/api/specs/reports/` (created with the first plan)

## Depends on

- **ORD** — order lines (Top Selling, items export). **BILL** — paid orders, totals and payments (everything else).
- **TBL** — table count for the turnover rate.

## Decisions

Statuses per [conventions.md → Decision status](../../conventions.md#decision-status), set 2026-11-24. Cross-cutting items: [project-overview.md → Known gaps and targets](../../project-overview.md#known-gaps-and-targets).

| ID | Status | Short | Tests |
|---|---|---|---|
| RPT-D1 | **Fixed in code 2026-12-07** (revenue and Top Selling 2026-11-18) | Items export counts unpaid orders | 03-D01, 03-D08; 03-T01 |
| RPT-D2 | **Fixed in code 2026-12-07** | UTC days; `30 Days` = calendar month; daily trend Sunday-first | 01-D05, 01-D06, 02-D01, 03-D09 |
| RPT-D3 | **Fixed in code 2026-12-07 (server) / 2026-12-09 (app)** (orders export 2026-11-18/19; with X-D1, X-D5) | Unsafe CSV; formatted total breaks the orders CSV; any role; exception text | 01-D09, 01-D13, 02-D07, 03-D02, 03-D05, 03-D07, 03-D09; 01-T04, 03-T04; 03-T01, 03-T03 |
| AUTH-D2 (inherited) | Fixed in code 2026-12-02 (X-D2) | Switched-off / unapproved callers are refused (403) | 01-D10, 02-D07, 03-D05 |

- **Fixed in code 2026-11-18 / 19** (part of RPT-D1 and RPT-D3): `total_revenue` is the money collected — Σ(received − change) of completed payments of the period's paid orders — and `avg_order_value` divides that by the paid orders; `top-selling-items` counts only lines of paid orders whose completed payments cover the grand total, and now has the message `Top selling items fetched successfully`; `get-all-orders` returns hex IDs (no more 500), takes `startDate` / `endDate` as IST days, returns `created_at` in IST and `grandTotal` formatted `en_IN` (e.g. `1,050.00`). With the ORD-D2 fix, app orders carry their table, so table turnover is no longer 0.
- **RPT-D1 — Fixed in code 2026-12-07 (API commit `c3ad05f`).** `get-all-items` counts only lines of paid orders whose completed payments cover the grand total, like Top Selling (one shared subquery). Still accepted: an order paid for less than its total (only from data stored before BILL-D1 was fixed on 2026-12-04) counts in `Total Orders` but not in Top Selling or the items export; the trends sum `grandTotal` of paid orders.
- **RPT-D2 — Fixed in code 2026-12-07 (API commit `c3ad05f`).** Every period, the three trends and both exports use IST calendar days (converted to UTC bounds for the query); `last_30_days` = today and the 29 days before; the daily trend lists Monday first (`day_number` now counts Monday = 1). Still accepted: the weekly trend's `Week 1`–`Week 5` by `CEIL(day / 7)`; `top-selling-items` returns every item (the app shows up to 100).
- **RPT-D3 — Fixed in code 2026-12-07 (server, API commit `c3ad05f`) / 2026-12-09 (app, `POS_APP` commit `a5a9a11`, branch `dev_spec`).** `get-all-orders` returns `grandTotal` as a plain decimal string (`"1050.00"`); all six endpoints are owner only (`role:owner`, X-D1: 403 `You do not have permission to perform this action`); 500s carry no `error` key or exception text, also when an exception escapes the service (X-D5). *Now (app):* every field of both files (`reports_<n>.csv`, `orders_<n>.csv`) is in double quotes, inner quotes doubled (RFC 4180); a cell starting with `=`, `+`, `-` or `@` gets a leading apostrophe, so a spreadsheet shows it as text. The converters were in `analytics/csv.ts`. Since 2026-12-09 the quoting rule (`csvCell`, `toCsv`) is in `reports/reports.csv.ts` (LRP-D10, `POS_APP` commit `25d6a1e`), and this export left the app with the Dashboard. Tests: 03-T01, 03-T03.
- **Inherited:** BILL-D1 (fixed in code 2026-12-04 except storing the leg `amount` — since then only CASH / UPI are stored and payments add up); BILL-D2 and ORD-D2 fixed; AUTH-D2 (fixed in code 2026-12-02, X-D2); AUTH-D5 / X-D5.

Original decision texts (history):

- **RPT-D1 (2026-11-24):** *To fix.* `get-all-items` counts every order line of the range, of running, billed and paid orders alike.
- **RPT-D2 (2026-11-24):** *To fix.* Periods, trends and the items export use UTC days; `last_30_days` is the calendar month; the daily trend lists Sunday first.
- **RPT-D3 (2026-12-07):** *Partly fixed: server fixed; app part to fix.* The app should quote every CSV field (RFC 4180) and prefix a cell starting with `=`, `+`, `-` or `@` with an apostrophe.
- **RPT-D3 (2026-11-24):** *To fix.* `get-all-orders` formats `grandTotal` as `en_IN` (`"1,050.00"`); the CSV files aren't quoted; any role reads the reports; `dashboard-summary`'s 500 carries the exception text in `error`.

- **RPT-D1 (2026-11-12):** What is counted stays as it is:
  - revenue, order count, average, turnover, revenue breakdown, channel mix and both trends count **paid orders only**. With no app payments (BILL-D2) they are all 0 / empty in practice;
  - Top Selling and the items export count **every order line** in the period, of running, billed and paid orders alike, so they disagree with the other figures;
  - revenue is the sum of the orders' `grandTotal`, which comes from the client (BILL-D1);
  - table turnover = paid orders with a table ÷ all the restaurant's tables. App orders have no table (ORD-D2), so it is 0;
  - the cash / UPI split ignores any other `paymentType` text.

  Accepted.
- **RPT-D2 (2026-11-12):** Periods stay as they are:
  - every period uses UTC days, so `Today` covers 05:30 IST today to 05:29 IST tomorrow;
  - `30 Days` (`last_30_days`) is the current calendar month, not the last 30 days;
  - the daily trend covers this Monday–Sunday but is sorted by `DAYOFWEEK`, so Sunday comes first;
  - the weekly trend numbers weeks by `CEIL(day / 7)`, so days 29–31 form `Week 5`;
  - `top-selling-items` returns every item of the period (the app shows up to 100), not a top three.

  Accepted.
- **RPT-D3 (2026-11-12):**
  - `get-all-orders` returns raw binary `orderId` / `tableId` / `roomId`, so whenever the range holds an order the reply can't be encoded: 500 `Server Error`. The export then writes only the items CSV but still shows `Files saved to Downloads folder`.
  - The CSV files aren't escaped: a comma in an item name shifts the columns, and a name starting with `=`, `+`, `-` or `@` is read as a formula by spreadsheet programs.
  - No role check: a waiter or chef token can read all the reports, including revenue.

  Accepted risk.
- **Inherited (2026-11-12):** BILL-D1, BILL-D2, ORD-D2, AUTH-D2, AUTH-D5.

## Cross-cutting open questions

- None open.

## Feature-wide out of scope

- The waiter and chef dashboards — WAIT, KITCH. Order lists — HIST. The super-admin panel's statistics — ADM, and from 2026-12-08 its redesign [ARP](../admin-restaurant-profile/README.md), which must read the same figures as these endpoints (ARP-D4). ARP's open questions ARP-Q1 (shared endpoints with a restaurant ID, the 9 Lite reports), ARP-Q7 (payment time vs `created_at`) and ARP-Q8 (which revenue) may change this feature.
