# 06 — View the Day-wise Sales and Tax reports — developer cases

Use case: [06-day-wise-and-tax.md](../06-day-wise-and-tax.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-06-D01 | — | DAY-A; `day-wise-sales` with `from` = today − 6 | 7 `days` oldest first; today { orders 3, gross_sales "1880.00", discount "40.00", taxable_value "1840.00", cgst "46.00", sgst "46.00", rounding "-4.00", total_revenue "1928.00", cash "1350.00", upi "578.00" }; other days zeros; `total` equals today |
| LRP-06-D02 | — | DAY-A; `tax` | `summary` { "1840.00", "46.00", "46.00", "92.00" }; `by_rate` one row (rate "5.00"); `by_day` one row; `total` equals `summary` |
| LRP-06-D03 | Business rule (LRP-D12) | RATES-2; `tax` 7 days | `by_rate` rows "0.00" (1 order, taxable from that order, gst "0.00") and "5.00"; the 0 % order counts in `summary.taxable_value` |
| LRP-06-D04 | Business rule | One order with `taxAmount` 0.05 | cgst "0.03", sgst "0.03" (equal, ARP-D13), total_gst "0.05" |
