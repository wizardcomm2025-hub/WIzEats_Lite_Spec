# 12 — Reports (Lite reports)

**Screens:** Reports list, the 9 report pages, the `Download as` and order-detail sheets.

**Use cases:** LRP-01 … LRP-09 · **Test cases:** [developer](../../Frontend-Test-Cases/12-Owner-Dashboard-Reports/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `dev_spec`, commit `25d6a1e` (2026-12-09).

**Replaced 2026-12-09.** Until 2026-12-09 this folder described the Owner Dashboard (`AnalyticsScreen`, [RPT-01 … 03](../../features/reports/README.md)). The app replaced it with the Lite reports ([LRP](../../features/lite-reports/README.md)) in commit `25d6a1e`. The folder keeps its name so links stay valid.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `ReportsScreen` (Reports list) | Drawer `Analytics` → `Reports` | Rail `Reports`; list on the left, the report on the right (Sales Summary first) | ✓ | — | — | [LRP-01](../../features/lite-reports/01-open-reports-list.md) |
| `ReportDetailScreen` (one report) | Tap a report row (full screen) | — (shown beside the list) | ✓ | — | — | [LRP-02 … 09](../../features/lite-reports/README.md#use-cases) |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [LRP-01](../../features/lite-reports/01-open-reports-list.md) | Open the Reports list | O | Reports | 9 reports in 4 sections; one request per report choice on a tablet. | 8 | 1 |
| [LRP-02](../../features/lite-reports/02-pick-a-date-range.md) | Pick a date range | O | Any report | `Today` / `7 days` / `15 days` / `30 days` / `Custom`; range line; loading, empty and error states. | 7 | 12 |
| [LRP-03](../../features/lite-reports/03-sales-summary.md) | View the Sales Summary | O | Sales Summary | KPI cards, collections, channels, tax and discount, top selling, trends. | 7 | 4 |
| [LRP-04](../../features/lite-reports/04-sales-trend.md) | View the Sales Trend Report | O | Sales Trend | Revenue and order charts, `Daily` / `Weekly` / `Monthly`. | 6 | 5 |
| [LRP-05](../../features/lite-reports/05-payments-and-channels.md) | View the Payment Mode and Order Channel reports | O | Payment Mode, Order Channel | Cash, UPI and split; one row per channel. | 5 | 4 |
| [LRP-06](../../features/lite-reports/06-day-wise-and-tax.md) | View the Day-wise Sales and Tax reports | O | Day-wise, Tax | One row per day; GST split into CGST and SGST. | 5 | 4 |
| [LRP-07](../../features/lite-reports/07-items-and-categories.md) | View the Item-wise and Category-wise reports | O | Item-wise, Category-wise | Items ranked by quantity; categories as expandable rows (LRP-D16). | 4 | 5 |
| [LRP-08](../../features/lite-reports/08-discount-report.md) | View the Discount Report | O | Discount | Discounted orders; a row opens the order in a sheet. | 4 | 3 |
| [LRP-09](../../features/lite-reports/09-download-a-report.md) | Download a report | O | Any report | PDF or CSV to Downloads as `<report>_<from>_<to>`. | 7 | 2 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-RPT-01 | Reports: 9 reports in 4 sections; one page template (back, name, download; chips `Today` / `7 days` / `15 days` / `30 days` / `Custom`, no `Yesterday`; range line; skeleton, `Updating…`, empty and error states); each report opens on `Today`; PDF (A4) and CSV (RFC 4180, formula-safe) downloads to Downloads. | O | In app (LRP-D1 … D13 fixed in code 2026-12-09; accepted differences LRP-D14 … D18). Replaced the Owner Dashboard (RPT) | [LRP](../../features/lite-reports/) |

## 4. Workflow

### W11. Owner reports

Drawer `Analytics` → `Reports` (tablet: rail `Reports`) → pick a report → date chip or `Custom` → figures, tables and charts → `View report ›` (keeps the range) → download (`Download as` `PDF` / `CSV` on Payment Mode, Order Channel and Tax) → toast `File saved to Downloads folder`. Spec: [LRP](../../features/lite-reports/).

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Any report — `Custom` | Start / end | Both needed; no future dates; at most 366 days (LRP-Q7) | `Pick both a start and an end date.` | 422 (LRP-02) | [LRP ui-ux](../../features/lite-reports/ui-ux.md#3-report-page-template) |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Any report | `POST /api/reports/{report}` (9 slugs) with `from` / `to` | T | Open, chip, `Custom`, pull, `Retry`, `Load More` | owner | [LRP](../../features/lite-reports/api-contract.md) |
| Discount — order detail | `POST /api/orders/orderHistory` (the order's number, on its day) | T | Tap a row | owner | [HIST](../../features/order-history/api-contract.md) |

The app no longer calls the six old `POST /api/reports/*` endpoints (since 2026-12-09); they can be removed.

## 7. Waiting on the server

The LRP API is built but not committed yet (2026-12-08). LRP-Q6 (where files are made) is open; the app makes them today.

## 8. Open questions

LRP-Q5 (80 mm print) and LRP-Q6 (where files are made), to be addressed later ([README](../../features/lite-reports/README.md#cross-cutting-open-questions)).
