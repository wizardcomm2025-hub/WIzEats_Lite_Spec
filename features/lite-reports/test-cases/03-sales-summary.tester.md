# 03 — View the Sales Summary — tester cases

Use case: [03-sales-summary.md](../03-sales-summary.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-03-T01 | AC1, AC2 | DAY-A | Open Sales Summary on `Today`. | KPI cards `₹1,928.00`, `3`, `₹642.67`, `0.5x` (`Dine In only`). Revenue Breakdown `Cash ₹1,350.00`, `UPI ₹578.00`, `Total collected ₹1,928.00`, `Includes 1 split-payment order`. |
| LRP-03-T02 | AC3, AC4 | DAY-A | Scroll to Order Channels and Tax and Discount. | Dine In 2 (66.67 %) in orange, Takeaway 1 (33.33 %) in dark navy, `Most popular Dine In`. `Gross sales ₹1,880.00`, `Discount −₹40.00`, `Taxable value ₹1,840.00`, `CGST ₹46.00`, `SGST ₹46.00`, `Rounding −₹4.00`, `Total Revenue ₹1,928.00`. |
| LRP-03-T03 | AC5 | DAY-A | Scroll to Top Selling. | `#1 Best seller` Paneer Tikka, 5 sold, ₹1,250.00; then Masala Dosa 3 (₹600.00), Lassi 1 (₹30.00). |
| LRP-03-T04 | AC6 (accepted LRP-D15) | DAY-A, `7 days` | Tap each link: the `View report ›` links, `Tax report ›` and `Discount report ›`. | Payment Mode, Order Channel, Tax, Discount, Item-wise and Sales Trend open; each shows `7 days`' range. |
| LRP-03-T05 | AC7 | DAY-A | Look at the trend cards on `Today`. | No toggle; each chart shows one value with today's date. |
| LRP-03-T06 | AC8 | CH-ALL | Look at Order Channels. | Four channels in four colours; counts add up to Total Orders. |
| LRP-03-T07 | Alt: no Dine In | NO-DINEIN | Look at the turnover card. | Decided 2026-12-09 (LRP-Q8): `—`. |
| LRP-03-T08 | AC9 | DAY-A | Open Sales Summary on `Today`. Look at the KPI cards and the Cash box card. Tap the Cash box link. | `Items Sold` showing `9 items sold` as the second line of the `Total Orders` card (LRP-D28, built 2026-12-17). A Cash box card with `Cash received`, `Change given`, `Net cash` and the number of cash payments, the same figures as the Cash Report for `Today`. The link opens the Cash Report on `Today`. |
| LRP-03-T09 | AC11 (LRP-D28, fixed in the app 2026-12-17) | DAY-A | Open Sales Summary on `Today`, on a phone and then on a tablet. Count the KPI cards. | Four KPI cards, with the five figures on screen: `₹1,928.00`, `3` with `9 items sold` under it (`Items Sold`), `₹642.67`, `0.5x` (`Dine In only`). Phone: two rows of two. Tablet: one row of four. Nothing is cut off. |
