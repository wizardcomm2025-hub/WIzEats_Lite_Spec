# 06 — Ordering menu, cart & KOT: tester UI test cases

**Screens:** Ordering menu, Cart, KOT sheet (phone) / KOT banner (tablet). · **Spec:** [06-Menu-Cart-and-KOT](../../Frontend-Specifications/06-Menu-Cart-and-KOT/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **17 cases**

> Copied from `features/*/test-cases/` at spec commit `9dd0122`, re-synced 2026-12-03 for the app fixes of STAFF, TBL, MENU, ROOM and RST (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## ORD-02 — Send the first KOT (create the order)

Use case: [02-send-first-kot.md](../../features/orders/02-send-first-kot.md) · Source of these rows: [02-send-first-kot.tester.md](../../features/orders/test-cases/02-send-first-kot.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-send-first-kot.md](../../features/orders/02-send-first-kot.md). Screen text: [ui-ux.md §3](../../features/orders/ui-ux.md#3-cart-and-kot). Fixtures: [README.md](../../features/orders/test-cases/README.md#fixtures).
> Signed in as WTR-A (phone) unless stated. A developer checks the database where the expected result says so.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ORD-02-T01 | ORD-02 | Ordering menu, cart & KOT | AC1 | As in the shared setup above | `Paneer Tikka` | Dine In → occupy Table 1 → add `Paneer Tikka`, set qty 2 → open the cart; all ticked → send the KOT. | Toast `KOT generated successfully!`; KOT card shows order number `CODE-A/<n>`, KOT number, `Paneer Tikka × 2`. Developer: order subtotal 500.00, tax % 5.00, 1 KOT, 1 line at 250.00. The kitchen (CHF-A) sees the KOT. | Critical |
| ORD-02-T02 | ORD-02 | Ordering menu, cart & KOT | AC2 (ORD-D2 fixed) | As in the shared setup above | Fixtures in the shared setup | After T01, go back to the grid; tap Table 1. | Table 1 `Ordered` (red); tapping opens the cart with this order. Developer: the order's `tableId` is Table 1. | Critical |
| ORD-02-T03 | ORD-02 | Ordering menu, cart & KOT | AC3 | As in the shared setup above | `Paneer Tikka`, `Chicken 65` | Add `Paneer Tikka` and `Chicken 65`; untick `Chicken 65`; send. | Toast `KOT generated successfully! 1 held item still in the cart.`; `Chicken 65` still in the cart. | Critical |
| ORD-02-T04 | ORD-02 | Ordering menu, cart & KOT | AC4 | As in the shared setup above | Fixtures in the shared setup | Untick all items; send. | Toast `Tick at least one item to send on this KOT.`; nothing sent. | Critical |
| ORD-02-T05 | ORD-02 | Ordering menu, cart & KOT | AC5 | As in the shared setup above<br>**Fails until ORD-D3 is fixed** — expected result is the target | `Ravi`, `9876543210` | Takeaway → add an item → open the cart. Fill the customer block (`Ravi`, `9876543210`) → send. | The cart shows the customer block (today: not shown). Developer: `customerName` `Ravi`, `customerPhone` `9876543210` (today: NULL). | Critical |
| ORD-02-T06 | ORD-02 | Ordering menu, cart & KOT | Numbering (changed 2026-11-16) | As in the shared setup above | Fixtures in the shared setup | Send five Takeaway orders in a row today (the first of the day). | Order numbers `CODE-A/1` … `CODE-A/5` in order. | Medium |
| ORD-02-T07 | ORD-02 | Ordering menu, cart & KOT | One order per table | As in the shared setup above<br>**Fails until ORD-D4 is fixed** — expected result is the target | Fixtures in the shared setup | DEV-1 and DEV-2 both on the Dine In grid. DEV-1: occupy Table 3, send a KOT. Before DEV-2's grid refreshes, DEV-2: tap Table 3 (still amber) and send a KOT. | DEV-2: toast `This table already has a running order`; nothing new; after refreshing, Table 3 opens DEV-1's order. (Today: a second, separate order on Table 3.) | Medium |
| ORD-02-T08 | ORD-02 | Ordering menu, cart & KOT | AC7 | As in the shared setup above<br>**Fails until ORD-D4 is fixed** — expected result is the target | Fixtures in the shared setup | Slow / cut network right after tapping send so the reply is lost; restore it; send the same items again. | First: toast `No reply from the server. The KOT may already have reached the kitchen — check before sending it again.` Second: the KOT card shows the **same** order and KOT numbers; the kitchen has one KOT. (Today: two KOTs / orders.) | Critical |
| ORD-02-T09 | ORD-02 | Ordering menu, cart & KOT | Alt: inactive item | As in the shared setup above | Fixtures in the shared setup | Check the ordering screen. | `Old Dish` (inactive) not offered. | Medium |
| ORD-02-T10 | ORD-02 | Ordering menu, cart & KOT | AC2 — Room Service (ORD-D2 fixed) | As in the shared setup above | `101`, `Ready to Occupy`, `Chicken 65` | Room Service → `101` → `Ready to Occupy` → add `Chicken 65` → send. Back to the room grid. | Toast `KOT generated successfully!`; `101` is `Ordered`. Developer: the order's `roomId` is `101`. | Critical |

## ORD-03 — Add a KOT to a running order

Use case: [03-add-kot.md](../../features/orders/03-add-kot.md) · Source of these rows: [03-add-kot.tester.md](../../features/orders/test-cases/03-add-kot.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-add-kot.md](../../features/orders/03-add-kot.md). Fixtures: [README.md](../../features/orders/test-cases/README.md#fixtures).
> Signed in as WTR-A.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ORD-03-T01 | ORD-03 | Ordering menu, cart & KOT | AC1 | As in the shared setup above | `Paneer Tikka`, `Continue Order`, `Chicken 65` | Takeaway: send a first KOT (`Paneer Tikka`). On the KOT card tap `Continue Order`; add `Chicken 65`; send. | Toast `Items added to KOT successfully!`; the KOT card lists both KOTs under the same order number. Kitchen sees two KOTs. | Critical |
| ORD-03-T02 | ORD-03 | Ordering menu, cart & KOT | AC1 | As in the shared setup above | Fixtures in the shared setup | Dine In Table 1: first KOT, then add a second KOT without leaving the cart flow. | Same order number on both. | Critical |
| ORD-03-T03 | ORD-03 | Ordering menu, cart & KOT | AC2 | As in the shared setup above | Fixtures in the shared setup | After T01, generate the bill (BILL) for that order; then try to send another KOT from the same cart. | Toast `Bill already generated, cannot add items to this order` (or the cart no longer offers sending — record which). | Critical |
| ORD-03-T04 | ORD-03 | Ordering menu, cart & KOT | AC4 (ORD-D2 fixed) | As in the shared setup above | Fixtures in the shared setup | After T02 leave to Home, come back to Dine In, tap Table 1, add an item, send. | The cart shows the order's earlier KOTs; the new KOT is added to the **same** order number. | Critical |

## ORD-04 — View a running order

Use case: [04-view-running-order.md](../../features/orders/04-view-running-order.md) · Source of these rows: [04-view-running-order.tester.md](../../features/orders/test-cases/04-view-running-order.tester.md)

**Shared setup (copied from the source file):**

> Use case: [04-view-running-order.md](../../features/orders/04-view-running-order.md). Fixtures: [README.md](../../features/orders/test-cases/README.md#fixtures).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ORD-04-T01 | ORD-04 | Ordering menu, cart & KOT | AC4 (ORD-D2 fixed) | As in the shared setup above | Fixtures in the shared setup | Send two KOTs on Table 1 (03-T02); go to Home; come back and tap Table 1. | The cart shows the order number and both KOTs with their lines. | High |
| ORD-04-T02 | ORD-04 | Ordering menu, cart & KOT | AC4 (ORD-D2 fixed) | As in the shared setup above | Fixtures in the shared setup | Ask a developer to create a running order on Table 4 through the API (ORD-02-D02); refresh the grid; tap Table 4. | Table 4 is `Ordered`; tapping opens the cart with that order's KOT. | High |
| ORD-04-T03 | ORD-04 | Ordering menu, cart & KOT | AC4 | As in the shared setup above | `View Bill` | From T02's cart, try `View Bill` / bill actions. | Record what opens — the bill flow is BILL; note any error text. | High |
