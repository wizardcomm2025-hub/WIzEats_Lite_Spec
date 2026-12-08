# 05 — View the Payment Mode and Order Channel reports — developer cases

Use case: [05-payments-and-channels.md](../05-payments-and-channels.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-05-D01 | — (happy path) | DAY-A; `payment-mode` | `collected` { cash "1350.00", upi "578.00", total "1928.00" }; `by_type` CASH_ONLY (1, "1050.00", "54.46"), UPI_ONLY (1, "378.00", "19.61"), SPLIT (1, "500.00", "25.93", cash_part "300.00", upi_part "200.00"); `total` (3, "1928.00") |
| LRP-05-D02 | Business rule (LRP-D6) | A split order paid CASH 600 received, 100 change + UPI 200, `grandTotal` 700 | SPLIT amount "700.00", cash_part "500.00", upi_part "200.00" |
| LRP-05-D03 | — | DAY-A; `order-channel` | DINE_IN (2, "66.67", "1550.00", "80.39", "775.00", turnover "0.50"); TAKEAWAY (1, "33.33", "378.00", "19.61", "378.00", turnover null); `most_popular` "DINE_IN"; `total` (3, "1928.00") |
| LRP-05-D04 | Business rule (LRP-D5) | CH-OFF; then REST-A with Delivery enabled and no Delivery orders | DELIVERY listed with its order; then DELIVERY listed with 0 orders, "0.00" |
