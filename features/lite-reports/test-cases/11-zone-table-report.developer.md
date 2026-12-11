# 11 — Zone/Table Wise Report — developer cases

Use case: [11-zone-table-report.md](../11-zone-table-report.md). Contract: [api-contract.md](../api-contract.md). Implemented in `tests/Feature/AdminRestaurantProfile/KotZoneCashReportsTest.php` (app endpoint and panel together).

Fixture KZC-DAY (today, one restaurant): zones Main Hall (2 tables) and Balcony (1 table); A/1 and A/2 paid Dine In at Main Hall 1 (cash 525; cash 600 with 75 change); A/3 paid Takeaway split (cash 300 with 100 change + UPI 325); A/4 unpaid Takeaway; one KOT on each order (A/1 picked up, A/2 preparing, A/3 ready, A/4 new); another restaurant with a KOT. OWN-A's token, body `{ "from": "<today>", "to": "<today>" }`.

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-11-D01 | — | `zone-table` | `summary` { dine_in_revenue "1050.00", dine_in_orders 2, avg_order_value "525.00", avg_time_occupied_minutes null }; Takeaway orders not counted |
| LRP-11-D02 | — | `zone-table` | `zones[0]` Main Hall { orders 2, revenue_percent "100.00", table_turnover_rate "1.00" }; its first table row 2 orders, the second `idle` with `avg_order_value` null; `zones[1]` Balcony with zeros |
| LRP-11-D03 | — | `zone-table` | `total` { tables 3, orders 2, table_turnover_rate "0.67" } |
