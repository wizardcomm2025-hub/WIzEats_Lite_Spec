# 12 — Cash Report — developer cases

Use case: [12-cash-report.md](../12-cash-report.md). Contract: [api-contract.md](../api-contract.md). Implemented in `tests/Feature/AdminRestaurantProfile/KotZoneCashReportsTest.php` (app endpoint and panel together).

Fixture KZC-DAY (today, one restaurant): zones Main Hall (2 tables) and Balcony (1 table); A/1 and A/2 paid Dine In at Main Hall 1 (cash 525; cash 600 with 75 change); A/3 paid Takeaway split (cash 300 with 100 change + UPI 325); A/4 unpaid Takeaway; one KOT on each order (A/1 picked up, A/2 preparing, A/3 ready, A/4 new); another restaurant with a KOT. OWN-A's token, body `{ "from": "<today>", "to": "<today>" }`.

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-12-D01 | — | `cash` | `summary` { cash_payments 3, cash_received "1425.00", change_given "175.00", net_cash "1250.00" }; `check` { matches true, payment_mode_cash "1250.00" } |
| LRP-12-D02 | Split | `cash` | newest first: A/3 { split true, cash_part "200.00", bill_total "525.00", cash_received "300.00", change_given "100.00" }; `by_day` one row |
| LRP-12-D03 | One source | `cash`, then `payment-mode` | `payment-mode` `collected.cash` is "1250.00", equal to `net_cash` |
| LRP-12-D04 | Panel | Sales Summary | the Cash box card shows ₹1,425.00, ₹175.00, ₹1,250.00 and `3 cash payments` |
