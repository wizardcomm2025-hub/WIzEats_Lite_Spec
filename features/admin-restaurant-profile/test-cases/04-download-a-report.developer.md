# 04 — Download a report — developer cases

Use case: [04-download-a-report.md](../04-download-a-report.md). Contract: [api-contract.md → Downloads](../api-contract.md#downloads). Fixtures: [README.md](./README.md#fixtures).

All requests: `GET /admin/restaurants/<id>/reports/<report>/download` with SESS.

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
