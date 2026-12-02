# 15 — Zone & Table Management

**Screens:** Zone Management, Table Management.

**Use cases:** TBL-01, TBL-02 · **Test cases:** [developer](../../Frontend-Test-Cases/15-Zone-and-Table-Management/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/15-Zone-and-Table-Management/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `ZoneManagementScreen`, `TableConfigScreen` | Drawer `Setup` → `Dine-in` | Rail `Setup` → list | ✓ | — | — | TBL |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [TBL-01](../../features/tables/01-manage-zones.md) | Manage zones | O | Zone Management | List, add, rename, switch zones. | 10 | 17 |
| [TBL-02](../../features/tables/02-manage-tables.md) | Manage tables | O | Table Management | Tables per zone with capacity. | 11 | 20 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-TBL-01 | Zone Management: list, add, rename and switch zones on or off (switching a zone off switches its tables off). | O | In app; duplicate names *Target* TBL-D2 | [TBL-01](../../features/tables/01-manage-zones.md) |
| FR-TBL-02 | Table Management: tables per zone with capacity ≥ 1; add, edit, switch on or off. | O | In app | [TBL-02](../../features/tables/02-manage-tables.md) |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Zone Management | Zone name | Required | `Zone name is required` | Duplicate: target `Zone name already exists.` (TBL-D2) | [TBL ui-ux](../../features/tables/ui-ux.md) |
| Table Management | Table name; Capacity | Name required; capacity required, digits only, ≥ 1 | `Table name is required` · `Capacity is required` · `Must be a number` · `Capacity must be at least 1` | Duplicate in zone: `Table name already exists.` | TBL-02 |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Zone Management | `POST /api/tables/getTablesZoneDetails` | T | Open, refresh | owner (read: owner, waiter) | [TBL](../../features/tables/api-contract.md) |
| Zone Management — add / rename / switch | `POST /api/tables/ZoneSave` | T | Save, switch | owner | TBL |
| Table Management | `POST /api/tables/getTablesDetails` | T | Open, zone change | owner (read: owner, waiter) | TBL |
| Table Management — add / edit / switch; table grid occupy / leave | `POST /api/tables/tableSave` | T | Save, switch, `Ready to Occupy`, leave | owner; occupy / leave: owner, waiter | TBL, [ORD](../../features/orders/api-contract.md) |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

None specific to these screens.
