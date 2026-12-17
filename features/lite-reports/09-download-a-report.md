# 09 — Download a report

## Summary

The owner downloads exactly what the report shows for the selected range. Single-format reports download straight away. Sales Summary, Payment Mode, Order Channel and Tax first ask `Download as` PDF or CSV (Sales Summary since 2026-12-15). Files go to the device's Downloads folder, and a green toast confirms it. This replaces today's `Export Report (CSV)`, which writes two raw files.

**Changed 2026-12-15 (LRP-D20):** a CSV is no longer written on the phone. The server makes it in the background; the owner finds it in `My Downloads` and saves it from there. PDFs are still built on the phone. Sales Summary now offers PDF and CSV.

## Prerequisites

- **Backend:** the report's endpoint ([api-contract.md → Downloads](./api-contract.md#downloads)). PDFs: built in the app from the same response (LRP-Q6, still open). CSVs: the request endpoints of ARP-D21 (since 2026-12-15, LRP-D20).
- **Data:** the report's figures.
- **Depends on:** the report's use case (03–08).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** the download button at the top right of a report.
- **Preconditions:** signed in as the owner. The range has at least one counted order.

## Main flow

1. **Single-format reports** (Sales Trend, Day-wise, Item-wise, Category-wise, Discount → CSV) start the download straight away. *(Before 2026-12-15 Sales Summary was PDF only.)*
2. **Two-format reports** (Sales Summary, Payment Mode, Order Channel, Tax) open the bottom sheet `Download as`, with `PDF`, `CSV` and `Cancel`. *(Sales Summary joined on 2026-12-15, LRP-D20.)* *Fixed in the app 2026-12-17 (LRP-D27, asked 2026-12-17): the sheet has the shared sheet's `✕` at the top and no `Cancel`, and `PDF` and `CSV` sit side by side in one row, equal width, each with its file icon. The text above is how it was built before (history).*
3. **A PDF** is written to the Downloads folder as `<file key>_<from>_<to>.<pdf|csv>`, for example `tax_report_2026-11-01_2026-11-04.pdf`. *(The name of a CSV saved from `My Downloads` is not reported, LRP-Q11.)*
4. **A PDF** is A4. Its header has the restaurant name, report name, date range and the generated date and time. Charts are inline SVG with the period total above (LRP-D17). The Sales Summary PDF holds all six sections.
5. **A CSV** is UTF-8:
   - one header row, then the rows, with plain numbers (`1050.00`);
   - every field quoted per RFC 4180;
   - formula-safe cells (LRP-D10).
6. The green toast `File saved to Downloads folder` shows at the top (LRP-D14) and hides after 3 s.
7. **A CSV (since 2026-12-15, LRP-D20)** is requested from the server: the app sends `POST /api/reports/downloads/request` and shows the server's `message` as a success toast, `Report requested. Find it in My Downloads.` Nothing is saved to the phone yet. This applies to every report CSV: Sales Summary, Sales Trend, Day-wise, Payment Mode, Order Channel, Item-wise, Category-wise, Tax, Discount, Cash, Zone/Table and KOT.
8. The owner opens `My Downloads` (the button at the top of the Reports list). The row goes `Waiting` / `Preparing` (with a progress bar), then `Ready`. The list refreshes every 3 s while anything is pending. *To fix (LRP-D26, asked 2026-12-16):* the list is broken down by the day of the request: `Today` first, then one group per older day, each under its date.
9. On a `Ready` row the owner taps the download icon. The app fetches `GET /api/reports/downloads/{id}/file` and saves the CSV to the phone's Downloads folder.

## Alternative flows

- **Empty range.** The download button is disabled at 40 % opacity.
- **Writing fails.** The red toast `Couldn't save the file. Try again.`
- **Storage permission refused** (Android 9 and earlier). Decided 2026-12-09 (LRP-Q8): today's `Storage permission denied`.
- **Cancel** in the sheet. Nothing is downloaded. *(LRP-D27, fixed in the app 2026-12-17: the `Cancel` button is removed; the `✕` at the top, or a tap outside, closes the sheet and nothing is downloaded.)*
- **The server does not support the report** (the request answers 404, 405 or 422 on `report`). The app builds the CSV on the phone as before. **Sales Summary** has no phone CSV builder: the toast `The CSV isn't available yet. Try again later.` (LRP-Q10).
- **A `Failed` or `Expired` row.** The row says `Request it again from the report.` There is no retry button; the owner requests the CSV again from the report.
- **No requests yet.** `My Downloads` shows `No downloads yet…`.
- **The file is gone** (the file request answers 404 `{status:false, message:"File not found"}`). *The app's text and behaviour: not reported, LRP-Q11.*
- **The same file twice.** Android gives the second one a new name (for example `… (1).csv`). This is harmless.
- **An item named `=HYPERLINK("x")`.** The CSV cell reads `"'=HYPERLINK(""x"")"`.
- **An item name with a comma or quotes.** The cell is quoted, and the columns stay aligned.

## Acceptance criteria

