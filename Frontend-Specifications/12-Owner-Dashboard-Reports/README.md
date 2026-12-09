# 12 — Owner Dashboard (reports)

**Screens:** Dashboard (Analytics).

**Use cases:** RPT-01, RPT-02, RPT-03 · **Test cases:** [developer](../../Frontend-Test-Cases/12-Owner-Dashboard-Reports/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `AnalyticsScreen` (Owner Dashboard) | Drawer `Analytics` → `Dashboard` | Rail `Dashboard` | ✓ | — | — | RPT |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [RPT-01](../../features/reports/01-view-dashboard.md) | View the dashboard | O | Dashboard | Figures for a period. | 4 | 14 |
| [RPT-02](../../features/reports/02-see-trends.md) | See revenue and order trends | O | Dashboard | Revenue and order charts: Daily / Weekly / Monthly. | 2 | 7 |
| [RPT-03](../../features/reports/03-export-report.md) | Export the report | O | Dashboard | Two CSV files to Downloads. | 4 | 9 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-RPT-01 | Owner Dashboard: `Today` / `Yesterday` / `7 Days` / `15 Days` / `30 Days`; revenue, orders, average value, table turnover; payments, channel split, top-selling items; trend chart; CSV export to Downloads. | O | In app (RPT-D1 … D3 fixed; CSV quoted since 2026-12-09) | [RPT](../../features/reports/) |

## 4. Workflow

### W11. Owner reports

Dashboard → period chips (`Today`, `Yesterday`, `7 Days`, `15 Days`, `30 Days`) → figures, payment split, channels, top sellers, trend → `Export Report (CSV)` → `Files saved to Downloads folder`. Spec: [RPT](../../features/reports/).

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Owner Dashboard | `POST /api/reports/dashboard-summary`, `/order-count-by-channel`, `/top-selling-items`, `/revenue-and-order-trend`, `/get-all-orders` | T | Open, period chip | owner | [RPT](../../features/reports/api-contract.md) |
| Owner Dashboard — export | `POST /api/reports/get-all-items` | T | `Export Report (CSV)` | owner | RPT |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

None specific to these screens.
