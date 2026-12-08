# 03 — View the Sales Summary — developer cases

Use case: [03-sales-summary.md](../03-sales-summary.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-03-D01 | — (happy path) | DAY-A; `sales-summary` | `kpi` { total_revenue "1928.00", total_orders 3, avg_order_value "642.67", table_turnover_rate "0.50" }; `revenue_breakdown` { cash "1350.00", upi "578.00", total "1928.00", split_orders 1 }; `bill` { gross_sales "1880.00", discount "40.00", taxable_value "1840.00", cgst "46.00", sgst "46.00", rounding "-4.00", total_revenue "1928.00" }; `top_selling` Paneer Tikka (5, "1250.00"), Masala Dosa (3, "600.00"), Lassi (1, "30.00") |
| LRP-03-D02 | Business rule (LRP-D5) | CH-ALL; then CH-OFF | `channels` has DINE_IN, TAKEAWAY, DELIVERY, ROOM_SERVICE, each 1 order, 25.00 %; under CH-OFF DELIVERY is still listed |
| LRP-03-D03 | Business rule (LRP-D7) | NO-DINEIN | `table_turnover_rate` null |
| LRP-03-D04 | Business rule (LRP-Q2) | SHORT-PAID only | Today's rule kept (LRP-D4): `total_revenue` "450.00", `bill.gross_sales` etc. from the order (sum to 500.00). Blocked: LRP-Q2 for the document's rule (500.00) |
