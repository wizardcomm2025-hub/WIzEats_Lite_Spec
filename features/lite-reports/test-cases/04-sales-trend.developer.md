# 04 — View the Sales Trend Report — developer cases

Use case: [04-sales-trend.md](../04-sales-trend.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-04-D01 | — | DAY-A; `from` = today − 14, no `group` | `group` "daily"; `available_groups` ["daily","weekly"]; 15 rows |
| LRP-04-D02 | — | DAY-A; today | One row; `available_groups` [] |
| LRP-04-D03 | Business rule | Orders on 31 Oct, 5 Nov, 12 Nov; `from` 2026-10-31, `to` 2026-11-14, `group` weekly | `rows` labels `31 Oct–1 Nov`, `2–8 Nov`, `9–14 Nov`; `from` / `to` per row; orders 1 each |
| LRP-04-D04 | Business rule (LRP-D4) | SHORT-PAID and DAY-A today | Today's row revenue "2378.00" (1928 + 450, collected). Blocked: LRP-Q2 for "2428.00" |
| LRP-04-D05 | Input validation; injection | (a) `group` "yearly" (b) `group` monthly for a 7-day range (c) `group` "daily'--" | 422 (a)(c) `The selected group is invalid.` (b) Blocked: LRP-Q7 (proposed: 422 `The selected group is invalid.`) |
