# 10 — KOT Report — tester cases

Use case: [10-kot-report.md](../10-kot-report.md). T01–T04 run in the super-admin panel (Reports tab) with the KZC-DAY data of the developer file. T05 runs in the app (screen built 2026-12-14).

| ID | Covers | Steps | Expected |
|---|---|---|---|
| LRP-10-T01 | AC1 | Reports → `KOT Report` (sidebar, above `Tax Report`), `Today` | `4 KOTs`; the unpaid order's KOT has an `Open` tag; no Status column |
| LRP-10-T02 | AC4 | Click a row | The ticket dialog shows restaurant, KOT, order, time, for, items and note; no Print button; × and Esc close it |
| LRP-10-T03 | AC1 | `Download CSV` | One row per item; columns KOT No. to Note, then `Order paid`; no Status |
| LRP-10-T04 | — | `Yesterday` | `No KOTs in this period` |
| LRP-10-T06 | AC6; **Fails until LRP-D25 is fixed** | App, OWN-A, KZC-DAY data (Dine In and Takeaway KOTs today). Reports → `KOT Report` → `Today`. Choose the channel `Takeaway`; then `Dine In`; then `All channels`. | `Takeaway`: 2 KOTs (A/3, A/4), cards `KOTs sent` 2, one with the `Open` tag. `Dine In`: 2 KOTs (A/1, A/2). `All channels`: 4 KOTs. |
| LRP-10-T05 | AC5 — reprint from the app | App, OWN-A, a printer saved; a Dine In KOT sent today with a note. Reports → `KOT Report` → `Today` → tap that KOT. Then tap `Print`. | The sheet shows the restaurant name, `<KOT label> <n>`, `Date:` / `Time:` with the channel and `Order No:`, `Zone:` with the table, the numbered `ORDER ITEMS` with quantities, `TOTAL ITEMS`, and the note in a dashed box. `Print` shows a spinner and the printer prints the same KOT slip as when it was first sent. Pulling to refresh shows the same number of KOTs (no new KOT). |
