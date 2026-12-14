# 07 — Bill Breakdown & Bill Payment: tester UI test cases

**Screens:** Bill Breakdown, Bill Payment, payment success dialog, customer display. · **Spec:** [07-Bill-and-Payment](../../Frontend-Specifications/07-Bill-and-Payment/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **19 cases**

> Copied from `features/*/test-cases/` at spec commit `9b23b64`, re-synced 2026-12-09 for the HIST-D2 and RPT-D3 app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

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
| BILL-02-T05 | BILL-02 | Bill Breakdown & Bill Payment | AC6 (BILL-D4 fixed) | As in the shared setup above | `Paneer Tikka` × 2 (₹525), Table 1 | Dine In → Table 1 → send a KOT (`Paneer Tikka` × 2). Cart `View Bill` → continue to Bill Payment → `Print Bill` → `Generate` (print or cancel the print screen). Go back to Home. Order History → `Live` → tap the bill button on this order. Pay ₹525 in `Cash` and tap `Confirm Payment`. | Bill Payment from `Live` shows the bill number and `Grand Total` 525.00. The payment succeeds: success dialog; the order leaves `Live`; Table 1 is `Available`. No `Bill already generated for this order`. | Critical |
| BILL-02-T06 | BILL-02 | Bill Breakdown & Bill Payment | AC6 — other paths (BILL-D4 fixed) | As in the shared setup above | A second phone signed in as OWN-A | (a) As T05 up to `Generate`; go back to the cart, then open the bill again (`View Bill`, or `Collect Payment` for a takeaway) and pay. (b) Generate the bill on phone A; on phone B (OWN-A) open the same order from `Live` and pay. | In both: Bill Payment shows the bill number and the saved total, and the payment succeeds, with no `Bill already generated for this order`. | Critical |
| BILL-02-T07 | BILL-02 | Bill Breakdown & Bill Payment | AC7 — saved figures, no discount after the bill (BILL-D4 fixed) | As in the shared setup above | ORDER-BILLED-10 (₹473) | Open ORDER-BILLED-10 (billed with a 10 % discount, ₹473) from `Live` (phone), then from the cart; on a tablet, from the order panel. | Every time: the receipt shows the saved figures — `Discount (10%)` −50.00, `SGST 2.5%` 11.25, `CGST 2.5%` 11.25, `Round off` +0.50, `Grand Total` 473.00 — and the bill number. No `Add a Discount` row and no discount entry; Bill Breakdown is not shown. Paying ₹473 succeeds. | Critical |
| BILL-02-T08 | BILL-02 | Bill Breakdown & Bill Payment | Discount label for an amount discount | As in the shared setup above | `Paneer Tikka` × 2 (₹500); `Amount ₹` 52 | Dine In → send a KOT (`Paneer Tikka` × 2, ₹500). `View Bill` → `Amount ₹` 52 → `Add Discount`. Continue to Bill Payment; `Print Bill` → `Generate`; pay ₹470 in `Cash`. Then Order History → the order → reprint the bill. | Bill Breakdown, the receipt, the printed bill, the payment success popup and the reprint all show `Discount (10.4%)` −52.00 (not `₹52.00`), `SGST 2.5%` 11.20, `CGST 2.5%` 11.20, `Round off` -0.40, `Grand Total` 470.00. The Order History card shows `Discount` without a rate. | Medium |

## BILL-03 — Get a saved bill

No tester cases in the source: [03-get-saved-bill.md](../../features/billing/03-get-saved-bill.md) has no screen of its own (it is tested through other screens).

## FE-06 (new frontend use case)

Use case: [07-Bill-and-Payment spec](../../Frontend-Specifications/07-Bill-and-Payment/README.md#fe-06--show-gst-as-equal-sgst-and-cgst-on-the-bill). Written from the app code (`POS_APP` branch `dev_spec`, commit `fb3e6d2`, 2026-12-09); these cases exist only here. Fixtures: REST-A (tax 5 %, discount switch on) from the [BILL fixtures](../../features/billing/test-cases/README.md#fixtures).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-06-T01 | FE-06 | Bill Breakdown & Bill Payment | AC1, AC3, AC4, AC7 — odd paisa: SGST and CGST the same | Signed in as OWN-A or WTR-A; REST-A tax 5 % | `Paneer Tikka` × 2 (₹500); discount ₹9.80 | Takeaway → add `Paneer Tikka` × 2 → `View Bill`. On Bill Breakdown enter a ₹ discount of 9.80, then continue to Bill Payment. | Bill Breakdown shows one row `Tax (5%)` 24.51. The receipt shows `SGST 2.5%` **12.26** and `CGST 2.5%` **12.26** (the same amount, not 12.26 and 12.25), `Round off` +0.29, `Grand Total` 515.00. | High |
| FE-06-T02 | FE-06 | Bill Breakdown & Bill Payment | AC2, AC6 — even tax, and tax 0.00 | As T01 | `Paneer Tikka` × 2 (₹500); then a 100 % discount | (1) Repeat T01 with no discount. (2) Repeat with a 100 % discount. | (1) `SGST 2.5%` 12.50 and `CGST 2.5%` 12.50; `Grand Total` 525.00. (2) Both rows show 0.00; `Grand Total` 0.00. | Medium |
| FE-06-T03 | FE-06 | Bill Breakdown & Bill Payment | AC5 — printed and shared bill | As T01; a saved printer, or share as PDF | T01's order | On T01's Bill Payment, print the bill (or share it as PDF). | The bill shows `SGST 2.5%` 12.26 and `CGST 2.5%` 12.26, the same as the receipt on screen, then `Round off` +0.29 and the grand total 515.00. | High |

## FE-07 (new frontend use case)

Use case: [07-Bill-and-Payment spec](../../Frontend-Specifications/07-Bill-and-Payment/README.md#fe-07--take-cash-the-button-shows-the-cash-the-customer-gives). Written from the app code (`POS_APP` branch `dev_spec`, commit `fb3e6d2`, 2026-12-09); these cases exist only here. Fixtures: REST-A and the ₹525 order (`Paneer Tikka` × 2, tax 5 %) from the [BILL fixtures](../../features/billing/test-cases/README.md#fixtures).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-07-T01 | FE-07 | Bill Breakdown & Bill Payment | AC1, AC2, AC3 — cash more than the bill | Signed in as OWN-A or WTR-A; Bill Payment open for a ₹525 order | `Cash Received` ₹600 | Pick `Cash`. Replace the pre-filled amount with 600. Then tap a quick-cash amount, then type 600 again. Tap the button and confirm the payment. | With 600: the button reads `Take ₹600.00 by Cash` (not `Take ₹525.00 by Cash`); `Settled by Cash` ₹525.00; `Return to Customer` ₹75.00. With a quick amount: the button shows that amount. After the tap: remaining ₹0.00, `Return to Customer` ₹75.00 for the bill; the success dialog shows after confirming. | High |
| FE-07-T02 | FE-07 | Bill Breakdown & Bill Payment | AC4, AC5, AC6 — cash less than the bill, cleared field, UPI | As T01 | `Cash Received` ₹300; then cleared | (1) Pick `Cash`, enter 300. (2) Clear `Cash Received`. (3) Pick `UPI / Online` and enter 225. | (1) `Take ₹300.00 by Cash`; `Balance for UPI / Online` ₹225.00. (2) The button shows ₹0.00 and is disabled while UPI is still available (on a bill where cash is the last method: `Take ₹525.00 by Cash`). (3) The UPI button shows ₹225.00, as before. | Medium |

## FE-08 (new frontend use case)

Use case: [07-Bill-and-Payment spec](../../Frontend-Specifications/07-Bill-and-Payment/README.md#fe-08--discount-on-bill-payment-opened-from-order-history-phone). Written from the app code (`POS_APP` branch `dev_spec`, commit `fb3e6d2`, 2026-12-09); these cases exist only here. Fixtures: REST-A (discount switch on) and ORDER-RUN (`Paneer Tikka` × 2, ₹500, tax 5 %, bill not saved) from the [BILL fixtures](../../features/billing/test-cases/README.md#fixtures).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-08-T01 | FE-08 | Bill Breakdown & Bill Payment | AC1, AC2, AC3 — discount from Order History on a phone | Phone, signed in as OWN-A or WTR-A; ORDER-RUN running and not billed | 10 % | Order History → `Live` → tap the bill button on ORDER-RUN. On Bill Payment tap `Add a Discount`, pick `Percentage %`, enter 10, tap `Add Discount`. Pay ₹473 in cash and confirm. | `Add a Discount` shows above the receipt (before 2026-12-09 it was missing). After applying: `Discount Applied!` · `−₹50.00`; the row reads `10% off`; the receipt shows the discount −50.00, `SGST 2.5%` 11.25, `CGST 2.5%` 11.25, `Round off` +0.50, `Grand Total` 473.00. The payment succeeds; in History the order shows `Discount (10%)` and ₹473.00. | High |
| FE-08-T02 | FE-08 | Bill Breakdown & Bill Payment | AC4, AC5 — switch off; saved bill (BILL-D4 fixed) | As T01 | — | (1) Turn the discount switch off in Profile, then open Bill Payment from Order History → `Live`. (2) Turn it on again, open Bill Payment from `Live`, print or share the bill, go back and open it again. | (1) No discount row. (2) After the bill is saved, no discount row; the receipt keeps the saved totals. | Medium |

