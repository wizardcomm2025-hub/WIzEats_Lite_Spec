# 02 — Pick a date range — developer cases

Use case: [02-pick-a-date-range.md](../02-pick-a-date-range.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-02-D01 | — (happy path) | DAY-A; `sales-summary` | 200 `Sales summary fetched successfully`; `data.range` = { today, today }; `order_count` 3 |
| LRP-02-D02 | — | DAY-A plus a paid order 6 days ago and one 7 days ago; `sales-summary` with `from` = today − 6 | `order_count` 4 (the order 7 days ago is out) |
| LRP-02-D03 | Business-rule bypass | ORDER-LIVE only | `order_count` 0; every figure 0 |
| LRP-02-D04 | — | No orders today | 200; `order_count` 0; money fields `"0.00"`; lists empty |
| LRP-02-D05 | Error hygiene | Force the report service to throw | 500 `{ "status": false, "message": "Failed to fetch sales summary", "data": null }`; no `error` key, no exception text |
| LRP-02-D06 | Auth; role | (a) no token (b) WTR-A (c) CHEF-A; `tax` | (a) 401 `Unauthenticated.` (b)(c) 403 `You do not have permission to perform this action` |
| LRP-02-D07 | Account state | OWN-A switched off; REST-A not approved; REST-A switched off (AUTH fixtures) | 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.` |
| LRP-02-D08 | Restaurant isolation | DAY-A and DAY-B; OWN-A calls `sales-summary` | `order_count` 3; no REST-B figures |
| LRP-02-D09 | Input validation | (a) `{}` (b) `from` > `to` (c) `from` `"x"` (d) `to` tomorrow (e) 400-day range | 422 (a) `The from field is required.` (b) `The to field must be a date after or equal to from.` (c) `The from field must be a valid date.` (d)(e) Decided 2026-12-09 (LRP-Q7): 422 |
| LRP-02-D10 | Over-posting; injection | Body adds `"restaurantId": "<REST-B hex>"`; then `from` = `"2026-12-08' OR 1=1 --"` | First: REST-A's figures only. Second: 422 `The from field must be a valid date.` |
| LRP-02-D11 | Business rule (LRP-Q1) | LATE-NIGHT; `sales-summary` for yesterday, then today | Counted yesterday, not today (LRP-D3: the order's creation day; the document's payment-time rule was decided against, LRP-Q1, 2026-12-09) |
| LRP-02-D12 | Business rule (LRP-Q4) | An order created and paid at 00:30 IST today | Counted today (IST calendar days; no business-day cut-off, LRP-Q4 decided 2026-12-09) |
