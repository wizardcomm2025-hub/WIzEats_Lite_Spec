# 12 — Reports (Lite reports): developer test cases (API, integration, security)

**Screens:** Reports list, the 9 report pages, Download as and order-detail sheets. · **Spec:** [12-Owner-Dashboard-Reports](../../Frontend-Specifications/12-Owner-Dashboard-Reports/README.md) · **Other set:** [tester cases](./Tester-UI-Test-Cases.md) · **40 cases**

> Copied from `features/*/test-cases/` at spec commit `2c834ed`, re-synced 2026-12-09 for the HIST-D2 and RPT-D3 app fixes and HIST-D5 (server and app); since 2026-12-09 this folder holds the Lite reports (LRP) cases, which replaced the Owner Dashboard (RPT) (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## LRP-01 — Open the Reports list

Use case: [01-open-reports-list.md](../../features/lite-reports/01-open-reports-list.md) · Source of these rows: [01-open-reports-list.developer.md](../../features/lite-reports/test-cases/01-open-reports-list.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [01-open-reports-list.md](../../features/lite-reports/01-open-reports-list.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-01-D01 | LRP-01 | Reports (Lite reports) | Open the Reports list: Role | Caller and fixtures as in the shared setup above | `POST /api/reports/sales-summary` | WTR-A's and CHEF-A's tokens; `POST /api/reports/sales-summary` | Send the request in Test Input to `POST /api/reports/sales-summary`; compare status and body with Expected API Response; then check Expected System Behavior. | 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` both | — | Role / permission | High |

## LRP-02 — Pick a date range (common report page)

Use case: [02-pick-a-date-range.md](../../features/lite-reports/02-pick-a-date-range.md) · Source of these rows: [02-pick-a-date-range.developer.md](../../features/lite-reports/test-cases/02-pick-a-date-range.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [02-pick-a-date-range.md](../../features/lite-reports/02-pick-a-date-range.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-02-D01 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): — (happy path) | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `sales-summary` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | 200 `Sales summary fetched successfully`; `data.range` = { today, today }; `order_count` 3 | — | Functional (happy path) | High |
| LRP-02-D02 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): happy path | Caller and fixtures as in the shared setup above | See Test Input | DAY-A plus a paid order 6 days ago and one 7 days ago; `sales-summary` with `from` = today − 6 | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `order_count` 4 (the order 7 days ago is out) | — | Functional (happy path) | High |
| LRP-02-D03 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Business-rule bypass | Caller and fixtures as in the shared setup above | See Test Input | ORDER-LIVE only | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `order_count` 0; every figure 0 | — | Business-rule bypass | Critical |
| LRP-02-D04 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): happy path | Caller and fixtures as in the shared setup above | See Test Input | No orders today | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | 200; `order_count` 0; money fields `"0.00"`; lists empty | — | Functional (happy path) | High |
| LRP-02-D05 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Error hygiene | Caller and fixtures as in the shared setup above | See Test Input | Force the report service to throw | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | 500 `{ "status": false, "message": "Failed to fetch sales summary", "data": null }`; no `error` key, no exception text | — | Error hygiene | Medium |
| LRP-02-D06 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Auth; role | Caller and fixtures as in the shared setup above | See Test Input | (a) no token (b) WTR-A (c) CHEF-A; `tax` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | (a) 401 `Unauthenticated.` (b)(c) 403 `You do not have permission to perform this action` | — | Role / permission | High |
| LRP-02-D07 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Account state | Caller and fixtures as in the shared setup above | See Test Input | OWN-A switched off; REST-A not approved; REST-A switched off (AUTH fixtures) | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.` | — | Account state | High |
| LRP-02-D08 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Restaurant isolation | Caller and fixtures as in the shared setup above | See Test Input | DAY-A and DAY-B; OWN-A calls `sales-summary` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `order_count` 3; no REST-B figures | — | Restaurant isolation | Critical |
| LRP-02-D09 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Input validation | Caller and fixtures as in the shared setup above | See Test Input | (a) `{}` (b) `from` > `to` (c) `from` `"x"` (d) `to` tomorrow (e) 400-day range | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | 422 (a) `The from field is required.` (b) `The to field must be a date after or equal to from.` (c) `The from field must be a valid date.` (d)(e) Decided 2026-12-09 (LRP-Q7): 422 | — | Input validation | Medium |
| LRP-02-D10 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Over-posting; injection | Caller and fixtures as in the shared setup above | See Test Input | Body adds `"restaurantId": "<REST-B hex>"`; then `from` = `"2026-12-08' OR 1=1 --"` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | First: REST-A's figures only. Second: 422 `The from field must be a valid date.` | — | Over-posting (price / total / identity manipulation); Injection / encoding | Critical |
| LRP-02-D11 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Business rule (LRP-Q1) | Caller and fixtures as in the shared setup above | See Test Input | LATE-NIGHT; `sales-summary` for yesterday, then today | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Counted yesterday, not today (LRP-D3: the order's creation day; the document's payment-time rule was decided against, LRP-Q1, 2026-12-09) | — | Functional (business rule) | Medium |
| LRP-02-D12 | LRP-02 | Reports (Lite reports) | Pick a date range (common report page): Business rule (LRP-Q4) | Caller and fixtures as in the shared setup above | See Test Input | An order created and paid at 00:30 IST today | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Counted today (IST calendar days; no business-day cut-off, LRP-Q4 decided 2026-12-09) | — | Functional (business rule) | Medium |

## LRP-03 — View the Sales Summary (End Day Report)

Use case: [03-sales-summary.md](../../features/lite-reports/03-sales-summary.md) · Source of these rows: [03-sales-summary.developer.md](../../features/lite-reports/test-cases/03-sales-summary.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [03-sales-summary.md](../../features/lite-reports/03-sales-summary.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-03-D01 | LRP-03 | Reports (Lite reports) | View the Sales Summary (End Day Report): — (happy path) | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `sales-summary` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `kpi` { total_revenue "1928.00", total_orders 3, avg_order_value "642.67", table_turnover_rate "0.50" }; `revenue_breakdown` { cash "1350.00", upi "578.00", total "1928.00", split_orders 1 }; `bill` { gross_sales "1880.00", discount "40.00", taxable_value "1840.00", cgst "46.00", sgst "46.00", rounding "-4.00", total_revenue "1928.00" }; `top_selling` Paneer Tikka (5, "1250.00"), Masala Dosa (3, "600.00"), Lassi (1, "30.00") | — | Functional (happy path) | High |
| LRP-03-D02 | LRP-03 | Reports (Lite reports) | View the Sales Summary (End Day Report): Business rule (LRP-D5) | Caller and fixtures as in the shared setup above | See Test Input | CH-ALL; then CH-OFF | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `channels` has DINE_IN, TAKEAWAY, DELIVERY, ROOM_SERVICE, each 1 order, 25.00 %; under CH-OFF DELIVERY is still listed | — | Functional (business rule) | Medium |
| LRP-03-D03 | LRP-03 | Reports (Lite reports) | View the Sales Summary (End Day Report): Business rule (LRP-D7) | Caller and fixtures as in the shared setup above | See Test Input | NO-DINEIN | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `table_turnover_rate` null | — | Functional (business rule) | Medium |
| LRP-03-D04 | LRP-03 | Reports (Lite reports) | View the Sales Summary (End Day Report): Business rule (LRP-Q2) | Caller and fixtures as in the shared setup above | See Test Input | SHORT-PAID only | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Bill total (LRP-Q2, decided 2026-12-09): `kpi.total_revenue` and `bill.total_revenue` "500.00"; `revenue_breakdown` { cash "450.00", upi "0.00", total "450.00" } (collected) | — | Functional (business rule) | Medium |

## LRP-04 — View the Sales Trend Report

Use case: [04-sales-trend.md](../../features/lite-reports/04-sales-trend.md) · Source of these rows: [04-sales-trend.developer.md](../../features/lite-reports/test-cases/04-sales-trend.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [04-sales-trend.md](../../features/lite-reports/04-sales-trend.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-04-D01 | LRP-04 | Reports (Lite reports) | View the Sales Trend Report: happy path | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `from` = today − 14, no `group` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `group` "daily"; `available_groups` ["daily","weekly"]; 15 rows | — | Functional (happy path) | High |
| LRP-04-D02 | LRP-04 | Reports (Lite reports) | View the Sales Trend Report: happy path | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; today | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | One row; `available_groups` [] | — | Functional (happy path) | High |
| LRP-04-D03 | LRP-04 | Reports (Lite reports) | View the Sales Trend Report: Business rule | Caller and fixtures as in the shared setup above | See Test Input | Orders on 31 Oct, 5 Nov, 12 Nov; `from` 2026-10-31, `to` 2026-11-14, `group` weekly | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `rows` labels `31 Oct–1 Nov`, `2–8 Nov`, `9–14 Nov`; `from` / `to` per row; orders 1 each | — | Functional (business rule) | Medium |
| LRP-04-D04 | LRP-04 | Reports (Lite reports) | View the Sales Trend Report: Business rule (LRP-D4) | Caller and fixtures as in the shared setup above | See Test Input | SHORT-PAID and DAY-A today | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Today's row revenue "2428.00" (1928 + 500, the bill total; LRP-Q2) | — | Functional (business rule) | Medium |
| LRP-04-D05 | LRP-04 | Reports (Lite reports) | View the Sales Trend Report: Input validation; injection | Caller and fixtures as in the shared setup above | See Test Input | (a) `group` "yearly" (b) `group` monthly for a 7-day range (c) `group` "daily'--" | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | 422 (a)(c) `The selected group is invalid.` (b) Decided 2026-12-09 (LRP-Q7): 422 `The selected group is invalid.` | — | Input validation; Injection / encoding | Medium |

## LRP-05 — View the Payment Mode and Order Channel reports

Use case: [05-payments-and-channels.md](../../features/lite-reports/05-payments-and-channels.md) · Source of these rows: [05-payments-and-channels.developer.md](../../features/lite-reports/test-cases/05-payments-and-channels.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [05-payments-and-channels.md](../../features/lite-reports/05-payments-and-channels.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-05-D01 | LRP-05 | Reports (Lite reports) | View the Payment Mode and Order Channel reports: — (happy path) | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `payment-mode` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `collected` { cash "1350.00", upi "578.00", total "1928.00" }; `by_type` CASH_ONLY (1, "1050.00", "54.46"), UPI_ONLY (1, "378.00", "19.61"), SPLIT (1, "500.00", "25.93", cash_part "300.00", upi_part "200.00"); `total` (3, "1928.00") | — | Functional (happy path) | High |
| LRP-05-D02 | LRP-05 | Reports (Lite reports) | View the Payment Mode and Order Channel reports: Business rule (LRP-D6) | Caller and fixtures as in the shared setup above | See Test Input | A split order paid CASH 600 received, 100 change + UPI 200, `grandTotal` 700 | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | SPLIT amount "700.00", cash_part "500.00", upi_part "200.00" | — | Functional (business rule) | Medium |
| LRP-05-D03 | LRP-05 | Reports (Lite reports) | View the Payment Mode and Order Channel reports: happy path | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `order-channel` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | DINE_IN (2, "66.67", "1550.00", "80.39", "775.00", turnover "0.50"); TAKEAWAY (1, "33.33", "378.00", "19.61", "378.00", turnover null); `most_popular` "DINE_IN"; `total` (3, "1928.00") | — | Functional (happy path) | High |
| LRP-05-D04 | LRP-05 | Reports (Lite reports) | View the Payment Mode and Order Channel reports: Business rule (LRP-D5) | Caller and fixtures as in the shared setup above | See Test Input | CH-OFF; then REST-A with Delivery enabled and no Delivery orders | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | DELIVERY listed with its order; then DELIVERY listed with 0 orders, "0.00" | — | Functional (business rule) | Medium |

## LRP-06 — View the Day-wise Sales and Tax reports

Use case: [06-day-wise-and-tax.md](../../features/lite-reports/06-day-wise-and-tax.md) · Source of these rows: [06-day-wise-and-tax.developer.md](../../features/lite-reports/test-cases/06-day-wise-and-tax.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [06-day-wise-and-tax.md](../../features/lite-reports/06-day-wise-and-tax.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-06-D01 | LRP-06 | Reports (Lite reports) | View the Day-wise Sales and Tax reports: happy path | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `day-wise-sales` with `from` = today − 6 | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | 7 `days` oldest first; today { orders 3, gross_sales "1880.00", discount "40.00", taxable_value "1840.00", cgst "46.00", sgst "46.00", rounding "-4.00", total_revenue "1928.00", cash "1350.00", upi "578.00" }; other days zeros; `total` equals today | — | Functional (happy path) | High |
| LRP-06-D02 | LRP-06 | Reports (Lite reports) | View the Day-wise Sales and Tax reports: happy path | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `tax` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `summary` { "1840.00", "46.00", "46.00", "92.00" }; `by_rate` one row (rate "5.00"); `by_day` one row; `total` equals `summary` | — | Functional (happy path) | High |
| LRP-06-D03 | LRP-06 | Reports (Lite reports) | View the Day-wise Sales and Tax reports: Business rule (LRP-D12) | Caller and fixtures as in the shared setup above | See Test Input | RATES-2; `tax` 7 days | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `by_rate` rows "0.00" (1 order, taxable from that order, gst "0.00") and "5.00"; the 0 % order counts in `summary.taxable_value` | — | Functional (business rule) | Medium |
| LRP-06-D04 | LRP-06 | Reports (Lite reports) | View the Day-wise Sales and Tax reports: Business rule | Caller and fixtures as in the shared setup above | See Test Input | One order with `taxAmount` 0.05 | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | cgst "0.03", sgst "0.02", total_gst "0.05" | — | Functional (business rule) | Medium |

## LRP-07 — View the Item-wise and Category-wise Sales reports

Use case: [07-items-and-categories.md](../../features/lite-reports/07-items-and-categories.md) · Source of these rows: [07-items-and-categories.developer.md](../../features/lite-reports/test-cases/07-items-and-categories.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [07-items-and-categories.md](../../features/lite-reports/07-items-and-categories.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-07-D01 | LRP-07 | Reports (Lite reports) | View the Item-wise and Category-wise Sales reports: — ; isolation | Caller and fixtures as in the shared setup above | See Test Input | DAY-A and DAY-B; `item-wise-sales` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `items` ranks 1–3 as in AC1, `revenue_percent` "66.49" / "31.91" / "1.60"; `gross_sales` "1880.00"; `has_more` false; no REST-B items | — | Restaurant isolation | Critical |
| LRP-07-D02 | LRP-07 | Reports (Lite reports) | View the Item-wise and Category-wise Sales reports: Input validation | Caller and fixtures as in the shared setup above | See Test Input | ITEMS-25; `page` 2; then `page` 0, `page` "a"; then `all` true | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Page 2: 5 items, `has_more` false (page size 20, LRP-Q8 decided 2026-12-09). `page` 0 / "a": 422 `The page field must be at least 1.` / `The page field must be an integer.` `all`: 25 items | — | Input validation | Medium |
| LRP-07-D03 | LRP-07 | Reports (Lite reports) | View the Item-wise and Category-wise Sales reports: happy path | Caller and fixtures as in the shared setup above | See Test Input | DAY-A; `category-wise-sales` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Starters, Mains, Drinks by revenue, each `items_sold` 1, with `items`; `total` { items_sold 3, qty 9, revenue "1880.00" } | — | Functional (happy path) | High |
| LRP-07-D04 | LRP-07 | Reports (Lite reports) | View the Item-wise and Category-wise Sales reports: Business rule (LRP-Q3) | Caller and fixtures as in the shared setup above | See Test Input | ITEM-MOVED; yesterday | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | The item is under its current category, Mains (decided 2026-12-09) | — | Functional (business rule) | Medium |
| LRP-07-D05 | LRP-07 | Reports (Lite reports) | View the Item-wise and Category-wise Sales reports: Business rule | Caller and fixtures as in the shared setup above | See Test Input | An item sold today, then its category deleted | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | A category row with `categoryId` null and `name` null | — | Functional (business rule) | Medium |

## LRP-08 — View the Discount Report

Use case: [08-discount-report.md](../../features/lite-reports/08-discount-report.md) · Source of these rows: [08-discount-report.developer.md](../../features/lite-reports/test-cases/08-discount-report.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [08-discount-report.md](../../features/lite-reports/08-discount-report.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-08-D01 | LRP-08 | Reports (Lite reports) | View the Discount Report: — ; isolation | Caller and fixtures as in the shared setup above | See Test Input | DAY-A and a discounted DAY-B order; `discount` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `summary` { total_discount "40.00", discounted_orders 1, total_orders 3, avg_discount "40.00", discount_percent_of_gross "2.13" }; `orders` one row { orderNumber, created_at (IST), channel "TAKEAWAY", gross_bill "400.00", discount_amount "40.00", discount_percent "10.00", bill_after_discount "360.00" }; no REST-B order | — | Restaurant isolation | Critical |
| LRP-08-D02 | LRP-08 | Reports (Lite reports) | View the Discount Report: happy path | Caller and fixtures as in the shared setup above | See Test Input | DISC-25; `page` 1, then 2 | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Newest first; `has_more` true then false (page size 20, LRP-Q8 decided 2026-12-09) | — | Functional (happy path) | High |
| LRP-08-D03 | LRP-08 | Reports (Lite reports) | View the Discount Report: happy path | Caller and fixtures as in the shared setup above | See Test Input | PAID-D1 only | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | `summary` zeros with `total_orders` 1; `orders` [] | — | Functional (happy path) | High |

## LRP-09 — Download a report

Use case: [09-download-a-report.md](../../features/lite-reports/09-download-a-report.md) · Source of these rows: [09-download-a-report.developer.md](../../features/lite-reports/test-cases/09-download-a-report.developer.md)

**Shared setup and terms (copied from the source file):**

> Use case: [09-download-a-report.md](../../features/lite-reports/09-download-a-report.md). Contract: [api-contract.md](../../features/lite-reports/api-contract.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | API / Endpoint | Test Input | Execution Steps | Expected API Response | Expected System Behavior | Security Category | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LRP-09-D01 | LRP-09 | Reports (Lite reports) | Download a report: happy path | Caller and fixtures as in the shared setup above | See Test Input | App CSV writer (unit test in the app, `__tests__/`) given DAY-A's `day-wise-sales` response | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Output: a header row; money as `"1928.00"`; every field quoted; one row per day plus Total | — | Functional (happy path) | High |
| LRP-09-D02 | LRP-09 | Reports (Lite reports) | Download a report: Injection | Caller and fixtures as in the shared setup above | See Test Input | App CSV writer given items `=HYPERLINK("x")`, `+1`, `-1`, `@a` and `Tikka, Paneer` | Send the request in Test Input to the endpoint named there; compare status and body with Expected API Response; then check Expected System Behavior. | Cells `"'=HYPERLINK(""x"")"`, `"'+1"`, `"'-1"`, `"'@a"`, `"Tikka, Paneer"` | — | Injection / encoding | Medium |
