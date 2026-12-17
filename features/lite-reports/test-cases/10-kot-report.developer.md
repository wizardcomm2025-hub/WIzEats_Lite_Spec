# 10 — KOT Report — developer cases

Use case: [10-kot-report.md](../10-kot-report.md). Contract: [api-contract.md](../api-contract.md). Implemented in `tests/Feature/AdminRestaurantProfile/KotZoneCashReportsTest.php` (app endpoint and panel together).

Fixture KZC-DAY (today, one restaurant): zones Main Hall (2 tables) and Balcony (1 table); A/1 and A/2 paid Dine In at Main Hall 1 (cash 525; cash 600 with 75 change); A/3 paid Takeaway split (cash 300 with 100 change + UPI 325); A/4 unpaid Takeaway; one KOT on each order (A/1 picked up, A/2 preparing, A/3 ready, A/4 new); another restaurant with a KOT. OWN-A's token, body `{ "from": "<today>", "to": "<today>" }`.

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-10-D01 | — ; isolation | `kot` | `summary` { kots_sent 4, orders_with_kots 4, paid_orders 3, open_orders 1, items_sent 8, avg_kots_per_order "1.00" }; the other restaurant's KOT absent |
| LRP-10-D02 | — | `kot` | newest first (`A/4/KO-1`, `order_paid` false); a row's `items` [ { name "Paneer Tikka", qty 2 } ]; `note` "Less spicy" on A/3; `for` "Main Hall · Main Hall 1" on A/1; no `status` key |
| LRP-10-D03 | Paging | 20 more KOTs; `page` 1, then 2 | 20 rows and `has_more` true; then 4 rows; `total_kots` 24 |
| LRP-10-D04 | Empty | another restaurant | `kots_sent` 0 |
| LRP-10-D05 | Auth | no token | 401 |
| LRP-10-D06 | Business rule; Fixed in code 2026-12-17 (LRP-D25) (proposed field, LRP-Q16) | `kot` with `channelCode` of Takeaway; then of Dine In; then without it | Takeaway: `kots_sent` 2, `paid_orders` 1, `open_orders` 1, rows A/4 and A/3; Dine In: `kots_sent` 2 (A/2, A/1); without: 4, as D01 |
| LRP-10-D07 | Input; Fixed in code 2026-12-17 (LRP-D25) | `kot` with `channelCode` "NOPE" | 422 `The selected channel code is invalid.` |
