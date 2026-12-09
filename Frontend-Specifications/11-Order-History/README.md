# 11 — Order History

**Screens:** Order History (Live, History), filter sheet, date range.

**Use cases:** HIST-01, HIST-02, HIST-03 · **Test cases:** [developer](../../Frontend-Test-Cases/11-Order-History/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/11-Order-History/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `OrderHistoryScreen` | Owner: drawer `Analytics` → `Order History`; waiter: `Operations` → `Order History` | Rail `Orders` | ✓ | ✓ | — | HIST |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [HIST-01](../../features/order-history/01-see-live-orders.md) | See live orders | O, W | Order History — Live | Running orders with a `Bill Payment` button (Bill Payment has the discount entry when the switch is on: [FE-08](../07-Bill-and-Payment/README.md#fe-08--discount-on-bill-payment-opened-from-order-history-phone)). | 6 | 10 |
| [HIST-02](../../features/order-history/02-see-past-orders.md) | See past orders | O, W | Order History — History | Paid orders, 10 a page, with `Print Bill No. <n>`. | 5 | 13 |
| [HIST-03](../../features/order-history/03-filter-and-search.md) | Filter and search | O, W | Order History | Date range, channel, payment mode; search by number or amount. | 7 | 8 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-ORD-05 | Order history: `Live` (running) and `History` (settled) tabs, channel filter, date range, search by number or amount; open a live order's bill; reprint a past bill. | O, W | In app (HIST-D2 … D5 fixed; since 2026-12-09 Live has the same date chips, filter sheet and paging as History — HIST-D5) | [HIST](../../features/order-history/) |

## 4. Workflow

### W10. Order history and reprint

Order History → `Live` (running orders, open a bill) or `History` (settled) → filter by channel, payment mode or date range (both tabs, default `Today`), search → open an order → `Print Bill No. <n>`. Spec: [HIST](../../features/order-history/), [PRN-03](../../features/printer/03-print-bill-or-kot.md).

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Order History — dates | Start / end | Both needed | toast `Pick both a start and an end date.` | HIST-03 | [HIST ui-ux](../../features/order-history/ui-ux.md) |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Order History — Live | `POST /api/orders/orderHistoryLive` (the same body as History, paged — HIST-D5) | T | Open, tab switch, focus, pull, scroll to the end | owner, waiter | [HIST](../../features/order-history/api-contract.md) |
| Order History — History | `POST /api/orders/orderHistory` | T | Open, tab switch, filter, search, pull | owner, waiter | HIST |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

None specific to these screens.
