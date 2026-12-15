# 09 — Download a report — developer cases

Use case: [09-download-a-report.md](../09-download-a-report.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Report endpoints are proposed (LRP-Q6). The server side of the CSV requests (queue, file, owner-only, 366-day limit) is covered by ARP-04-D19 in [the ARP cases](../../admin-restaurant-profile/test-cases/04-download-a-report.developer.md); the rows below are the app's side (LRP-D20, unit tests in `__tests__/` or a stubbed API).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-09-D01 | — | App CSV writer (the phone fallback; unit test in the app, `__tests__/`) given DAY-A's `day-wise-sales` response | Output: a header row; money as `"1928.00"`; every field quoted; one row per day plus Total |
| LRP-09-D02 | Injection | App CSV writer (the phone fallback) given items `=HYPERLINK("x")`, `+1`, `-1`, `@a` and `Tikka, Paneer` | Cells `"'=HYPERLINK(""x"")"`, `"'+1"`, `"'-1"`, `"'@a"`, `"Tikka, Paneer"` |
| LRP-09-D03 | — | App with the API stubbed: the owner taps `CSV` on Tax for `from` 2026-11-01, `to` 2026-11-04 | One `POST /api/reports/downloads/request` with `report`, `from` 2026-11-01 and `to` 2026-11-04 (and `group` only on Sales Trend); the toast shows the response's `message`; no file is written on the phone. The slug the app sends: LRP-Q10 |
| LRP-09-D04 | Fallback | Same, the stub answers 404, then 405, then 422 on `report` for Day-wise | The app builds the CSV on the phone each time (the file as in D01). Blocked: LRP-Q10 for the real codes |
| LRP-09-D05 | Fallback | Same for Sales Summary, the stub answers 404 / 405 / 422 | No file; the toast `The CSV isn't available yet. Try again later.` |
| LRP-09-D06 | — | App with the API stubbed: `My Downloads` opens; the stub returns `pending` 2, then 1, then 0 | `POST /api/reports/downloads` with `{page: 1}` first; then again about every 3 s while `pending` > 0; no more calls after `pending` is 0 |
| LRP-09-D07 | — | App with the API stubbed: rows with `ready` true and false | The download icon is drawn only for `ready: true`; `GET /api/reports/downloads/{id}/file` is called only when it is tapped |
| LRP-09-D08 | Not found | App with the API stubbed: the file request answers 404 `{status:false, message:"File not found"}` | The app does not save a file and does not crash. Its message to the owner is not reported (LRP-Q11) |
