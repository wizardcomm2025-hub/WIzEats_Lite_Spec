# 09 — Download a report — developer cases

Use case: [09-download-a-report.md](../09-download-a-report.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

OWN-A's token and body `{ "from": "<today>", "to": "<today>" }` unless stated. Endpoints are proposed (LRP-Q6).

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| LRP-09-D01 | — | App CSV writer (unit test in the app, `__tests__/`) given DAY-A's `day-wise-sales` response | Output: a header row; money as `"1928.00"`; every field quoted; one row per day plus Total |
| LRP-09-D02 | Injection | App CSV writer given items `=HYPERLINK("x")`, `+1`, `-1`, `@a` and `Tikka, Paneer` | Cells `"'=HYPERLINK(""x"")"`, `"'+1"`, `"'-1"`, `"'@a"`, `"Tikka, Paneer"` |
