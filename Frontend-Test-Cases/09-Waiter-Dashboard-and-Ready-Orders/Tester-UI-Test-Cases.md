# 09 — Waiter Dashboard & Ready Orders: tester UI test cases

**Screens:** Ready Orders (Pickup / Delivered), Waiter Dashboard. · **Spec:** [09-Waiter-Dashboard-and-Ready-Orders](../../Frontend-Specifications/09-Waiter-Dashboard-and-Ready-Orders/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **13 cases**

> Copied from `features/*/test-cases/` at spec commit `9dd0122`, re-synced 2026-12-03 for the app fixes of STAFF, TBL, MENU, ROOM and RST (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## WAIT-01 — See ready orders

Use case: [01-see-ready-orders.md](../../features/waiter/01-see-ready-orders.md) · Source of these rows: [01-see-ready-orders.tester.md](../../features/waiter/test-cases/01-see-ready-orders.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-see-ready-orders.md](../../features/waiter/01-see-ready-orders.md). Screen text: [ui-ux.md §2](../../features/waiter/ui-ux.md#2-ready-orders). Fixtures: [README.md](../../features/waiter/test-cases/README.md#fixtures).
> WTR-A signed in; CHF-A on another device moves KOTs (KITCH), or a developer sets them Ready by SQL.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| WAIT-01-T01 | WAIT-01 | Waiter Dashboard & Ready Orders | AC1 | As in the shared setup above | `Operations`, `Ready Orders` | Phone: drawer → `Operations` → `Ready Orders`. REST-A has no Ready KOT. | `Ready Orders` · `Orders prepared by kitchen`, count bubble `0`; `Pickup` tab: `No Pending Pickups` · `Kitchen hasn't marked any orders as ready yet. New ones appear here automatically.` | High |
| WAIT-01-T02 | WAIT-01 | Waiter Dashboard & Ready Orders | AC1 | As in the shared setup above | `Ready` | Tablet: tap the `Ready` rail button. | Same screen as T01. | High |
| WAIT-01-T03 | WAIT-01 | Waiter Dashboard & Ready Orders | AC2 | As in the shared setup above<br>**Fails until WAIT-D1 is fixed** — expected result is the target | `Paneer Tikka`, `less spicy`, `Pickup` | Send a Dine In KOT on Table 1 (`Paneer Tikka` × 2, note `less spicy`); the chef marks it Ready (or a developer by SQL). Stay on `Pickup` for 20 s. | A green card appears by itself: `KOT #<kot number>`, `READY`, `Main Hall  ·  Table 1`, `Paneer Tikka` × 2, `📝 less spicy`, `Delivered to Customer`; count bubble `1`; `Pickup` badge `1`. (Today: still `No Pending Pickups`.) | High |
| WAIT-01-T04 | WAIT-01 | Waiter Dashboard & Ready Orders | AC2 | As in the shared setup above<br>**Fails until WAIT-D1 is fixed** — expected result is the target | `Pickup` | A second KOT (Takeaway) becomes Ready; pull down on `Pickup`. | Two cards, newest first; the Takeaway card's place is `Takeaway`; count `2`. | High |
| WAIT-01-T05 | WAIT-01 | Waiter Dashboard & Ready Orders | AC1 | As in the shared setup above | `Delivered` | Tap `Delivered` with nothing delivered today. | `No Deliveries Yet` · `Orders you deliver will appear here.` | High |

## WAIT-02 — Mark a KOT delivered

Use case: [02-mark-kot-delivered.md](../../features/waiter/02-mark-kot-delivered.md) · Source of these rows: [02-mark-kot-delivered.tester.md](../../features/waiter/test-cases/02-mark-kot-delivered.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-mark-kot-delivered.md](../../features/waiter/02-mark-kot-delivered.md). Screen text: [ui-ux.md §2](../../features/waiter/ui-ux.md#2-ready-orders). Fixtures: [README.md](../../features/waiter/test-cases/README.md#fixtures).
> WTR-A on DEV-1 (phone) and DEV-2 (tablet); a KOT made Ready first (01-T03). All cases need a ready card on screen, so they fail at the first step until KITCH-D1 and WAIT-D1 are fixed.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| WAIT-02-T01 | WAIT-02 | Waiter Dashboard & Ready Orders | AC1 | As in the shared setup above<br>**Fails until WAIT-D1 is fixed** — expected result is the target | `Pickup`, `Delivered to Customer`, `Delivered` | On `Pickup` tap `Delivered to Customer` on the ready card. Open `Delivered`. | Spinner on the button; other buttons disabled; the card leaves `Pickup` (count drops) and shows in `Delivered` with a blue `DELIVERED` pill and no button. (Today: no card to tap.) | High |
| WAIT-02-T02 | WAIT-02 | Waiter Dashboard & Ready Orders | AC4 | As in the shared setup above<br>**Fails until WAIT-D2 is fixed** — expected result is the target | `Delivered` | After T01 close the app fully, reopen it, open Ready Orders → `Delivered`. | The delivered KOT is listed. (Today: `No Deliveries Yet`.) | High |
| WAIT-02-T03 | WAIT-02 | Waiter Dashboard & Ready Orders | AC4 | As in the shared setup above<br>**Fails until WAIT-D2 is fixed** — expected result is the target | `Delivered` | After T01 open Ready Orders → `Delivered` on DEV-2. | The KOT delivered on DEV-1 is listed. (Today: `No Deliveries Yet`.) | High |

## WAIT-03 — Waiter dashboard

Use case: [03-waiter-dashboard.md](../../features/waiter/03-waiter-dashboard.md) · Source of these rows: [03-waiter-dashboard.tester.md](../../features/waiter/test-cases/03-waiter-dashboard.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-waiter-dashboard.md](../../features/waiter/03-waiter-dashboard.md). Screen text: [ui-ux.md §3](../../features/waiter/ui-ux.md#3-waiter-dashboard). Fixtures: [README.md](../../features/waiter/test-cases/README.md#fixtures).
> DASH-A set up; WTR-A signed in.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| WAIT-03-T01 | WAIT-03 | Waiter Dashboard & Ready Orders | AC1 | As in the shared setup above<br>**Fails until WAIT-D3 is fixed** — expected result is the target | Fixtures in the shared setup | Open the dashboard. | `Hello, <name>!` · `Here's your performance summary` · `Today's Overview` · `WAIT-<32 hex>`; `Total Orders` **2** (today's only). Only that one card. (Today: 5 — yesterday's included.) | High |
| WAIT-03-T02 | WAIT-03 | Waiter Dashboard & Ready Orders | AC2 | As in the shared setup above | `Your Top Selling Items`, `Today` | Ask a developer to set ORD-T1 back to unpaid first; look at `Your Top Selling Items` · `Today`. | `No items sold yet today`. | High |
| WAIT-03-T03 | WAIT-03 | Waiter Dashboard & Ready Orders | AC2 | As in the shared setup above | `grandTotal` | Ask a developer to mark ORD-T1 paid again (status 2, `grandTotal` 525.00). Pull down. | One row: `1` · `Paneer Tikka` · `2`. `Chicken 65` (ORD-T2, unpaid) isn't listed. No revenue column. | High |
| WAIT-03-T04 | WAIT-03 | Waiter Dashboard & Ready Orders | AC1 | As in the shared setup above<br>**Fails until WAIT-D3 is fixed** — expected result is the target | Fixtures in the shared setup | WTR-A sends a new Takeaway KOT; pull down on the dashboard. | `Total Orders` 3. (Today: 6.) | High |
| WAIT-03-T05 | WAIT-03 | Waiter Dashboard & Ready Orders | AC3 | As in the shared setup above | Fixtures in the shared setup | OWN-A sends a Takeaway KOT; pull down on WTR-A's dashboard. | `Total Orders` unchanged. | High |
