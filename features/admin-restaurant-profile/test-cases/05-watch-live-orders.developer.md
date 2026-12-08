# 05 — Watch live orders — developer cases

Use case: [05-watch-live-orders.md](../05-watch-live-orders.md). Contract: [api-contract.md → Profile](../api-contract.md#profile). Fixtures: [README.md](./README.md#fixtures).

Read only: the database is unchanged after every case.

| ID | Category | Caller | Request / manipulation | Expected |
|---|---|---|---|---|
| ARP-05-D01 | — (happy path) | SESS | `GET …/<REST-A>/orders/live` with `Accept: application/json`; ORDER-LIVE, ORDER-STALE | 200 JSON; `orders` = [ORDER-STALE, ORDER-LIVE] (oldest first); ORDER-STALE `stale: true`, ORDER-LIVE `stale: false` |
| ARP-05-D02 | — ; isolation | SESS | As D01 plus ORDER-PAID, and a live REST-B order | Neither ORDER-PAID nor the REST-B order is listed |
| ARP-05-D03 | — | SESS | `?channel=TAKEAWAY` (JSON) | Only Takeaway orders in `orders`; `summary` still counts all live orders |
| ARP-05-D04 | Auth; super-admin boundary | none; TOKEN-OWN-A | `GET …/<REST-A>/orders/<ORDER-LIVE hex>` | 302 → `/` |
| ARP-05-D05 | Auth; error hygiene | none; SESS | `GET …/orders/live` (JSON) without a session; then with SESS while the database is unavailable | 302 → `/` (or 401 `{ "message": "Unauthenticated." }` with `Accept: application/json`); 500 with no exception text |
| ARP-05-D06 | Restaurant isolation; input validation | SESS | `GET …/<REST-A>/orders/<REST-B order hex>`; `…/orders/xyz` | Blocked: ARP-Q12 (proposed: 404, no order data in the body) |
