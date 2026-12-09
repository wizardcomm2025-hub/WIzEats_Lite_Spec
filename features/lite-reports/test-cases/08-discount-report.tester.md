# 08 — View the Discount Report — tester cases

Use case: [08-discount-report.md](../08-discount-report.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-08-T01 | AC1, AC2 | DAY-A | Open the Discount Report on `Today`. | Cards `₹40.00`, `1 of 3 orders`, `₹40.00`, `2.13%`. One row: PAID-T1's number, today's date and time, `Takeaway`, ₹400.00, ₹40.00, 10.00 %, ₹360.00. |
| LRP-08-T02 | AC3 | DISC-25 | Scroll; tap `Load More`. | Newest first; 20 rows, then 5 more (page size 20, LRP-Q8 decided 2026-12-09). |
| LRP-08-T03 | AC4 | DAY-A | Tap the row; then back. | The Order History detail of PAID-T1; back returns to the report. |
| LRP-08-T04 | AC5 | PAID-D1 only | Open the report. | Cards `₹0.00`, `0 of 1 orders`, `₹0.00`, `0.00%`; the list shows `No discounts in this period` (proposed). |
