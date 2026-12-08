# 05 — View the Payment Mode and Order Channel reports — tester cases

Use case: [05-payments-and-channels.md](../05-payments-and-channels.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-05-T01 | AC1, AC2 | DAY-A | Open Payment Mode on `Today`. | Tiles `Cash ₹1,350.00`, `UPI ₹578.00`, total `₹1,928.00`. Table: `Cash only` 1 · ₹1,050.00 · 54.46 %; `UPI only` 1 · ₹378.00 · 19.61 %; `Split` 1 · ₹500.00 (cash ₹300.00, UPI ₹200.00) · 25.93 %; `Total` 3 · ₹1,928.00 · 100.00 %. |
| LRP-05-T02 | AC3 | DAY-A plus paid orders on other days | `30 days`; compare with Sales Summary on `30 days`. | Total row Orders = Total Orders; Amount = Total Revenue. |
| LRP-05-T03 | AC4 | DAY-A | Open Order Channel on `Today`. | Dine In 2 · 66.67 % · ₹1,550.00 · 80.39 % · ₹775.00 · `0.5x`; Takeaway 1 · 33.33 % · ₹378.00 · 19.61 % · ₹378.00 · blank; Total 3 · ₹1,928.00. |
| LRP-05-T04 | AC5, AC6 | CH-ALL; then CH-OFF | Open Order Channel. | Four rows; only Dine In has a turnover value. Under CH-OFF, Delivery still shows its order. |
| LRP-05-T05 | AC7 | CH-ALL | Look at the donut; tap the Delivery slice, then the Takeaway legend item. | Orange, dark navy, blue and purple slices; `Most popular` named; the tapped slice is highlighted each time. |
