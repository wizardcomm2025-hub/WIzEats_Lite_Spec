# 07 — Bill Breakdown & Bill Payment: tester UI test cases

**Screens:** Bill Breakdown, Bill Payment, payment success dialog, customer display. · **Spec:** [07-Bill-and-Payment](../../Frontend-Specifications/07-Bill-and-Payment/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **8 cases**

> Copied from `features/*/test-cases/` at spec commit `404f820`, re-synced 2026-12-04 for the ORD-D3 app fix and the DLV, KITCH and WAIT app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## BILL-01 — Generate the bill

Use case: [01-generate-bill.md](../../features/billing/01-generate-bill.md) · Source of these rows: [01-generate-bill.tester.md](../../features/billing/test-cases/01-generate-bill.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-generate-bill.md](../../features/billing/01-generate-bill.md). Screen text: [ui-ux.md](../../features/billing/ui-ux.md). Fixtures: [README.md](../../features/billing/test-cases/README.md#fixtures).
> WTR-A (phone) or OWN-A (tablet); a printer is not needed (sharing also saves the bill).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| BILL-01-T01 | BILL-01 | Bill Breakdown & Bill Payment | AC5 (BILL-D2 fixed) | As in the shared setup above | `Paneer Tikka`, `Collect Payment` | Phone: Takeaway → add `Paneer Tikka` × 2 → send the KOT. On the KOT sheet tap `Collect Payment`. | Bill Payment opens for this order: `Paneer Tikka` × 2, subtotal `₹500.00`, tax `₹25.00`, total `₹525`, a discount entry, `CASH` / `UPI`. | Critical |
| BILL-01-T02 | BILL-01 | Bill Breakdown & Bill Payment | AC1, AC5 | As in the shared setup above | `Paneer Tikka`, `View Bill` | Dine In → Table 1 → send a KOT (`Paneer Tikka` × 2). In the cart tap `View Bill`; continue to Bill Payment; share (or print) the bill. Go back to the cart and try to send another KOT. | Bill Breakdown, then Bill Payment; after sharing, the receipt shows a bill number. Sending another KOT is refused: `Bill already generated, cannot add items to this order` (or the cart no longer offers it — record which). | Critical |
| BILL-01-T03 | BILL-01 | Bill Breakdown & Bill Payment | AC5 | As in the shared setup above | `Live`, `Bill Payment` | Order History → `Live`; tap the bill button on T01's order (phone) / select it and tap `Bill Payment` (tablet). | A spinner on the row, then Bill Payment for that order. | Critical |
| BILL-01-T04 | BILL-01 | Bill Breakdown & Bill Payment | AC4 | As in the shared setup above | Fixtures in the shared setup | In T02's flow before sharing, apply a 10 % discount on Bill Breakdown; continue; share. | `Discount Applied!` · `−₹50.00` celebration; Bill Payment shows discount `₹50.00`, tax `₹22.50`, round-off `₹0.50`, total `₹473`; the saved bill matches (no mismatch message). | Critical |

## BILL-02 — Take payment

Use case: [02-take-payment.md](../../features/billing/02-take-payment.md) · Source of these rows: [02-take-payment.tester.md](../../features/billing/test-cases/02-take-payment.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-take-payment.md](../../features/billing/02-take-payment.md). Screen text: [ui-ux.md §3](../../features/billing/ui-ux.md#3-bill-payment). Fixtures: [README.md](../../features/billing/test-cases/README.md#fixtures).
> WTR-A (phone) or OWN-A (tablet).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| BILL-02-T01 | BILL-02 | Bill Breakdown & Bill Payment | AC1 | As in the shared setup above | `CASH` | Open Bill Payment for a ₹525 order (01-T01). Choose `CASH`, enter ₹600 received, confirm. | Change due `₹75`; payment success dialog; `Next Order` for takeaway (`Done` otherwise). The order leaves Order History → Live. | Critical |
| BILL-02-T02 | BILL-02 | Bill Breakdown & Bill Payment | AC5 (BILL-D2 fixed) | As in the shared setup above | `View Bill` | Dine In → occupy Table 1 → send a KOT → `View Bill` → pay in full in cash. Go back to the table grid. | Table 1 is `Available` again. | Critical |
| BILL-02-T03 | BILL-02 | Bill Breakdown & Bill Payment | Customer display | As in the shared setup above | Fixtures in the shared setup | On a terminal with a customer display: open Bill Payment for a ₹525 order; pay ₹600 cash; close the page. (Skip on devices without one.) | The display shows ₹525.00 while the bill is open, ₹75.00 change after paying, and goes blank when the page closes. | Medium |
| BILL-02-T04 | BILL-02 | Bill Breakdown & Bill Payment | Split; AC2 | As in the shared setup above | Fixtures in the shared setup | Open Bill Payment for a ₹525 order. Add a CASH leg of ₹300, then a UPI leg of ₹225; confirm. | Both legs listed; remaining ₹0; success dialog. A developer sees two payments for the order (target: their amounts add up to 525). | Critical |

## BILL-03 — Get a saved bill

No tester cases in the source: [03-get-saved-bill.md](../../features/billing/03-get-saved-bill.md) has no screen of its own (it is tested through other screens).

