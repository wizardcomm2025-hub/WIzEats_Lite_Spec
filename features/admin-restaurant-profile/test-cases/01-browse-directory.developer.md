# 01 — Browse the restaurant directory — developer cases

Use case: [01-browse-directory.md](../01-browse-directory.md). Contract: [api-contract.md → Directory](../api-contract.md#directory). Fixtures: [README.md](./README.md#fixtures).

All requests: `GET /admin` with SESS unless stated. D01–D09 are read only: the database is unchanged after them. D10–D13 post to the status switch (ARP-D19); restore REST-A to `status` 1 afterwards.

| ID | Category | Caller | Request / manipulation | Expected |
|---|---|---|---|---|
| ARP-01-D01 | — (happy path) | SESS | REST-30; `?page=2` | 200; page 1 lists 25 onboarded restaurants; page 2 lists 5; REST-LEG on neither |
| ARP-01-D02 | — | SESS | PAID-AT fixtures on REST-A (today), REST-B (3 Dec); none on REST-OFF | Rows ordered REST-A, REST-B, …, REST-OFF last; REST-OFF's cell `No orders yet` |
| ARP-01-D03 | — | SESS | `?status=pending`; `?status=inactive` | Only REST-P; only REST-OFF. The counts are the same on both responses |
| ARP-01-D04 | — | SESS | `?q=<owner name of a page-2 restaurant>` | 200, exactly that restaurant |
| ARP-01-D05 | — | SESS | `?q=<REST-A ID upper case with dashes>`; `?q=<REST-A ID lower case>` | REST-A only, both times |
| ARP-01-D06 | Input validation | SESS | `?status=xyz&sort=abc&dir=sideways&page=abc` | 200; all restaurants, by last order newest first, page 1 |
| ARP-01-D07 | Injection, error hygiene | SESS | `?q=' OR 1=1 --`; `?q=<script>alert(1)</script>`; `?q=बombay` | 200; first: no rows (no SQL error); second: no rows, the text is shown escaped in the search box; third: the matching restaurants. No response contains SQL or exception text |
| ARP-01-D08 | Auth | none | no session cookie | 302 → `/` |
| ARP-01-D09 | Super-admin boundary | TOKEN-OWN-A | `Authorization: Bearer <token>`, no session | 302 → `/` (the bearer token is ignored) |
| ARP-01-D10 | Business rule (ARP-D19) | SESS | `POST /admin/restaurants/<REST-A>/status` `isActive=0`, then `isActive=1` | 302 back each time, with `<name> is now Inactive.` / `<name> is now Active.`; `restaurants.status` 0 then 1; `isApproved` unchanged |
| ARP-01-D11 | Input validation | SESS | the same route with no `isActive`; with `isActive=maybe`; with `{id}` = 32 zeros | First two: 302 with a validation error on `isActive`; third: 404. Nothing saved |
| ARP-01-D12 | Auth, super-admin boundary | none; TOKEN-OWN-A | the same route with no session; with only a bearer token | 302 → `/`; `restaurants.status` unchanged |
| ARP-01-D13 | Business rule (ARP-D19, X-D2) | SESS, then OWN-A token | turn REST-A off; `POST /api/restaurants/showDetails` as OWN-A; turn it on; repeat | While off: 403 `{ "status": false, "message": "Your restaurant is inactive." }`; after: 200 |
