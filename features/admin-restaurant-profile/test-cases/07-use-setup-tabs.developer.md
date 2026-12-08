# 07 — Use the Menu, Tables & Zones and Users tabs — developer cases

Use case: [07-use-setup-tabs.md](../07-use-setup-tabs.md). Contract: [api-contract.md](../api-contract.md#saves-unchanged-routes-changed-rules). Fixtures: [README.md](./README.md#fixtures). The save routes' other cases are MENU-03, TBL-03 and STAFF-04.

| ID | Category | Caller | Request / manipulation | Expected | Database after |
|---|---|---|---|---|---|
| ARP-07-D01 | — (happy path) | SESS | MENU-A; `GET …/<REST-A>/menu/items?category=<C1 hex>`; `?q=<part of a C1 name>&category=<C1 hex>`; `?category=<REST-B category hex>` | 200; C1's 4 items; the match only; the last: no items (REST-B's category shows nothing of REST-B) | unchanged |
| ARP-07-D02 | Input validation; business-rule bypass | SESS (+ CSRF) | `POST /admin/user/update` `{ id: <OWN-A>, name: <same>, role: "owner", status: 0 }` | 422; message Blocked: ARP-Q12 | OWN-A `status` still 1 |
