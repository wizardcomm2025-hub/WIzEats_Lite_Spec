# 10 — Delivery board: tester UI test cases

**Screens:** Delivery Orders. · **Spec:** [10-Delivery-Board](../../Frontend-Specifications/10-Delivery-Board/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **9 cases**

> Copied from `features/*/test-cases/` at spec commit `9dd0122`, re-synced 2026-12-03 for the app fixes of STAFF, TBL, MENU, ROOM and RST (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## DLV-01 — Open the delivery board

Use case: [01-open-delivery-board.md](../../features/delivery/01-open-delivery-board.md) · Source of these rows: [01-open-delivery-board.tester.md](../../features/delivery/test-cases/01-open-delivery-board.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-open-delivery-board.md](../../features/delivery/01-open-delivery-board.md). Screen text: [ui-ux.md §1](../../features/delivery/ui-ux.md#1-delivery-orders). Fixtures: [README.md](../../features/delivery/test-cases/README.md#fixtures).
> Signed in as WTR-A on DEV-1 unless stated; Delivery switched on.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| DLV-01-T01 | DLV-01 | Delivery board | AC1 | As in the shared setup above | `DELIVERY` | REST-A has no delivery orders. On Home tap `DELIVERY`. | `Delivery Orders` opens; subtitle `Accept, reject and track home delivery`; `No Delivery Orders` · `No delivery orders in this section. Pull down to refresh.`; no toast. | High |
| DLV-01-T02 | DLV-01 | Delivery board | AC1 | As in the shared setup above | Fixtures in the shared setup | Pull down; then wait 30 s on the screen. | Spinner shows and stops; still empty; no toast. | High |
| DLV-01-T03 | DLV-01 | Delivery board | AC2 | As in the shared setup above<br>**Fails until DLV-D1 is fixed** — expected result is the target | Fixtures in the shared setup | Create DLV-ORD (developer, or an online order through PUB). Wait up to 20 s on the board. | A card appears: `Order #<number>`, `Pending` (amber), `Ravi`, `9876543210`, `12 Park St`, the items, `Order total` `₹<total>`, buttons `Reject` and `Accept`. (Today: `No Delivery Orders`.) | High |
| DLV-01-T04 | DLV-01 | Delivery board | AC2 | As in the shared setup above<br>**Fails until DLV-D1 is fixed** — expected result is the target | Fixtures in the shared setup | A second delivery order arrives; pull down. | Two cards, the newer first; subtitle `2 orders in this list`. | High |
| DLV-01-T05 | DLV-01 | Delivery board | Alt | As in the shared setup above | `DELIVERY` | Sign in as OWN-A on a tablet; tap `DELIVERY`. Then switch Delivery off in Profile and go back to Home. | The board opens; the rail keeps `Home` highlighted. After switching Delivery off, Home has no `DELIVERY` tile. | Medium |
| DLV-01-T06 | DLV-01 | Delivery board | DLV-D4 (accepted) | As in the shared setup above | Fixtures in the shared setup | Look for a way to start a new delivery order on the board. | None — the board only lists orders. | Medium |

## DLV-02 — Move a delivery order on

Use case: [02-move-delivery-order.md](../../features/delivery/02-move-delivery-order.md) · Source of these rows: [02-move-delivery-order.tester.md](../../features/delivery/test-cases/02-move-delivery-order.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-move-delivery-order.md](../../features/delivery/02-move-delivery-order.md). Screen text: [ui-ux.md §2](../../features/delivery/ui-ux.md#2-delivery-card-never-shown-today--dlv-d1-shown-once-it-is-fixed). Fixtures: [README.md](../../features/delivery/test-cases/README.md#fixtures).
> WTR-A on the board with DLV-ORD shown (01-T03). All cases need a card on screen, so they fail at the first step until DLV-D1 is fixed.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| DLV-02-T01 | DLV-02 | Delivery board | AC1 | As in the shared setup above<br>**Fails until DLV-D2 is fixed** — expected result is the target | `Accept` | Tap `Accept`. | Spinner; other cards dimmed; toast `Order #… accepted`; the pill turns `Accepted` (blue); the button is now `Out For Delivery`. (Today: no card.) | High |
| DLV-02-T02 | DLV-02 | Delivery board | AC3 | As in the shared setup above<br>**Fails until DLV-D3 is fixed** — expected result is the target | `Out For Delivery` | After T01 tap `Out For Delivery`. A developer checks WA-CATCH. | Toast `Order #… is out for delivery`; pill `Out for Delivery`; button `Complete Payment`. WA-CATCH shows the accepted and out-for-delivery texts sent to 9876543210. | High |
| DLV-02-T03 | DLV-02 | Delivery board | AC4 | As in the shared setup above<br>**Fails until DLV-D3 is fixed** — expected result is the target | `Complete Payment` | After T02 tap `Complete Payment`; pay the full amount in cash on Bill Payment; go back to the board. | Bill Payment opens for this order with its items and total; after paying, the success screen shows; the order is no longer on the board. A developer sees a bill and a payment for the order and the completed WhatsApp text. (Today: the KOT is set to Completed with no payment recorded.) | High |
