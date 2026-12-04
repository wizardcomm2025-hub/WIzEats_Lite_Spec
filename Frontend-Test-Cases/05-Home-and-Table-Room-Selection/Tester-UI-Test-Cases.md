# 05 — Home, Dine In table grid & Room Service grid: tester UI test cases

**Screens:** Home (order channels), Dine In table grid, Room Service room grid. · **Spec:** [05-Home-and-Table-Room-Selection](../../Frontend-Specifications/05-Home-and-Table-Room-Selection/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **8 cases**

> Copied from `features/*/test-cases/` at spec commit `404f820`, re-synced 2026-12-04 for the ORD-D3 app fix and the DLV, KITCH and WAIT app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## ORD-01 — Choose a channel and a table

Use case: [01-choose-channel-and-table.md](../../features/orders/01-choose-channel-and-table.md) · Source of these rows: [01-choose-channel-and-table.tester.md](../../features/orders/test-cases/01-choose-channel-and-table.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-choose-channel-and-table.md](../../features/orders/01-choose-channel-and-table.md). Screen text: [ui-ux.md](../../features/orders/ui-ux.md). Fixtures: [README.md](../../features/orders/test-cases/README.md#fixtures).
> Signed in as WTR-A (phone) or OWN-A (tablet) on Home.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ORD-01-T01 | ORD-01 | Home, Dine In table grid & Room Service grid | AC1 | As in the shared setup above | Fixtures in the shared setup | Look at Home. Then switch Delivery off in Profile (as OWN-A) and look again. | Tiles `DINE IN`, `TAKEAWAY`, `ROOM SERVICE`, `DELIVERY`; after switching Delivery off, no `DELIVERY` tile. | High |
| ORD-01-T02 | ORD-01 | Home, Dine In table grid & Room Service grid | AC2 | As in the shared setup above | `DINE IN` | Tap `DINE IN`. | Zone `Main Hall`; chips `All 4`, `Available 4`; four green table cards. | High |
| ORD-01-T03 | ORD-01 | Home, Dine In table grid & Room Service grid | AC3 | As in the shared setup above | `Table 1`, `Ready to Occupy` | Tap `Table 1`; check the sheet; tap `Ready to Occupy`. Go back to the grid and wait for the refresh. | Sheet `Table 1` / `Capacity: 4` / `Ready to Occupy`; the menu opens. Grid: Table 1 amber, chips include `Occupied 1`. | High |
| ORD-01-T04 | ORD-01 | Home, Dine In table grid & Room Service grid | AC4 | As in the shared setup above | `Table 1` | Long-press occupied `Table 1`; confirm leaving. | Confirmation shown; Table 1 green / `Available` again. | High |
| ORD-01-T05 | ORD-01 | Home, Dine In table grid & Room Service grid | AC5 | As in the shared setup above | `TAKEAWAY` | Tap `TAKEAWAY`. | The ordering menu opens with no table. | High |
| ORD-01-T06 | ORD-01 | Home, Dine In table grid & Room Service grid | AC7 (ORD-D2 fixed) | As in the shared setup above | Fixtures in the shared setup | Occupy Table 2; send a KOT (02); go back to the grid; tap Table 2 again. | Table 2 is `Ordered` (red); tapping opens the **cart with that order** and its KOT. | High |
| ORD-01-T07 | ORD-01 | Home, Dine In table grid & Room Service grid | Alt: switch guard | As in the shared setup above | Fixtures in the shared setup | Put an item in the cart on Dine In; on the tablet rail tap Takeaway. | `Switch to Takeaway?` asks first; cancelling keeps the cart. | Medium |
| ORD-01-T08 | ORD-01 | Home, Dine In table grid & Room Service grid | AC7 — Room Service (ROOM-D1, ORD-D2 fixed) | As in the shared setup above | `ROOM SERVICE`, `Ground Floor`, `101`, `Ready to Occupy` | Tap `ROOM SERVICE`; pick `Ground Floor`; tap `101`; `Ready to Occupy`; send a KOT; go back; tap `101`. | Room grid with `101`, `102`; after the KOT `101` is `Ordered`; tapping it opens the cart with that order. | High |
