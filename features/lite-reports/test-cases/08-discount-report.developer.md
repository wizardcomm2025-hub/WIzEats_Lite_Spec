# 08 — View the Discount Report — developer cases

Use case: [08-discount-report.md](../08-discount-report.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-08-D01 | — ; isolation | DAY-A and a discounted DAY-B order; `discount` | `summary` { total_discount "40.00", discounted_orders 1, total_orders 3, avg_discount "40.00", discount_percent_of_gross "2.13" }; `orders` one row { orderNumber, created_at (IST), channel "TAKEAWAY", gross_bill "400.00", discount_amount "40.00", discount_percent "10.00", bill_after_discount "360.00" }; no REST-B order |
| LRP-08-D02 | — | DISC-25; `page` 1, then 2 | Newest first; `has_more` true then false (page size 20, LRP-Q8 decided 2026-12-09) |
| LRP-08-D03 | — | PAID-D1 only | `summary` zeros with `total_orders` 1; `orders` [] |
