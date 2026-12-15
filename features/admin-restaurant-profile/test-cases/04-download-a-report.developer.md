# 04 — Download a report — developer cases

Use case: [04-download-a-report.md](../04-download-a-report.md). Contract: [api-contract.md → Downloads](../api-contract.md#downloads). Fixtures: [README.md](./README.md#fixtures).

**Changed by ARP-D20 (2026-12-15):** the request is `POST /admin/restaurants/<id>/reports/<report>/download` with SESS. It saves a `queued` row and returns the toast message; **the file is made by `php artisan reports:process`**, which D01–D07 run after the request. The file and its name are then read from the row (`fileName`, `filePath` on the `reports` disk), not from a response. D01–D09 below are written for the old streamed download: read "200 with headers" as "row `ready` with `fileName` …", and "one row" as "one row per request". The PDF cases stay Blocked (no PDF is built). D10–D18 are the new cases.

| ID | Category | Caller | Request / manipulation | Expected | Database after |
|---|---|---|---|---|---|
| ARP-04-D01 | — (happy path); isolation | SESS | NAME-SYM, `tax`, `?format=csv&from=2026-11-04&to=2026-12-03` | 200; `Content-Type: text/csv; charset=UTF-8`; `Content-Disposition: attachment; filename="the-wooddy-pizza_tax_report_2026-11-04_2026-12-03.csv"`; only NAME-SYM's orders | one `admin_report_downloads` row: ADM-1, NAME-SYM, `tax_report`, `csv`, 2026-11-04, 2026-12-03 |
| ARP-04-D02 | — | SESS | `sales-summary` with no `format`; `sales-trend` with no `format` | 200 PDF; 200 CSV | one row each |
| ARP-04-D03 | Input validation | SESS | `sales-summary?format=csv`; `tax?format=xlsx` | Blocked: ARP-Q12 (proposed: 404 both) | no row |
| ARP-04-D04 | — | SESS | `item-wise-sales` CSV with ORDER-PAID (₹1,050.00 of one item) | First line is the header only; money cells `"1050.00"` (no `₹`, no comma); every field in double quotes | one row |
| ARP-04-D05 | Injection | SESS | ITEM-FORMULA; `item-wise-sales` CSV | The item cell is `"'=HYPERLINK(""x"")"` | one row |
| ARP-04-D06 | Concurrency | SESS and SESS-B | The same download twice in parallel | 200 both; identical files | two rows, one per admin |
| ARP-04-D07 | Business-rule bypass | SESS | A range with no counted orders, `tax?format=csv` | Blocked: ARP-Q12 (proposed: 200, a header-only CSV) | Blocked: ARP-Q12 |
| ARP-04-D08 | Error hygiene | SESS | Force the PDF renderer to throw | 500 standard page `Server Error`; no exception text | no row |
| ARP-04-D09 | Auth; super-admin boundary | none; TOKEN-OWN-A | No session; bearer token only | 302 → `/` | no row |
| ARP-04-D10 | — (happy path) | SESS | `POST …/reports/tax/download` | 200 JSON `status: true`, `message: Report requested. Find it in Downloads.`; no file exists yet | one row: `queued`, own `superAdminId`, `userId` NULL, `progress` 0 |
| ARP-04-D11 | — | SESS | D10, then `reports:process` | The row is `ready`, `progress` 100, `filePath` = `admin/<id>_<fileName>`, `expiresAt` = `readyAt` + 7 days; the file exists and no `.part` is left | row `ready` |
| ARP-04-D12 | Idempotency | SESS | The same request twice before it is built; then by SESS-B | The same `id` for the same admin; SESS-B gets another | two rows |
| ARP-04-D13 | Isolation | SESS and SESS-B | `GET /admin/downloads` and its JSON; `GET /admin/downloads/<id>/file` of the other admin's row | Each admin sees only their own rows; the other admin's file is 404 | unchanged |
| ARP-04-D14 | Business rule | SESS | `GET …/file` of a `queued` row, an expired row, and a `ready` row whose file was deleted | 404 each | unchanged |
| ARP-04-D15 | Error hygiene | SESS | An unknown report key in a `queued` row; `reports:process` | Row `failed` with `error`; no file and no `.part`; then `POST /admin/downloads/<id>/retry` → `queued`; a `ready` unexpired row cannot be retried (404) | row `failed` → `queued` |
| ARP-04-D16 | Concurrency | — | A `processing` row idle for 30 minutes with `attempts` 1, and one with `attempts` 3 | The first is `queued` again; the second is `failed` | rows updated |
| ARP-04-D17 | Volume | SESS | Order History with 5 orders and a batch size of 2 | One file with the header and 5 rows; `ready` | row `ready` |
| ARP-04-D18 | Auth | none; TOKEN-OWN-A | `GET /admin/downloads`, `GET …/file`, `POST …/retry` without a session | 302 → `/` | no change |
| ARP-04-D19 | — (owner, ARP-D21) | TOKEN-OWN-A | `POST /api/reports/downloads/request` `{report: tax, from, to}`, then `reports:process`, then `GET /api/reports/downloads/<id>/file` | 200 `status: true`; the row is `queued` with `userId` = OWN-A and `superAdminId` NULL; after the run `ready`, file at `<REST-A hex>/<id>_<name>.csv` and nowhere else; the file download returns it | one row |
| ARP-04-D20 | Isolation (owner) | TOKEN-OWN-A, TOKEN-OWN-B | OWN-B lists and fetches OWN-A's file; OWN-A lists after an admin request exists | Only own rows listed; the other's file and an admin's row are 404 | unchanged |
| ARP-04-D21 | Input validation; auth (owner) | none; waiter; TOKEN-OWN-A | No token; waiter token; unknown report; no `to`; a future date; `to` before `from`; a range over 366 days | 401; 403; 422 each | no row |
| ARP-04-D22 | Business rule (ARP-D22) | — | An expired admin request, an expired owner request, a fresh ready one, a waiting one, a failed one older than 7 days and a recent failed one, an old `.part` and a new `.part`; `reports:cleanup`, twice | Both expired files and their rows deleted; the old failed row deleted; the fresh ready, waiting and recent failed rows kept with their files; the old `.part` deleted, the new one kept; the second run changes nothing | rows deleted |
