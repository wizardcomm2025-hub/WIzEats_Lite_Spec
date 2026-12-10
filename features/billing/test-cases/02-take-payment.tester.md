# 02 — Take payment — tester cases

Use case: [02-take-payment.md](../02-take-payment.md). Screen text: [ui-ux.md §3](../ui-ux.md#3-bill-payment). Fixtures: [README.md](./README.md#fixtures).

WTR-A (phone) or OWN-A (tablet).

| ID | Covers | Steps | Expected |
|---|---|---|---|
| BILL-02-T01 | AC1 | Open Bill Payment for a ₹525 order (01-T01). Choose `CASH`, enter ₹600 received, confirm. | Change due `₹75`; payment success dialog; `Next Order` for takeaway (`Done` otherwise). The order leaves Order History → Live. |
| BILL-02-T02 | AC5 (BILL-D2 fixed) | Dine In → occupy Table 1 → send a KOT → `View Bill` → pay in full in cash. Go back to the table grid. | Table 1 is `Available` again. |
| BILL-02-T03 | Customer display | On a terminal with a customer display: open Bill Payment for a ₹525 order; pay ₹600 cash; close the page. (Skip on devices without one.) | The display shows ₹525.00 while the bill is open, ₹75.00 change after paying, and goes blank when the page closes. |
| BILL-02-T04 | Split; AC2 | Open Bill Payment for a ₹525 order. Add a CASH leg of ₹300, then a UPI leg of ₹225; confirm. | Both legs listed; remaining ₹0; success dialog. A developer sees two payments for the order (target: their amounts add up to 525). |
| BILL-02-T05 | AC6 — *Fails until BILL-D4 is fixed* | Dine In → Table 1 → send a KOT (`Paneer Tikka` × 2). Cart `View Bill` → continue to Bill Payment → `Print Bill` → `Generate` (print or cancel the print screen). Go back to Home. Order History → `Live` → tap the bill button on this order. Pay ₹525 in `Cash` and tap `Confirm Payment`. | Bill Payment from `Live` shows the bill number and `Grand Total` 525.00. The payment succeeds: success dialog; the order leaves `Live`; Table 1 is `Available`. No `Bill already generated for this order`. (Today: that message shows and the order stays unpaid.) |
| BILL-02-T06 | AC6 — other paths — *Fails until BILL-D4 is fixed* | (a) As T05 up to `Generate`; go back to the cart, then open the bill again (`View Bill`, or `Collect Payment` for a takeaway) and pay. (b) Generate the bill on phone A; on phone B (OWN-A) open the same order from `Live` and pay. | In both: Bill Payment shows the bill number and the saved total, and the payment succeeds, with no `Bill already generated for this order`. |
| BILL-02-T07 | AC7 — saved figures, no discount after the bill — *Fails until BILL-D4 is fixed* | Open ORDER-BILLED-10 (billed with a 10 % discount, ₹473) from `Live` (phone), then from the cart; on a tablet, from the order panel. | Every time: the receipt shows the saved figures — `Discount (10%)` −50.00, `SGST 2.5%` 11.25, `CGST 2.5%` 11.25, `Round off` +0.50, `Grand Total` 473.00 — and the bill number. No `Add a Discount` row and no discount entry; Bill Breakdown is not shown. Paying ₹473 succeeds. (Today: the discount row shows, the totals are worked out again without the discount (₹525), and paying fails.) |
