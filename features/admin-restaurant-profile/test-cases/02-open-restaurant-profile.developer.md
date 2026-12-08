# 02 — Open a restaurant's profile — developer cases

Use case: [02-open-restaurant-profile.md](../02-open-restaurant-profile.md). Contract: [api-contract.md → Profile](../api-contract.md#profile), [Old URLs](../api-contract.md#old-urls-redirects). Fixtures: [README.md](./README.md#fixtures).

Read only: the database is unchanged after every case.

| ID | Category | Caller | Request / manipulation | Expected |
|---|---|---|---|---|
| ARP-02-D01 | — (happy path) | SESS | `GET /admin/restaurants/<REST-A hex>?range=7d` | 302 → `/admin/restaurants/<REST-A hex>/reports/sales-summary?range=7d`; following it gives 200 |
| ARP-02-D02 | — | SESS | `GET …/reports/sales-summary?range=today` and `?range=30d`, with paid REST-A orders this month and one 40 days ago | The header's Orders / Revenue this month are the same in both responses, and equal the current IST month's counted orders (the 40-day-old order excluded) |
| ARP-02-D03 | — | SESS | Each old URL of the redirect table with `?filter=30days`, then `?filter=bogus` | 301 to the new URL with `range=30d`; with `bogus`, no `range` |
| ARP-02-D04 | Input validation, isolation, error hygiene | SESS | `GET /admin/restaurants/<random 32-hex>`, `/admin/restaurants/xyz`, `/admin/restaurants/<REST-LEG hex>` | Blocked: ARP-Q12 (proposed: 404 page each time). Never a 500, and no SQL or exception text |
| ARP-02-D05 | Auth | none | `GET /admin/restaurants/<REST-A hex>/reports/sales-summary` without a session; `GET /admin/analytics/<REST-A hex>` without a session | 302 → `/` |
| ARP-02-D06 | Super-admin boundary | TOKEN-OWN-A | The same GETs with `Authorization: Bearer`, no session | 302 → `/` |
