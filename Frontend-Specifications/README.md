# Frontend specifications — POS Lite app, by screen feature

The frontend view of WhizEats POS Lite, split into **one folder per screen feature** of the POS app (each folder's `README.md` is that feature's spec) (`POS_APP`). Each spec says, for its screens: who reaches them, the use cases, the functional requirements, the workflow, the field validation, the API calls, what it waits for from the server, and the open questions. Each feature's test cases are in the matching folder under [../Frontend-Test-Cases/](../Frontend-Test-Cases/README.md).

These files **collect and link**: each `features/<feature>/` folder remains the source of truth for exact screen texts (`ui-ux.md`), the API contract and decisions. The five new frontend use cases (FE-01 … FE-05) are specified in full only here, in the feature they belong to.

## Screen features

| # | Feature | Screens | Use cases | Dev | Tester |
|---|---|---|---|---|---|
| 00 | [Frontend architecture](./00-Frontend-Architecture/README.md) (all screens) | — | — | — | — |
| 01 | [App start & version check](./01-App-Start-and-Version-Check/README.md) | Splash, Update Required / Unable to connect | CFG-01, FE-01, FE-09 | 20 | 13 |
| 02 | [Login, PIN & session](./02-Login-and-Session/README.md) | Login, Forgot PIN, Change PIN, Logout | AUTH-01 … 06 | 84 | 66 |
| 03 | [Restaurant registration & approval](./03-Registration-and-Approval/README.md) | Restaurant Profile (onboarding), Pending approval | ONB-01, 02 | 23 | 30 |
| 04 | [App shell: role menus, connection banner & errors](./04-App-Shell-Navigation-and-Errors/README.md) | Drawer, nav rail, order panel, banner, toasts | FE-02, FE-03, FE-05 | 14 | 25 |
| 05 | [Home, Dine In & Room Service grids](./05-Home-and-Table-Room-Selection/README.md) | Home, table grid, room grid | ORD-01 | 9 | 8 |
| 06 | [Ordering menu, cart & KOT](./06-Menu-Cart-and-KOT/README.md) | Menu, Cart, KOT sheet / banner | ORD-02 … 04 | 40 | 17 |
| 07 | [Bill Breakdown & Bill Payment](./07-Bill-and-Payment/README.md) | Bill Breakdown, Bill Payment | BILL-01 … 03, FE-06, FE-07, FE-08 | 41 | 18 |
| 08 | [Kitchen Orders & Chef Dashboard](./08-Kitchen/README.md) | KOT screen, Chef Dashboard | KITCH-01 … 03 | 36 | 16 |
| 09 | [Waiter Dashboard & Ready Orders](./09-Waiter-Dashboard-and-Ready-Orders/README.md) | Ready Orders, Waiter Dashboard | WAIT-01 … 03 | 33 | 13 |
| 10 | [Delivery board](./10-Delivery-Board/README.md) | Delivery Orders | DLV-01, 02 | 24 | 9 |
| 11 | [Order History](./11-Order-History/README.md) | Live, History, filters | HIST-01 … 03 | 31 | 18 |
| 12 | [Reports (Lite reports)](./12-Owner-Dashboard-Reports/README.md) | Reports list, 9 report pages (replaced the Owner Dashboard 2026-12-09) | LRP-01 … 09 | 40 | 53 |
| 13 | [Profile (restaurant settings)](./13-Profile-Restaurant-Settings/README.md) | Profile | RST-01, 02 | 40 | 32 |
| 14 | [User Management](./14-User-Management/README.md) | User Management, Add Staff | STAFF-01 … 03 | 45 | 26 |
| 15 | [Zone & Table Management](./15-Zone-and-Table-Management/README.md) | Zone / Table Management | TBL-01, 02 | 37 | 21 |
| 16 | [Floor & Room Management](./16-Floor-and-Room-Management/README.md) | Floor / Room Management | ROOM-01, 02 | 35 | 17 |
| 17 | [Category & Item Management](./17-Category-and-Item-Management/README.md) | Category / Item Management | MENU-01, 02 | 38 | 20 |
| 18 | [Printer settings & printing](./18-Printer-and-Printing/README.md) | Printer, every Print button | PRN-01 … 03 | 0 | 45 |
| 19 | [How to Setup](./19-How-to-Setup/README.md) | How to Setup | FE-04 | 0 | 5 |
| | **Total** | | 49 use cases | **579** | **396** |

Shared across features: [End-to-end flows](../Frontend-Test-Cases/End-to-End-Test-Cases.md) · [Security & negative index](../Frontend-Test-Cases/Security-and-Negative-Test-Cases.md) · [Review: gaps, open questions, change log](../Frontend-Review/Frontend-Gap-Analysis.md).

## Status values

Used in section 3 (*Functional requirements*) of every feature file:

| Status | Meaning |
|---|---|
| **In app** | The app does this today and the server supports it. |
| **In app; server *To fix* `<ID>`** | The app's side is done, but a server fault blocks or weakens it until decision `<ID>` is fixed. Tests assert the target. |
| **Target `<ID>`** | Neither side does it fully yet. The decision defines the target. |
| **New (FE-n)** | In the app, but no feature spec covered it before 2026-12-02. Specified in full in the feature file. |
| **Not in app** | Asked for in the brief but not in the app. Listed as a gap only (decided 2026-12-02): [gap analysis §4](../Frontend-Review/Frontend-Gap-Analysis.md#4-requested-areas-that-the-app-does-not-have). |

**Roles:** O = owner, W = waiter, C = chef. **Auth** (section 6): P = public, no token; T = token + tenant. "Roles (target)" = who may call the endpoint once X-D1 is fixed; today any signed-in user can.

**Not tied to one screen:** FR-INV-01 *Inventory / stock*: not in app (gap §4).

**Verified against:** app `POS_APP` branch `kot`, v1.0.7, commit `191faee`; specs commit `71a27a7` (branch `backend`); 2026-12-02. **Scope:** the POS app only; the super-admin web panel and public QR ordering stay in their feature specs.

**When the app changes:** update the owning `features/` spec first, then the screen feature file here and its test folder, then log it in [Documentation-Change-Log.md](../Frontend-Review/Documentation-Change-Log.md).
