# 11 — Order History: tester UI test cases

**Screens:** Order History (Live, History), filter sheet, date range. · **Spec:** [11-Order-History](../../Frontend-Specifications/11-Order-History/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **18 cases**

> Copied from `features/*/test-cases/` at spec commit `2c834ed`, re-synced 2026-12-09 for the HIST-D2 and RPT-D3 app fixes and HIST-D5 (server and app) (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## HIST-01 — See live orders

Use case: [01-see-live-orders.md](../../features/order-history/01-see-live-orders.md) · Source of these rows: [01-see-live-orders.tester.md](../../features/order-history/test-cases/01-see-live-orders.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-see-live-orders.md](../../features/order-history/01-see-live-orders.md). Screen text: [ui-ux.md](../../features/order-history/ui-ux.md). Fixtures: [README.md](../../features/order-history/test-cases/README.md#fixtures).
> Signed in as WTR-A; Order History from the drawer (phone) or the `Orders` rail button (tablet). Filters at their defaults (`Today`).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| HIST-01-T01 | HIST-01 | Order History | AC1 | As in the shared setup above | `Paneer Tikka` | Send a Takeaway KOT (`Paneer Tikka` × 2). Open Order History. | `Live` tab selected; the order listed first: `Order No. <number>`, `Pending`, `Takeaway · 2 items`, `₹500.00` `SUB TOTAL`, button `Bill Payment`. The `Live` tab count includes it. | High |
| HIST-01-T02 | HIST-01 | Order History | AC1 | As in the shared setup above | Fixtures in the shared setup | Tap the card. | Expands: `Paneer Tikka`, `₹250.00 × 2`, `₹500.00`; `Sub Total ₹500.00`; note `Tax and round-off are added when the bill is generated.` | High |
| HIST-01-T03 | HIST-01 | Order History | AC2 | As in the shared setup above | Fixtures in the shared setup | Generate the bill for that order (share it from Bill Payment, BILL 01). Back in Order History, pull down. | Card shows `Bill generated` next to `Pending`, and still `₹500.00` `SUB TOTAL` (accepted). | High |
| HIST-01-T04 | HIST-01 | Order History | AC6 (BILL-D2 fixed) | As in the shared setup above | `Bill Payment` | Tap `Bill Payment`. | Button shows `Loading Bill…`, then Bill Payment opens for that order. | High |
| HIST-01-T05 | HIST-01 | Order History | AC5 (HIST-D5 fixed 2026-12-09) | As in the shared setup above | `Live` | With ORDER-OLD prepared, open `Live`. Tap `30 days`. Then open `Filters`. | On `Today` the date chips show and only today's running orders are listed; ORDER-OLD is not. On `30 days` the older running orders are listed too, each with its date and time: ORDER-OLD with yesterday's (on the 2026-12-09 test data, also for example ALQGMO/2 from 3 Dec and ALQGMO/9 from 2 Dec). The sheet has `Order Channel`, `Payment Mode` and `Date Range`, subtitle `Narrow the list by channel and date range.` | High |
| HIST-01-T06 | HIST-01 | Order History | AC3 | As in the shared setup above | `Live` | Pay T01's order in the app (BILL 02). Pull down on `Live`. | The order is gone from `Live` and is at the top of `History`. | High |

## HIST-02 — See past orders

Use case: [02-see-past-orders.md](../../features/order-history/02-see-past-orders.md) · Source of these rows: [02-see-past-orders.tester.md](../../features/order-history/test-cases/02-see-past-orders.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-see-past-orders.md](../../features/order-history/02-see-past-orders.md). Screen text: [ui-ux.md](../../features/order-history/ui-ux.md). Fixtures: [README.md](../../features/order-history/test-cases/README.md#fixtures).
> Signed in as OWN-A; Order History → `History`.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| HIST-02-T01 | HIST-02 | Order History | AC3 | As in the shared setup above | Fixtures in the shared setup | No paid orders today (only running ones). | `No Past Orders` · `Settled and closed orders will appear here. Pull down to refresh.` | High |
| HIST-02-T02 | HIST-02 | Order History | AC1 | As in the shared setup above | Fixtures in the shared setup | With ORDER-PAID prepared, pull down. | Card: `Order No. <number>`, `Paid`, `<channel> · 2 items · <today's date> <time>` (IST), `₹525.00` `GRAND TOTAL`; no `Bill Payment` button. | High |
| HIST-02-T03 | HIST-02 | Order History | AC1 | As in the shared setup above | Fixtures in the shared setup | Tap the card. | Chip `CASH`; `Paneer Tikka ₹250.00 × 2`; `Sub Total ₹500.00`, `Tax ₹25.00`, `Change Returned ₹75.00`, `Grand Total ₹525.00`; button `Print Bill No. <n>`. | High |
| HIST-02-T04 | HIST-02 | Order History | AC2 | As in the shared setup above | Fixtures in the shared setup | With PAID-25 prepared, scroll to the end of the list (repeat until nothing more loads). | 25 paid orders in total (plus ORDER-PAID if present), each once; the tab count matches. | High |
| HIST-02-T05 | HIST-02 | Order History | AC4 (BILL-D2 fixed) | As in the shared setup above | `History` | Pay an order in the app (BILL 02); open `History`. | The order is first in the list with `Paid`, its time, and the payment chip(s). | High |
| HIST-02-T06 | HIST-02 | Order History | AC5, AC6; **Fails until HIST-D6 is fixed** | As in the shared setup above | ORDER-PAID; a paid order with a 10 % discount; one with a ₹52 discount on ₹500 | Open `History`; expand ORDER-PAID (₹500.00, tax ₹25.00 at 5 %). Then expand a paid order billed with a 10 % discount, and one billed with a ₹52 discount on ₹500 (BILL-02-T08). | `Tax (5%)` ₹25.00. `Discount (10%)` and `Discount (10.4%)`, each with its amount. | High |

## HIST-03 — Filter and search

Use case: [03-filter-and-search.md](../../features/order-history/03-filter-and-search.md) · Source of these rows: [03-filter-and-search.tester.md](../../features/order-history/test-cases/03-filter-and-search.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-filter-and-search.md](../../features/order-history/03-filter-and-search.md). Screen text: [ui-ux.md §3](../../features/order-history/ui-ux.md#3-filter-sheet). Fixtures: [README.md](../../features/order-history/test-cases/README.md#fixtures) (ORDER-PAID, ORDER-UPI and one running order prepared today).
> Signed in as OWN-A; Order History.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| HIST-03-T01 | HIST-03 | Order History | AC1 | As in the shared setup above | `History`, `#<ORDER-PAID number's last digits>`, `₹525`, `CODE-B` | `History`: search `#<ORDER-PAID number's last digits>`; then `₹525`; then `CODE-B`. | First two: ORDER-PAID listed (others whose number contains those digits may show too); `CODE-B`: `No Past Orders`. | High |
| HIST-03-T02 | HIST-03 | Order History | AC2 | As in the shared setup above | `Live`, `zzz` | `Live`: search `zzz`. | `No Live Orders`. | High |
| HIST-03-T03 | HIST-03 | Order History | AC3 (HIST-D1 fixed) | As in the shared setup above | `Filters`, `Order Channel`, `Takeaway`, `Apply`, `Live`, `History`, `Reset` | `Filters` → `Order Channel` → `Takeaway` → `Apply`, on `Live` and on `History`. Then tap `Reset`. | Only Takeaway orders on each tab; no error toast. After `Reset` all orders return. | High |
| HIST-03-T04 | HIST-03 | Order History | AC3 (HIST-D1 fixed) | As in the shared setup above | `History`, `Filters`, `Dine In`, `Apply` | With a Dine In order paid today: `History` → `Filters` → `Dine In` → `Apply`. | Only the Dine In order. | High |
| HIST-03-T05 | HIST-03 | Order History | AC4 | As in the shared setup above | `History`, `Filters`, `UPI`, `Apply` | `History`: `Filters` → `UPI` → `Apply`. | ORDER-UPI listed; ORDER-PAID (cash) not. | High |
| HIST-03-T06 | HIST-03 | Order History | Alt | As in the shared setup above | `Filters`, `Custom`, `Apply` | `Filters` → `Custom` → pick only a start date → `Apply`. | Toast `Pick both a start and an end date.`; the sheet stays open. | Medium |
| HIST-03-T07 | HIST-03 | Order History | Alt | As in the shared setup above | `7 days` | Tap the `7 days` chip. | `Filters` badge shows 1; the list reloads; `Reset` appears. | Medium |
