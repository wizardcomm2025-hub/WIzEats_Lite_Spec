# 02 — Mark a KOT delivered — developer cases

Use case: [02-mark-kot-delivered.md](../02-mark-kot-delivered.md). Contract: [api-contract.md](../api-contract.md#post-apiwaiterupdatepickedupstatuskotid). Fixtures: [README.md](./README.md#fixtures).

`POST /api/waiter/updatePickedUpStatus/<id>`, body `{}`, WTR-A's token unless stated; `<id>` is the KOT's hex unless stated. "Picked" = 200 `{ status: true, message: "KOT picked up status updated successfully", data: { kotId, kotNumber, pickedUp_at } }`. No case is tagged: the server parts of WAIT-D1 and WAIT-D2 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| WAIT-02-D01 | — (happy path, as the app) | KOT-R | Picked; `kotId` = KOT-R's hex | KOT-R `isPickedUp` 1, `pickedUp_at` now, `status` still 4 |
| WAIT-02-D02 | Error hygiene / Restaurant isolation | KOT-BR (REST-B) already has `isPickedUp` 1; pick up KOT-R | Picked — the reply holds KOT-R only | KOT-R picked up |
| WAIT-02-D03 | Restaurant isolation | KOT-BR's hex with WTR-A | 404 `{ status: false, message: "KOT not found", data: null }` | KOT-BR unchanged |
| WAIT-02-D04 | Restaurant isolation | RAW(KOT-BR) with WTR-A | 400 `{ "message": "Malformed URL." }` — Laravel refuses a path that isn't valid UTF-8 before routing (corrected 2026-12-04; was 404) | KOT-BR unchanged |
| WAIT-02-D05 | Business-rule bypass | KOT-P (status 0) | 409 `{ status: false, message: "KOT is not ready for pickup", data: null }` | KOT-P unchanged |
| WAIT-02-D06 | Role | KOT-R with CHF-A's token; with OWN-A's | 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` both | KOT-R unchanged |
| WAIT-02-D07 | Input validation / Injection | `<id>` = `xyz`; `' OR 1=1 --` (URL-encoded); `00000000000000000000000000000000` | 404 `{ status: false, message: "KOT not found", data: null }` each | no row changed |
| WAIT-02-D08 | Over-posting | KOT-R with body `{ "isPickedUp": 0, "status": 1, "restaurantId": "<REST-B hex>", "pickedUp_at": "2020-01-01 00:00:00" }` | Picked | only `isPickedUp` (1) and `pickedUp_at` (now) change |
| WAIT-02-D09 | Concurrency | Two parallel calls for KOT-R | one Picked, the other 409 `KOT already picked up` (row lock; PHPUnit checks a sequential second call) | `isPickedUp` 1, one `pickedUp_at` |
| WAIT-02-D10 | Authentication / Account state / Super-admin | no token → 401; panel cookie only → 401; `GET` → 405; NOREST → 403; WTR-A-OFF old token → 403 `Your account is inactive.` | as listed | — |
| WAIT-02-D11 | Rate limiting | 60 calls in a minute on an unknown hex ID | all answered (404); no 429 | — |
| WAIT-02-D12 | Error hygiene | Inspect the bodies of D03, D05, D07 | fixed messages only; no exception text, no `error` field, no other restaurant's data | — |
| WAIT-02-D13 | Input validation | KOT-R's ID with dashes | Picked | KOT-R picked up |
| WAIT-02-D14 | Business rule | KOT-RP (already picked up) | 409 `{ status: false, message: "KOT already picked up", data: null }` | `pickedUp_at` unchanged |
| WAIT-02-D15 | Business rule | KOT-RP picked up today, KOT-R not; a REST-B KOT picked up today; `ready-kots` `{ "pickedUp": true }` | 200 `Picked up KOTs fetched successfully`, `data` = [KOT-RP] with `pickedUp_at` — no KOT-R, nothing from REST-B | — |