1. Given the Tax Report for 1–4 Nov 2026, when `PDF` is chosen, then the file `tax_report_2026-11-01_2026-11-04.pdf` is in Downloads. *(Until 2026-12-14 this case used the CSV; a CSV now comes from `My Downloads`, AC12 and AC17.)*
2. Given `Today` on 8 Dec 2026, then both dates in the name are `2026-12-08`.
3. Given Item-wise, then the button starts a CSV request straight away (AC12). *(Sales Summary no longer downloads a PDF straight away: AC11.)*
4. Given Payment Mode, Order Channel or Tax, then the sheet `Download as` offers `PDF` and `CSV`.
5. Given any PDF, then its header has the restaurant name, report name, range and generation date and time.
6. Given any CSV, then it has one header row, numbers like `1928.00` (no `₹`, no grouping commas), and every field quoted.
7. Given the Sales Summary PDF, then it has all six sections, with the charts.
8. Given a successful save, then `File saved to Downloads folder` shows. Given a failure, then `Couldn't save the file. Try again.` shows.
9. Given an empty range, then the button is disabled.
10. Given ITEM-LINK, then its cell in the Item-wise CSV starts with an apostrophe. *(Since 2026-12-15 the server's CSV builder, ARP-D20, makes the file; the phone-built CSV is the fallback.)*
11. Given Sales Summary, then the button opens the sheet `Download as` with `PDF`, `CSV` and `Cancel`. *(Replaces the Sales Summary part of AC3.)*
12. Given any report's CSV is chosen, then the app sends `POST /api/reports/downloads/request` with that report, `from` and `to`, shows `Report requested. Find it in My Downloads.`, and saves no file on the phone at that moment.
13. Given a PDF is chosen, then it is still built on the phone and saved as in AC8.
14. Given the server answers 404, 405 or 422 on `report`, then the app builds the CSV on the phone, except for Sales Summary, which shows `The CSV isn't available yet. Try again later.`
15. Given `My Downloads` is open, then each row shows a chip (`Ready`, `Failed`, `Expired`, or `Waiting` / `Preparing` with a progress bar); the download icon shows only when `ready` is true; `Failed` and `Expired` rows say `Request it again from the report.`
16. Given `pending` is greater than 0, then the list reloads every 3 s, and stops when `pending` is 0. Given no rows, then `No downloads yet…` shows.
17. Given a `Ready` row, when the download icon is tapped, then the CSV is saved to the phone's Downloads folder.
18. **(LRP-D26, to fix)** Given requests made today and on two earlier days, when `My Downloads` opens, then the rows are in three groups: `Today` first, then the two earlier days newest first, each under its date heading; a request made today never shows under an earlier day, and an empty day has no heading.
19. **(LRP-D27, fixed in the app 2026-12-17)** Given Sales Summary, Payment Mode, Order Channel or Tax, when the download icon is tapped, then the sheet `Download as` shows a `✕` at the top and no `Cancel` button, with `PDF` and `CSV` side by side in one row. Tapping `✕` (or outside the sheet) closes it and downloads nothing; `PDF` and `CSV` do what they did before.

## Platform notes

### POS API

PDFs: no endpoint; the app builds them from the report response (LRP-Q6, still open). CSVs (since 2026-12-15, LRP-D20): `POST /api/reports/downloads/request`, `POST /api/reports/downloads` and `GET /api/reports/downloads/{id}/file`, owner only ([api-contract.md → Downloads](./api-contract.md#downloads); server behaviour: ARP-D21 in the [ARP README](../admin-restaurant-profile/README.md)). The app has no owner retry endpoint.

### Data — MySQL

Reading the report is read only. CSV requests are saved as rows of `admin_report_downloads` with `userId` set and `superAdminId` NULL ([ARP data-model](../admin-restaurant-profile/data-model.md), ARP-D21). PDFs built on the phone are not logged.

### POS app

Built in `reports/reports.download.ts`, `reports/reports.pdfHtml.ts` and `reports/reports.csv.ts`, with `react-native-html-to-pdf` and `react-native-blob-util`. Since 2026-12-15 the CSV goes through the server first and `reports.csv.ts` is the fallback. The `My Downloads` screen is new (LRP-D20); its code file names were not reported. The file keys are in [api-contract.md → Downloads](./api-contract.md#downloads), and the texts in [ui-ux.md §4](./ui-ux.md#4-states-download-and-toasts).

### Super-admin panel

The panel's downloads differ: the restaurant is in the file name, `Generated by Super Admin` appears, and downloads are logged (ARP-04).

### Integrations

The PDF renderer and the file system of the device.

## Configuration

None.

## Out of scope

- E-mailing or sharing files from the app, and scheduled reports.
- Today's raw `orders_<timestamp>.csv`. It has no replacement in the document.

## Open questions

- LRP-Q6, LRP-Q8, **LRP-Q10** (the `report` values and the fallback status codes; needs backend confirmation) and **LRP-Q11** (saving from My Downloads). See the [README](./README.md#cross-cutting-open-questions).
