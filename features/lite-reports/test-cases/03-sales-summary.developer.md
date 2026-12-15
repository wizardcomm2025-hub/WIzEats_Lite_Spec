# 03 — View the Sales Summary — developer cases

Use case: [03-sales-summary.md](../03-sales-summary.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-03-D01 | — (happy path) | DAY-A; `sales-summary` | `kpi` { total_revenue "1928.00", total_orders 3, items_sold 9, avg_order_value "642.67", table_turnover_rate "0.50" }; `cash_box` { cash_received "1350.00", change_given "0.00", net_cash "1350.00", cash_payments 2 } equal to the `cash` report summary and to `revenue_breakdown.cash`; `revenue_breakdown` { cash "1350.00", upi "578.00", total "1928.00", split_orders 1 }; `bill` { gross_sales "1880.00", discount "40.00", taxable_value "1840.00", cgst "46.00", sgst "46.00", rounding "-4.00", total_revenue "1928.00" }; `top_selling` Paneer Tikka (5, "1250.00"), Masala Dosa (3, "600.00"), Lassi (1, "30.00") |
| LRP-03-D02 | Business rule (LRP-D5) | CH-ALL; then CH-OFF | `channels` has DINE_IN, TAKEAWAY, DELIVERY, ROOM_SERVICE, each 1 order, 25.00 %; under CH-OFF DELIVERY is still listed |
| LRP-03-D03 | Business rule (LRP-D7) | NO-DINEIN | `table_turnover_rate` null |
| LRP-03-D04 | Business rule (LRP-Q2) | SHORT-PAID only | Bill total (LRP-Q2, decided 2026-12-09): `kpi.total_revenue` and `bill.total_revenue` "500.00"; `revenue_breakdown` { cash "450.00", upi "0.00", total "450.00" } (collected) |
| LRP-03-D05 | Backward compatibility (AC10) | App with the API stubbed: the `sales-summary` reply for DAY-A without `cash_box` | The page renders; no Cash box card; no error or crash; `Items Sold` still shows from `kpi.items_sold` |
