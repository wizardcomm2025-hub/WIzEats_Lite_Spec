# 01 — Open the Reports list — developer cases

Use case: [01-open-reports-list.md](../01-open-reports-list.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-01-D01 | Role | WTR-A's and CHEF-A's tokens; `POST /api/reports/sales-summary` | 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }` both |
