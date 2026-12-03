# 16 — Floor & Room Management

**Screens:** Floor Management, Room Management.

**Use cases:** ROOM-01, ROOM-02 · **Test cases:** [developer](../../Frontend-Test-Cases/16-Floor-and-Room-Management/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/16-Floor-and-Room-Management/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `FloorManagementScreen`, `RoomManagementScreen` | Drawer `Setup` → `Hospitality` (Room Service on) | `Setup` → list | ✓ | — | — | ROOM |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [ROOM-01](../../features/rooms/01-manage-floors.md) | Manage floors | O | Floor Management | Floors with room counts. | 9 | 16 |
| [ROOM-02](../../features/rooms/02-manage-rooms.md) | Manage rooms | O | Room Management | Rooms per floor with capacity. | 8 | 19 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-ROOM-01 | Floor and Room Management (shown only when Room Service is on). Room capacity must be a number. | O | In app; capacity ≥ 1 since 2026-12-03 (ROOM-D3 fixed) | [ROOM-01](../../features/rooms/01-manage-floors.md), [ROOM-02](../../features/rooms/02-manage-rooms.md) |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Floor Management | Floor name | Required | `Floor name is required` | ROOM-01 | [ROOM ui-ux](../../features/rooms/ui-ux.md) |
| Room Management | Room name; Capacity | Required; digits only; ≥ 1 | `Room name is required` · `Capacity is required` · `Must be a number` · `Capacity must be at least 1` | ≥ 1: `The capacity field must be at least 1.`; duplicate on the floor: `Room name already exists.` (ROOM-D3) | ROOM-02 |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Floor Management | `POST /api/rooms/getFloorDetails`, `POST /api/rooms/floorSave` | T | Open; save, switch | owner | [ROOM](../../features/rooms/api-contract.md) |
| Room Management; room grid | `POST /api/rooms/getRoomsDetails`, `POST /api/rooms/roomSave` | T | Open, floor change; save, switch, occupy | owner; grid: owner, waiter | ROOM |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

None specific to these screens.
