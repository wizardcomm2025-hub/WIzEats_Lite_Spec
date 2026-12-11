# 10 — KOT Report — tester cases

Use case: [10-kot-report.md](../10-kot-report.md). Run in the super-admin panel (Reports tab) with the KZC-DAY data of the developer file; the app screen is not built yet.

| ID | Covers | Steps | Expected |
|---|---|---|---|
| LRP-10-T01 | AC1 | Reports → `KOT Report` (sidebar, above `Tax Report`), `Today` | `4 KOTs`; the unpaid order's KOT has an `Open` tag; no Status column |
| LRP-10-T02 | AC4 | Click a row | The ticket dialog shows restaurant, KOT, order, time, for, items and note; no Print button; × and Esc close it |
| LRP-10-T03 | AC1 | `Download CSV` | One row per item; columns KOT No. to Note, then `Order paid`; no Status |
| LRP-10-T04 | — | `Yesterday` | `No KOTs in this period` |
