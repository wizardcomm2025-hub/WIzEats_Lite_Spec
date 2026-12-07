# Reports — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-12, re-checked 2026-11-24 (API commit d54d6c8; `ReportService` changed 2026-11-18 / 19) and 2026-12-07 (API commit `c3ad05f`: RPT-D1, RPT-D2 and the server part of RPT-D3 fixed). The earlier behaviour is in [README → Decisions](./README.md#decisions) (history).

| Endpoint | Middleware | Rate limit | Roles (X-D1, since 2026-12-07) | Use case |
|---|---|---|---|---|
| `POST /api/reports/dashboard-summary` | `auth:sanctum`, `restaurant.tenant`, `role:owner` | none | owner | [01](./01-view-dashboard.md) |
| `POST /api/reports/top-selling-items` | same | none | owner | [01](./01-view-dashboard.md) |
| `POST /api/reports/order-count-by-channel` | same | none | owner | [01](./01-view-dashboard.md) |
| `POST /api/reports/revenue-and-order-trend` | same | none | owner | [02](./02-see-trends.md) |
| `POST /api/reports/get-all-items` | same | none | owner | [03](./03-export-report.md) |
| `POST /api/reports/get-all-orders` | same | none | owner | [03](./03-export-report.md) |

The role is compared in any letter case. Waiters and chefs → 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` (since 2026-12-07, RPT-D3). The common failures: no or invalid token → 401 `{ "message": "Unauthenticated." }`; no `restaurantId` → 403 `Restaurant context missing`; `GET` → 405. Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.` Validation failures: 422 `{ "status": false, "message": "<first error>", "errors": { … } }`. Figures: [data-model.md](./data-model.md).

Errors: every 500 is `{ "status": false, "message": "<fixed text>", "data": null }` — no `error` key and no exception text, also when an exception escapes the service (the controller catches it; since 2026-12-07, RPT-D3 / X-D5). The fixed texts are listed per endpoint below.

All periods and dates are IST calendar days, converted to UTC bounds for the query (since 2026-12-07, RPT-D2).

---

## Period endpoints (`dashboard-summary`, `top-selling-items`, `order-count-by-channel`)

| Field | Rule |
|---|---|
| `filter_type` | required; `today`, `yesterday`, `last_7_days` (today + 6 days before), `last_15_days` (today + 14), `last_30_days` (today + 29) |

| Endpoint | 200 body | 500 message |
|---|---|---|
| `dashboard-summary` | `{ "status": true, "message": "Dashboard summary fetched successfully", "data": { "total_revenue", "total_orders", "avg_order_value", "table_turnover_rate", "revenue_breakdown": { "cash", "upi" } } }` | `Error fetching dashboard summary` |
| `top-selling-items` | `{ "status": true, "message": "Top selling items fetched successfully", "data": [ { "menuItemName", "total_quantity", "total_amount" } ] }` | `Failed to fetch top selling items` |
| `order-count-by-channel` | `{ "status": true, "message": "Order count by channel fetched successfully", "data": [ { "orderChannelId", "orderChannel", "orderChannelName", "total_orders", "orderChannelpercentage" } ] }` | `Failed to fetch order count by channel` |

## `POST /api/reports/revenue-and-order-trend`

| Field | Rule |
|---|---|
| `trend_type` | required; `daily`, `weekly` or `monthly` |

200 `{ "status": true, "message": "Revenue & order trend fetched successfully", "data": { "revenue": [ … ], "orders": [ … ] } }`; `daily` lists Monday first (`day_number` Monday = 1). Error: 500 `Failed to fetch revenue trend`.

## `POST /api/reports/get-all-items`

| Field | Rule |
|---|---|
| `startDate` | nullable date (default today), an IST date |
| `endDate` | nullable date, ≥ `startDate` (default today), an IST date |

200 `{ "status": true, "message": "items fetched successfully", "data": [ { "menuItemName", "quantity", "total", "last_created" } ] }` — only lines of paid orders whose completed payments cover the grand total (RPT-D1). Error: 500 `Failed to fetch items`.

## `POST /api/reports/get-all-orders`

Same fields as `get-all-items` (IST dates since 2026-11-19).

| Situation | HTTP | Body |
|---|---|---|
| OK | 200 | `{ "status": true, "message": "Orders fetched successfully", "data": [ { orderId (hex), orderChannel, tableId (hex or null), roomId (hex or null), grandTotal, orderStatus, paymentStatus ("Paid" / "Unpaid"), created_at (IST) } ] }` — newest first. `grandTotal` is a plain decimal string (`"1050.00"`, since 2026-12-07 — RPT-D3) |
| Error | 500 | `{ "status": false, "message": "Failed to fetch orders", "data": null }` |
