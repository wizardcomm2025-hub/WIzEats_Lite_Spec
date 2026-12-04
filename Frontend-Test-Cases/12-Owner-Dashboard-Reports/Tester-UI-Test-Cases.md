# 12 — Owner Dashboard (reports): tester UI test cases

**Screens:** Dashboard (Analytics). · **Spec:** [12-Owner-Dashboard-Reports](../../Frontend-Specifications/12-Owner-Dashboard-Reports/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **10 cases**

> Copied from `features/*/test-cases/` at spec commit `404f820`, re-synced 2026-12-04 for the ORD-D3 app fix and the DLV, KITCH and WAIT app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## RPT-01 — View the dashboard

Use case: [01-view-dashboard.md](../../features/reports/01-view-dashboard.md) · Source of these rows: [01-view-dashboard.tester.md](../../features/reports/test-cases/01-view-dashboard.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-view-dashboard.md](../../features/reports/01-view-dashboard.md). Screen text: [ui-ux.md §1](../../features/reports/ui-ux.md#1-dashboard). Fixtures: [README.md](../../features/reports/test-cases/README.md#fixtures).
> Signed in as OWN-A; drawer `Analytics` → `Dashboard` (phone) or rail `Dashboard` (tablet).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| RPT-01-T01 | RPT-01 | Owner Dashboard (reports) | AC1 | As in the shared setup above | `Paneer Tikka`, `Today` | Send a Takeaway KOT `Paneer Tikka` × 2 from the app (don't pay). Open the Dashboard (`Today`). | `Total Revenue ₹0`, `Total Orders 0`, `Avg Order Value ₹0.00`, `Table Turnover Rate 0.0x`; `No Payments Yet`; `No Channel Data`; Top Selling `No Sales Data`. | High |
| RPT-01-T02 | RPT-01 | Owner Dashboard (reports) | AC3 | As in the shared setup above | `Yesterday`, `Today` | Tap `Yesterday`, then `Today`. | `Yesterday`: `Loading analytics data...`, then Top Selling `No Sales Data` (no orders yesterday). Back on `Today`: T01's figures again. | High |
| RPT-01-T03 | RPT-01 | Owner Dashboard (reports) | AC2 | As in the shared setup above | Fixtures in the shared setup | Pay T01's order in the app (BILL 02): CASH, received ₹600. Pull down on the Dashboard. | `Total Revenue ₹525.00`, `Total Orders 1`, `Avg Order Value ₹525.00`; Revenue Breakdown Cash 525 (100 %), UPI 0; Top Selling `Paneer Tikka` `2 units sold`; Order Channels: Takeaway 100 %. | High |
| RPT-01-T04 | RPT-01 | Owner Dashboard (reports) | Owner only | As in the shared setup above | Fixtures in the shared setup | Sign in as WTR-A; open the drawer (phone) / look at the rail (tablet). | No `Analytics` group, and the waiter `Dashboard` opens the waiter dashboard (WAIT), not this one. (The API refusal is RPT-01-D09.) | Medium |

## RPT-02 — See revenue and order trends

Use case: [02-see-trends.md](../../features/reports/02-see-trends.md) · Source of these rows: [02-see-trends.tester.md](../../features/reports/test-cases/02-see-trends.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-see-trends.md](../../features/reports/02-see-trends.md). Screen text: [ui-ux.md §1](../../features/reports/ui-ux.md#1-dashboard). Fixtures: [README.md](../../features/reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on the Dashboard.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| RPT-02-T01 | RPT-02 | Owner Dashboard (reports) | AC1 | As in the shared setup above | `Daily`, `Weekly`, `Monthly` | No paid orders this year. Scroll to the trends; tap `Daily`, `Weekly`, `Monthly`. | Revenue Trend: `No Data Available` · `Transactions will appear here once recorded.`; Order Trend: `No Order Data` · `Order trends will appear here once orders are placed.` — for all three. | High |
| RPT-02-T02 | RPT-02 | Owner Dashboard (reports) | AC2 / AC3 | As in the shared setup above | `Daily`, `Weekly`, `Monthly` | Pay one order today in the app. Pull down; tap `Daily`, `Weekly`, `Monthly`. | `Daily`: one point for today's day name; `Weekly`: one point `Week <CEIL(day/7)>`; `Monthly`: one point for this month; each with the order's revenue and 1 order. | High |

## RPT-03 — Export the report

Use case: [03-export-report.md](../../features/reports/03-export-report.md) · Source of these rows: [03-export-report.tester.md](../../features/reports/test-cases/03-export-report.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-export-report.md](../../features/reports/03-export-report.md). Screen text: [ui-ux.md §2](../../features/reports/ui-ux.md#2-export-toasts). Fixtures: [README.md](../../features/reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on an Android device; Dashboard → `Export Report (CSV)` at the bottom. Open the files from the device's Downloads folder.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| RPT-03-T01 | RPT-03 | Owner Dashboard (reports) | AC1, AC3 | As in the shared setup above<br>**Fails until RPT-D1 is fixed** — expected result is the target<br>**Fails until RPT-D3 is fixed** — expected result is the target | `Paneer Tikka`, `Export Report (CSV)` | Today: send a Takeaway KOT `Paneer Tikka` × 2 (don't pay); send and pay another (CASH). Tap `Export Report (CSV)`. | Toast `Files saved to Downloads folder`. `reports_<n>.csv`: `"Item Name","Quantity","Total"` and `"Paneer Tikka","2","500.00"`. `orders_<n>.csv`: two rows (paid and unpaid), with hex order IDs and IST times. (Today: unquoted, and `Paneer Tikka,4,1000.00`.) | High |
| RPT-03-T02 | RPT-03 | Owner Dashboard (reports) | AC2 | As in the shared setup above | `Export Report (CSV)` | On a restaurant with no orders today, tap `Export Report (CSV)`. | Toast `No data available`; no new file. | High |
| RPT-03-T03 | RPT-03 | Owner Dashboard (reports) | Alt | As in the shared setup above<br>**Fails until RPT-D3 is fixed** — expected result is the target | Fixtures in the shared setup | Sell and pay ITEM-COMMA and ITEM-FORMULA today. Export; open both CSVs in a spreadsheet. | `Tikka, Paneer` stays in one cell; `=1+1` shows as text (with a leading apostrophe), not 2. (Today: the comma row splits into four columns; `=1+1` shows 2.) | Medium |
| RPT-03-T04 | RPT-03 | Owner Dashboard (reports) | AC4 | As in the shared setup above<br>**Fails until RPT-D3 is fixed** — expected result is the target | `orders_<n>.csv` | Pay ORDER-1050 in the app today. Export; open `orders_<n>.csv` in a spreadsheet. | ORDER-1050's row has 5 columns, `Grand Total` 1050.00. (Today: `1,050.00` splits into two columns and shifts the rest.) | High |
