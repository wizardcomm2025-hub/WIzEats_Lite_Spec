# 07 — View the Item-wise and Category-wise Sales reports — developer cases

Use case: [07-items-and-categories.md](../07-items-and-categories.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-07-D01 | — ; isolation | DAY-A and DAY-B; `item-wise-sales` | `items` ranks 1–3 as in AC1, `revenue_percent` "66.49" / "31.91" / "1.60"; `gross_sales` "1880.00"; `has_more` false; no REST-B items |
| LRP-07-D02 | Input validation | ITEMS-25; `page` 2; then `page` 0, `page` "a"; then `all` true | Page 2: 5 items, `has_more` false (page size 20, LRP-Q8 decided 2026-12-09). `page` 0 / "a": 422 `The page field must be at least 1.` / `The page field must be an integer.` `all`: 25 items |
| LRP-07-D03 | — | DAY-A; `category-wise-sales` | Starters, Mains, Drinks by revenue, each `items_sold` 1, with `items`; `total` { items_sold 3, qty 9, revenue "1880.00" } |
| LRP-07-D04 | Business rule (LRP-Q3) | ITEM-MOVED; yesterday | The item is under its current category, Mains (decided 2026-12-09) |
| LRP-07-D05 | Business rule | An item sold today, then its category deleted | A category row with `categoryId` null and `name` null |
