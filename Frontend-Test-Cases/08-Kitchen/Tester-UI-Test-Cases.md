# 08 — Kitchen Orders & Chef Dashboard: tester UI test cases

**Screens:** Kitchen Orders (KOT screen), Chef Dashboard. · **Spec:** [08-Kitchen](../../Frontend-Specifications/08-Kitchen/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **16 cases**

> Copied from `features/*/test-cases/` at spec commit `9dd0122`, re-synced 2026-12-03 for the app fixes of STAFF, TBL, MENU, ROOM and RST (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## KITCH-01 — See KOTs by stage

Use case: [01-see-kots-by-stage.md](../../features/kitchen/01-see-kots-by-stage.md) · Source of these rows: [01-see-kots-by-stage.tester.md](../../features/kitchen/test-cases/01-see-kots-by-stage.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-see-kots-by-stage.md](../../features/kitchen/01-see-kots-by-stage.md). Screen text: [ui-ux.md §1–2](../../features/kitchen/ui-ux.md#2-kitchen-orders). Fixtures: [README.md](../../features/kitchen/test-cases/README.md#fixtures).
> CHF-A signed in on DEV-1; a waiter on DEV-2 sends orders (ORD).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| KITCH-01-T01 | KITCH-01 | Kitchen Orders & Chef Dashboard | Chef shell | As in the shared setup above | Fixtures in the shared setup | Sign in as CHF-A. Tap each footer button. | Opens **Kitchen Orders** (`Manage and track food preparation`) with the `New` tab selected. Footer buttons are greyed out; tapping does nothing. | Medium |
| KITCH-01-T02 | KITCH-01 | Kitchen Orders & Chef Dashboard | AC1 | As in the shared setup above | `New` | REST-A has no KOTs. Look at the `New` tab. | `No Orders Here` · `No orders in this section. Pull down to refresh.` | High |
| KITCH-01-T03 | KITCH-01 | Kitchen Orders & Chef Dashboard | AC2 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target | `Paneer Tikka`, `less spicy`, `New` | On DEV-2 send a Dine In KOT on Table 1 (`Paneer Tikka` × 2, note `less spicy`). On DEV-1 wait up to 20 s on `New`. | A card appears by itself: `KOT #<kot number>`, `Pending` pill, `Just now`, `Zone : Main Hall  Table 1`, `2  Paneer Tikka`, `📝 less spicy`, buttons `Reject` and `Accept`. (Today: still `No Orders Here`.) | High |
| KITCH-01-T04 | KITCH-01 | Kitchen Orders & Chef Dashboard | AC2 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target | `New` | After T03 send a Takeaway KOT on DEV-2; on DEV-1 pull down on `New`. | Two cards, the newer first; the Takeaway card's place is `N/A`. (Today: `No Orders Here`.) | High |
| KITCH-01-T05 | KITCH-01 | Kitchen Orders & Chef Dashboard | AC2 / tabs | As in the shared setup above | `Preparing`, `Completed`, `Ready`, `New` | After T03 tap `Preparing`, `Completed`, `Ready`, then `New`. | Each tab change shows `Loading KOTs...` briefly; `Preparing`, `Completed`, `Ready` show `No Orders Here`; `New` shows T03's card again (target — today `No Orders Here` everywhere). No tab shows a count badge. | High |
| KITCH-01-T06 | KITCH-01 | Kitchen Orders & Chef Dashboard | Drawer | As in the shared setup above | Fixtures in the shared setup | Open the drawer. | Section `Kitchen` with `KOT` and `Dashboard` only (no owner setup menus). `KOT` returns to Kitchen Orders. | Medium |
| KITCH-01-T07 | KITCH-01 | Kitchen Orders & Chef Dashboard | AC2 / polling | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target | Fixtures in the shared setup | Put the app in the background for 1 minute; meanwhile DEV-2 sends a KOT; reopen the app. | Kitchen Orders shows the new KOT within 15 s; no error toast or pop-up. (Today: `No Orders Here`.) | High |

## KITCH-02 — Move a KOT through its stages

Use case: [02-move-kot-through-stages.md](../../features/kitchen/02-move-kot-through-stages.md) · Source of these rows: [02-move-kot-through-stages.tester.md](../../features/kitchen/test-cases/02-move-kot-through-stages.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-move-kot-through-stages.md](../../features/kitchen/02-move-kot-through-stages.md). Screen text: [ui-ux.md §2](../../features/kitchen/ui-ux.md#kot-card-never-shown-today--kitch-d1-shown-once-it-is-fixed). Fixtures: [README.md](../../features/kitchen/test-cases/README.md#fixtures).
> CHF-A on DEV-1; a waiter on DEV-2 sends a KOT first (ORD). All cases need a KOT card on screen, so they fail at the first step until KITCH-D1 is fixed.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| KITCH-02-T01 | KITCH-02 | Kitchen Orders & Chef Dashboard | AC1, AC5 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target | `New`, `Accept`, `Preparing` | On `New`, tap `Accept` on the KOT. Open `Preparing`. | Spinner on `Accept`; the other cards dim; the card leaves `New` and shows in `Preparing` with `Mark Completed`. (Today: no card to tap.) | Critical |
| KITCH-02-T02 | KITCH-02 | Kitchen Orders & Chef Dashboard | AC2, AC5 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target | `Preparing`, `Mark Completed`, `Completed`, `Mark Ready`, `Ready` | In `Preparing` tap `Mark Completed`; open `Completed`; tap `Mark Ready`; open `Ready`. On DEV-2 (waiter) open Ready Orders (WAIT). | The card moves to `Completed`, then `Ready` with no button; the waiter sees it ready for pick-up. | Critical |
| KITCH-02-T03 | KITCH-02 | Kitchen Orders & Chef Dashboard | AC4 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target | `New`, `Reject` | On a new KOT in `New` tap `Reject`. Look at all four tabs. | The card leaves `New` and is in no tab (there is no Rejected tab). The waiter never sees it as ready. | Critical |

## KITCH-03 — Chef dashboard

Use case: [03-chef-dashboard.md](../../features/kitchen/03-chef-dashboard.md) · Source of these rows: [03-chef-dashboard.tester.md](../../features/kitchen/test-cases/03-chef-dashboard.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-chef-dashboard.md](../../features/kitchen/03-chef-dashboard.md). Screen text: [ui-ux.md §3](../../features/kitchen/ui-ux.md#3-chef-dashboard). Fixtures: [README.md](../../features/kitchen/test-cases/README.md#fixtures).
> CHF-A on DEV-1; a waiter on DEV-2 sends KOTs.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| KITCH-03-T01 | KITCH-03 | Kitchen Orders & Chef Dashboard | AC1 | As in the shared setup above | Fixtures in the shared setup | No KOTs today. Sign in as CHF-A; open the dashboard. | `Hello, <name>!` · `Here's your performance summary` · `Today's Overview` · `CHEF-<32 hex>`; cards `Received 0`, `Accepted 0`, `Rejected 0`. | High |
| KITCH-03-T02 | KITCH-03 | Kitchen Orders & Chef Dashboard | AC2 | As in the shared setup above<br>**Fails until KITCH-D3 is fixed** — expected result is the target | Fixtures in the shared setup | A waiter sends two KOTs; pull down on the dashboard. | `Received 2`, `Accepted 0`, `Rejected 0`. (Today: `0`, `0`, `0`.) | High |
| KITCH-03-T03 | KITCH-03 | Kitchen Orders & Chef Dashboard | AC2 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target<br>**Fails until KITCH-D3 is fixed** — expected result is the target | Fixtures in the shared setup | Accept the first KOT on Kitchen Orders; pull down on the dashboard. | `Received 2`, `Accepted 1`, `Rejected 0`. | High |
| KITCH-03-T04 | KITCH-03 | Kitchen Orders & Chef Dashboard | AC2 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target<br>**Fails until KITCH-D3 is fixed** — expected result is the target | Fixtures in the shared setup | Move that KOT on to Completed and Ready; pull down. | Still `Received 2`, `Accepted 1`, `Rejected 0` (it stays accepted). | High |
| KITCH-03-T05 | KITCH-03 | Kitchen Orders & Chef Dashboard | AC2 | As in the shared setup above<br>**Fails until KITCH-D1 is fixed** — expected result is the target<br>**Fails until KITCH-D3 is fixed** — expected result is the target | Fixtures in the shared setup | Reject the second KOT; pull down. | `Received 2`, `Accepted 1`, `Rejected 1`. | High |
| KITCH-03-T06 | KITCH-03 | Kitchen Orders & Chef Dashboard | AC3 | As in the shared setup above<br>**Fails until KITCH-D3 is fixed** — expected result is the target | Fixtures in the shared setup | Sign in as CHF-A-LC; note the first screen; open the dashboard. | First screen is Kitchen Orders. The dashboard shows the chef cards `Received` / `Accepted` / `Rejected` and `CHEF-<32 hex>`. (Today: the waiter version — a single `Total Orders` card and `WAIT-<32 hex>`.) | High |
