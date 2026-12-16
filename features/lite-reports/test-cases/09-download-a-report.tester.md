# 09 — Download a report — tester cases

Use case: [09-download-a-report.md](../09-download-a-report.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-09-T01 | AC1, AC2 | Paid orders 1–4 Nov 2026; DAY-A | Tax Report, Custom 1–4 Nov, download → `PDF`; then Sales Summary on `Today` → download → `PDF`. | `tax_report_2026-11-01_2026-11-04.pdf` and `sales_summary_2026-12-08_2026-12-08.pdf` in Downloads. *(Changed 2026-12-15: the CSV case moved to T08 and T12.)* |
| LRP-09-T02 | AC3, AC4, AC11 | DAY-A | Tap download on each report. | Sales Trend, Day-wise, Item-wise, Category-wise, Discount: a CSV request at once (T08). Sales Summary, Payment Mode, Order Channel, Tax: the sheet `Download as` with `PDF`, `CSV`, `Cancel`. |
| LRP-09-T03 | AC5, AC7 | DAY-A | Download the Sales Summary PDF and open it. | A4; header with REST-A's name, `Sales Summary`, the range and the generated date and time; all six sections with the charts (inline SVG, accepted LRP-D17). |
| LRP-09-T04 | AC6, AC17 | DAY-A | Request the Day-wise CSV; in `My Downloads` wait for `Ready`; tap the download icon; open the saved file in a spreadsheet. | One header row; `1928.00`-style numbers, no `₹`, no grouping commas; one row per day plus Total. |
| LRP-09-T05 | AC8 | DAY-A; then fill the device storage or revoke file access | Download any PDF; then download again. | Green `File saved to Downloads folder` at the top of the screen (accepted LRP-D14), gone after about 3 s; then red `Couldn't save the file. Try again.` |
| LRP-09-T06 | AC9 | No paid orders today | Tap download. | Disabled (faded); nothing happens. |
| LRP-09-T07 | AC10; alt comma | ITEM-LINK and ITEM-COMMA | Request the Item-wise CSV; save it from `My Downloads`; open it in a spreadsheet. | `=HYPERLINK("x")` shows as text (no link); `Tikka, Paneer` stays in one cell, columns aligned. |
| LRP-09-T08 | AC12 | DAY-A | On Day-wise, tap download (CSV). Look at the phone's Downloads folder. | Toast `Report requested. Find it in My Downloads.`; no new file in Downloads yet. Repeat on Sales Summary with `CSV` in the sheet: same toast. |
| LRP-09-T09 | AC15, AC16 | One `Ready`, one `Failed` and one `Expired` request (set up with the server developer); then a new owner with none | Open `My Downloads`. Then sign in as an owner with no requests. | Chips `Ready`, `Failed`, `Expired`; the icon only on the `Ready` row; `Request it again from the report.` on `Failed` and `Expired`. The new owner sees `No downloads yet…`. |
| LRP-09-T10 | AC15, AC16 | A request still queued or being built | Request a CSV and open `My Downloads` at once. Watch for 30 s without touching the screen. | The row shows `Waiting` or `Preparing` with a progress bar, then `Ready`, without a pull to refresh. Once nothing is pending the list stops reloading (check with the API log, about every 3 s while pending). |
| LRP-09-T11 | AC14 | Server where `report` is not supported (a build without the new endpoints, or a report the server rejects) | Request a CSV of Day-wise. | The CSV is built on the phone as before (`File saved to Downloads folder`). Blocked: LRP-Q10 until the backend confirms which codes it returns. |
| LRP-09-T12 | AC11, AC14, AC17 | DAY-A | Sales Summary → download → `CSV`; then, with the server not supporting it, the same again. | A request toast and, when `Ready`, a CSV in `My Downloads` that saves to Downloads. Where the server does not support it: `The CSV isn't available yet. Try again later.` Blocked: LRP-Q10, LRP-Q11. |
| LRP-09-T13 | AC18; **Fails until LRP-D26 is fixed** | Requests made today (two) and on two earlier days (set up with the server developer, or by changing the device date between requests) | Open `My Downloads`. | Three groups: `Today` with today's two rows, then the two earlier days newest first, each under its date. No heading for a day without requests. The rows, chips and icons are as in T09. |
