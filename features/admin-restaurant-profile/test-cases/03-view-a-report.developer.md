# 03 — View a report — developer cases

Use case: [03-view-a-report.md](../03-view-a-report.md). Contract: [api-contract.md](../api-contract.md#shared-query-parameters). Rules: [data-model.md → Counting rules](../data-model.md#counting-rules-arp-d4-arp-d5). Fixtures: [README.md](./README.md#fixtures).

All requests: `GET /admin/restaurants/<id>/reports/<report>` with SESS. Read only.

| ID | Category | Caller | Request / manipulation | Expected |
|---|---|---|---|---|
| ARP-03-D01 | — (happy path) | SESS | `sales-summary` with no query; with `?range=yesterday`; with `?from=2026-11-01&to=2026-11-04` | 200 each; the range line shows today, yesterday, `1 Nov – 4 Nov 2026`; every report-list and tab link carries the same range parameters |
| ARP-03-D02 | — | SESS | PAID-AT(today − 6 d 14:00 IST) and PAID-AT(today − 7 d 14:00 IST); `?range=7d`, `?range=15d` | `7d`: 1 counted order; `15d`: 2 (IST days, today + 6 / + 14 before) |
| ARP-03-D03 | Restaurant isolation; one source | SESS | REST-A with ORDER-PAID and ORDER-LIVE; REST-B with a paid order today. `sales-summary` for REST-A; then the owner's `POST /api/reports/dashboard-summary` (OWN-A token, `today`) | REST-A: 1 order, ₹525.00; REST-B's order not included; the two sources give the same order count and revenue (ARP-D4; revenue Blocked: ARP-Q8 until the definition is fixed) |
| ARP-03-D04 | Injection | SESS | `item-wise-sales?q=' OR 1=1 --`, `?q=<script>`, `?page=2` with ITEMS-60 | 200; no rows for the first two, the text escaped; page 2 has 10 rows |
| ARP-03-D05 | Input validation, error hygiene | SESS | `?range=99d`; `?from=2026-11-05&to=2026-11-01`; `?from=abc&to=2026-11-01`; `?to=<tomorrow>&from=<today>` | Blocked: ARP-Q12 (proposed: each treated as `Today`, 200). Never a 500 |
| ARP-03-D07 | Business rule (ARP-D14) | SESS; REST-A and REST-B; open `/admin/restaurants/<A>/reports/tax?range=7d`, then `/admin`, then A's Order History with `?page=3` | no `Super Admin` text; the top bar reads `WhizEats Lite Admin` (not `WizardComm`); the dropdown lists `All restaurants`, REST-A and REST-B each with its address; on A's page A is selected and B's option links to the same report with `range=7d`; on the directory `All restaurants` is selected; Order History option keeps the range and drops `page` |
| ARP-03-D09 | Business rule (ARP-D16) | Open `/` signed out | 200; the heading and title read `WhizEats Lite Admin`; no `Admin Panel` text; the orange brand colours, no indigo |
| ARP-03-D08 | Business rule (ARP-D15) | Day-wise Sales Report with a paid order today | the date links to `…/reports/item-wise-sales?from=<day>&to=<day>`; opening it lists the day's items |
| ARP-03-D10 | Business rule (ARP-D17) | SESS; KZC-DAY (see LRP test cases 10–12) | open `kot`, `zone-table`, `cash` and their `/download` | 200 each; the list has 12 reports with `KOT Report` before `Tax Report`; KOT page `4 KOTs`, `Open`, no `Status`, no `Print`; CSV headers as in the contract (KOT: no Status); Zone/Table and Cash figures equal the LRP-11 / LRP-12 values (`php artisan test KotZoneCashReportsTest`) |
| ARP-03-D11 | Business rule (ARP-D17) | `sales-summary` on KZC-DAY | a `Cash box` card with ₹1,425.00, ₹175.00, ₹1,250.00 and `3 cash payments`, equal to the Cash Report |
| ARP-03-D12 | Business rule (ARP-D18) | `sales-summary` page and `sales-summary/download` on KZC-DAY; then `?format=pdf` | the page has `Download CSV`; the file has `Section,Item,Count,Amount`, `Summary,Total Orders,3,`, `Cash box,Net cash,,1250.00`; `format=pdf` → 404 |
| ARP-03-D06 | Input validation | SESS | `GET …/reports/profit-report` | Blocked: ARP-Q12 (proposed: 404) |
| ARP-03-D13 | Business rule (ARP-D25) | Order Channel, Category-wise, Tax and Discount reports on a day with known shares | Percentages show two decimals (`25.00%`, `83.33%`, `5.00%`, `10.00%`), the same in the CSV; Category-wise Sales and its CSV have no `Items sold` column; counts and quantities stay whole |
| ARP-03-D14 | Business rule (ARP-D25) | `kot` on KZC-DAY: no filter, `?channel=DINE_IN`, `?channel=NOPE`, `?channel=DELIVERY`; then `kot/download?channel=TAKEAWAY` | Chips `All 4`, `Dine In 2`, `Takeaway 2` (no Room Service); Dine In shows the 2 Dine In KOTs and the cards follow, chip counts unchanged; unknown or unused channel = all 4; the CSV has only Takeaway KOTs |
