# 02 — Move a KOT through its stages — developer cases

Use case: [02-move-kot-through-stages.md](../02-move-kot-through-stages.md). Contract: [api-contract.md](../api-contract.md#post-apichefupdate-statuskotid). Fixtures: [README.md](./README.md#fixtures).

`POST /api/chef/update-status/<id>`, JSON, CHF-A's token unless stated; `<id>` is the KOT's hex unless stated. "Updated(L)" = 200 `{ status: true, message: "KOT status updated successfully", data: { kotStatus: "L" } }`. "Times" lists `preparing_at / rejected_at / completed_at`. No case is tagged: KITCH-D1 (server part) and KITCH-D2 are fixed in code (2026-12-04).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| KITCH-02-D01 | — (happy path, as the app) | KOT-P; `{ "status": 1 }` | Updated(Preparing) | status 1, `chefId` CHF-A, times now / NULL / NULL |
| KITCH-02-D02 | Business rule | KOT-P in turn: 1, 3, 4 | Updated(Preparing), (Completed), (Ready) | after 4: status 4; times `preparing_at` and `completed_at` both still set, `rejected_at` NULL; `chefId` CHF-A from the accept |
| KITCH-02-D03 | Business-rule bypass | KOT-R (Ready): `0`, then `2`, then `1`; KOT-P (Pending): `3`, then `4` | 409 `{ status: false, message: "Invalid status change", data: null }` each | unchanged |
| KITCH-02-D04 | Restaurant isolation | KOT-B's hex with CHF-A; `{ "status": 2 }`; then RAW(KOT-B) | hex: 404 `{ status: false, message: "KOT not found", data: null }`; RAW: 400 `{ "message": "Malformed URL." }` — Laravel refuses a path that isn't valid UTF-8 before routing (corrected 2026-12-04; was 404) | KOT-B unchanged |
| KITCH-02-D05 | Role | KOT-P `{ "status": 1 }` with WTR-A's token; then OWN-A's | 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` both | unchanged |
| KITCH-02-D06 | Input validation | (a) `{}` (b) `{ "status": "x" }` (c) KOT-P `9` (d) KOT-P `-1` (e) KOT-P `300` (f) RAW(KOT-P) `9` | (a) 422 `The status field is required.` (b) 422 `The status field must be an integer.` (c)–(e) 422 `The selected status is invalid.` (f) 400 `{ "message": "Malformed URL." }` (raw bytes in the path — see D04; corrected 2026-12-04) | unchanged |
| KITCH-02-D07 | Injection / Input validation | `<id>` = `xyz`; `' OR 1=1 --` (URL-encoded); `00000000000000000000000000000000`; `{ "status": 1 }` each | 404 `{ status: false, message: "KOT not found", data: null }` each | no `kots` row changed |
| KITCH-02-D08 | Over-posting | KOT-P moved to Preparing first; then `{ "status": 3, "chefId": "<OWN-B hex>", "kotNote": "x", "isPickedUp": 1, "kotNumber": "999" }` | Updated(Completed) | only status, `completed_at`, `updated_at` change; `chefId` stays CHF-A |
| KITCH-02-D09 | Concurrency | Two parallel calls on KOT-P (Pending): `1` and `2` | one Updated, the other 409 `{ status: false, message: "Invalid status change", data: null }` (row lock; PHPUnit checks a sequential second change) | status 1 or 2; never both `preparing_at` and `rejected_at` set |
| KITCH-02-D10 | Authentication / Account state / Super-admin | no token → 401; panel cookie only → 401; `GET` → 405; NOREST → 403; a chef token taken before that chef was switched off, KOT-P `1` → 403 `Your account is inactive.` | as listed | — |
| KITCH-02-D11 | Rate limiting | 60 calls in a minute on an unknown hex ID | all answered (404); no 429 | — |
| KITCH-02-D12 | Error hygiene | Inspect the bodies of D06 and D07 | fixed messages only; no exception text, no `error` field | — |
| KITCH-02-D13 | Business-rule bypass | KOT-R with `isPickedUp` 1 (set by SQL); `{ "status": 0 }` | 409 `{ status: false, message: "Invalid status change", data: null }` | unchanged |
| KITCH-02-D14 | Input validation | KOT-P's ID with dashes (8-4-4-4-12); `{ "status": 1 }` | Updated(Preparing) | KOT-P status 1 |
