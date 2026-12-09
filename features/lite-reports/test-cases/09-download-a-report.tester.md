# 09 — Download a report — tester cases

Use case: [09-download-a-report.md](../09-download-a-report.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-09-T01 | AC1, AC2 | Paid orders 1–4 Nov 2026; DAY-A | Tax Report, Custom 1–4 Nov, download → `CSV`; then Sales Summary on `Today` → download. | `tax_report_2026-11-01_2026-11-04.csv` and `sales_summary_2026-12-08_2026-12-08.pdf` in Downloads. |
| LRP-09-T02 | AC3, AC4 | DAY-A | Tap download on each report. | Sales Summary: a PDF at once. Sales Trend, Day-wise, Item-wise, Category-wise, Discount: a CSV at once. Payment Mode, Order Channel, Tax: the sheet `Download as` with `PDF`, `CSV`, `Cancel`. |
| LRP-09-T03 | AC5, AC7 | DAY-A | Download the Sales Summary PDF and open it. | A4; header with REST-A's name, `Sales Summary`, the range and the generated date and time; all six sections with the charts (inline SVG, accepted LRP-D17). |
| LRP-09-T04 | AC6 | DAY-A | Download the Day-wise CSV; open it in a spreadsheet. | One header row; `1928.00`-style numbers, no `₹`, no grouping commas; one row per day plus Total. |
| LRP-09-T05 | AC8 | DAY-A; then fill the device storage or revoke file access | Download any CSV; then download again. | Green `File saved to Downloads folder` at the top of the screen (accepted LRP-D14), gone after about 3 s; then red `Couldn't save the file. Try again.` |
| LRP-09-T06 | AC9 | No paid orders today | Tap download. | Disabled (faded); nothing happens. |
| LRP-09-T07 | AC10; alt comma | ITEM-LINK and ITEM-COMMA | Download the Item-wise CSV; open it in a spreadsheet. | `=HYPERLINK("x")` shows as text (no link); `Tikka, Paneer` stays in one cell, columns aligned. |
