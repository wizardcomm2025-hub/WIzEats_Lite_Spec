# 05 — Home, Dine In table grid & Room Service grid

**Screens:** Home (order channels), Dine In table grid, Room Service room grid.

**Use cases:** ORD-01 · **Test cases:** [developer](../../Frontend-Test-Cases/05-Home-and-Table-Room-Selection/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/05-Home-and-Table-Room-Selection/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `Home` (order channels) | Drawer `Home` | Rail `Home` | ✓ (start) | ✓ (start) | — | ORD-01 |
| `Order` (Dine In table grid) | Home `DINE IN` | Rail `Tables` | ✓ | ✓ | — | ORD-01 |
| `RoomOrderScreen` (room grid) | Home `ROOM SERVICE` | Home tile | ✓ | ✓ | — | ORD-01 |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [ORD-01](../../features/orders/01-choose-channel-and-table.md) | Choose a channel and a table | O, W | Home, table / room grid | One tile per active channel; pick and occupy a table or room. | 8 | 9 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-POS-01 | Home shows one tile per **active** channel: `DINE IN` always; `TAKEAWAY`, `ROOM SERVICE`, `DELIVERY` when switched on. | O, W | In app | [ORD-01](../../features/orders/01-choose-channel-and-table.md) |
| FR-POS-02 | Dine In: pick a zone, filter tables by status (`Available` / `Occupied` / `Ordered`), occupy a free table, open a running order from its table, leave an occupied table with no order. Grid refreshes every 30 s. | O, W | In app (ORD-D2 fixed) | [ORD-01](../../features/orders/01-choose-channel-and-table.md) |
| FR-POS-03 | Room Service: the same grid for rooms by floor. | O, W | In app | [ORD-01](../../features/orders/01-choose-channel-and-table.md) |

## 4. Workflow

### W6. Room-service order

As W4 with `ROOM SERVICE`, a floor picker and rooms. Only when Room Service is on and rooms exist. Spec: [ORD-01](../../features/orders/01-choose-channel-and-table.md), [ROOM](../../features/rooms/).

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Table Management — add / edit / switch; table grid occupy / leave | `POST /api/tables/tableSave` | T | Save, switch, `Ready to Occupy`, leave | owner; occupy / leave: owner, waiter | TBL, [ORD](../../features/orders/api-contract.md) |
| Room Management; room grid | `POST /api/rooms/getRoomsDetails`, `POST /api/rooms/roomSave` | T | Open, floor change; save, switch, occupy | owner; grid: owner, waiter | ROOM |

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Home | `POST /api/orders/getOrderChannels` | T | Open, return | owner, waiter | ORD |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

None specific to these screens.
