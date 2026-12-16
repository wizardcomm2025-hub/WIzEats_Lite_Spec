# 06 — View the Day-wise Sales and Tax reports — tester cases

Use case: [06-day-wise-and-tax.md](../06-day-wise-and-tax.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-06-T01 | AC1 | DAY-A, tablet | Open Day-wise on `Today`. | One row: 3 · ₹1,880.00 · ₹40.00 · ₹1,840.00 · ₹46.00 · ₹46.00 · −₹4.00 · ₹1,928.00 · ₹1,350.00 · ₹578.00; Total row the same. |
| LRP-06-T02 | AC2 | DAY-A only, tablet | `7 days`. | 7 rows `Wed 2` … `Tue 8`; 6 rows of zeros. |
| LRP-06-T03 | AC3 | DAY-A, phone | Open Day-wise; tap today's card. | Each card shows Date, Orders, Total Revenue; the tap expands the other columns. |
| LRP-06-T04 | AC4, AC7 | DAY-A | Open the Tax Report on `Today`. | Cards `₹1,840.00`, `₹46.00`, `₹46.00`, `₹92.00`; no By tax rate block; `Tax by day` Total equals the cards. |
| LRP-06-T05 | AC5, AC6; **Fails until LRP-D24 is fixed** | RATES-2 | Tax Report, `7 days`. | By tax rate rows `0%` (1 order, CGST / SGST ₹0.00) and `5%`; the headings read `CGST` and `SGST` with no percentage; the 0 % order counts in Orders and Taxable value. |
| LRP-06-T06 | AC9; 07 AC8; **Fails until LRP-D23 is fixed** | DAY-A, phone | On Day-wise, choose `7 days`; tap today's card to expand it; tap the date inside. Then tap the back arrow. | Item-wise opens for today only: range line `<today> · 3 orders`; Paneer Tikka 5, Masala Dosa 3, Lassi 1. The back arrow returns to Day-wise. |
| LRP-06-T07 | AC10; 07 AC8; **Fails until LRP-D23 is fixed** | DAY-A, tablet | On Day-wise, choose `7 days`; tap the date in today's row. Then tap the `Date` cell of the `Total` row. | Item-wise opens for today only (range line `<today> · 3 orders`; Paneer Tikka 5, Masala Dosa 3, Lassi 1), on the right pane. The `Total` row's cell does nothing. |
