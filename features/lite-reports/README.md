# WhizEats Lite reports (app)

In the owner's app, the **Dashboard** is replaced by a **Reports** page with 12 reports in five sections: Sales, Payments and channels, Menu, Kitchen, and Tax and discounts (9 in four sections until the KOT, Zone/Table and Cash reports were added, LRP-D19). The Analytics menu then holds **Reports** and **Order History**. Order History stays exactly as it is ([HIST](../order-history/README.md)).

Every report page has the same layout: a header with a download button, the date chips taken from Order History, a range line, and the same loading, empty and error states. Only the body differs. Today's Dashboard becomes the **Sales Summary**, which is also the restaurant's End Day Report. Tax, Discount and Category-wise Sales are new reports.

**Status: API built 2026-12-08 (not committed yet); app built 2026-12-09 (`POS_APP` commit `25d6a1e`, branch `dev_spec`).** The spec was written first (2026-12-08), and the API was then built from it: `POST /api/reports/{report}` for all nine reports, with the developer cases passing ([api-contract.md](./api-contract.md); results in `laravel-pos-api/api/specs/lite-reports/test-results.md`). The app was built on 2026-12-09: the Reports list, the nine report pages, and the PDF and CSV files, made on the device. The tester cases can now be run. Where the app differs from the design, the difference is accepted (LRP-D14 to LRP-D18). **Updated 2026-12-15:** report CSVs are now requested from the server and collected in a `My Downloads` screen (LRP-D20, built in the app 2026-12-15; the server part is ARP-D21). The Sales Summary's `Items Sold` and `Cash box` cards (ARP-D23) are built in the app 2026-12-15, and the shared date range (LRP-D21) is built; the tappable cue (LRP-D22) is partly built. **Asked 2026-12-16 (not built):** a tappable date in the expanded Day-wise card that opens the Item-wise report on that day (LRP-D23).

- Cases whose expected result depends on an open question are marked `Blocked: LRP-Qn`.
- Since 2026-12-09 the app has no Dashboard. [RPT](../reports/README.md), which LRP replaces, is marked replaced (see [Replaces](#replaces)).

**Sources:**

- *WhizEats Lite — Reports Spec & Design*, 4 Nov 2026, by Debansu Paul: [assets/reports-spec-2026-11-04.pdf](./assets/reports-spec-2026-11-04.pdf). The figures on its two mock-ups are placeholders (`₹0,000.00`).
- The decisions of 2026-12-08:
  - Counting keeps today's rule (the order's creation day, LRP-Q1). Total Revenue is the bill total, as in the document (LRP-Q2, decided 2026-12-09).
  - The Order Channel Report lists every channel, not just Dine In and Takeaway (LRP-D5).
  - The category of an item at billing time is open (LRP-Q3).

**Feature code:** `LRP` (test IDs `LRP-01-T01`, `LRP-03-D04`, …)

## Use cases

| # | Use case | Actor | Tester file | Developer file |
|---|---|---|---|---|
| 01 | [Open the Reports list](./01-open-reports-list.md) | Owner | [tester](./test-cases/01-open-reports-list.tester.md) | [developer](./test-cases/01-open-reports-list.developer.md) |
| 02 | [Pick a date range](./02-pick-a-date-range.md) (common page behaviour) | Owner | [tester](./test-cases/02-pick-a-date-range.tester.md) | [developer](./test-cases/02-pick-a-date-range.developer.md) |
| 03 | [View the Sales Summary (End Day Report)](./03-sales-summary.md) | Owner | [tester](./test-cases/03-sales-summary.tester.md) | [developer](./test-cases/03-sales-summary.developer.md) |
| 04 | [View the Sales Trend Report](./04-sales-trend.md) | Owner | [tester](./test-cases/04-sales-trend.tester.md) | [developer](./test-cases/04-sales-trend.developer.md) |
| 05 | [View the Payment Mode and Order Channel reports](./05-payments-and-channels.md) | Owner | [tester](./test-cases/05-payments-and-channels.tester.md) | [developer](./test-cases/05-payments-and-channels.developer.md) |
| 06 | [View the Day-wise Sales and Tax reports](./06-day-wise-and-tax.md) | Owner | [tester](./test-cases/06-day-wise-and-tax.tester.md) | [developer](./test-cases/06-day-wise-and-tax.developer.md) |
| 07 | [View the Item-wise and Category-wise Sales reports](./07-items-and-categories.md) | Owner | [tester](./test-cases/07-items-and-categories.tester.md) | [developer](./test-cases/07-items-and-categories.developer.md) |
| 08 | [View the Discount Report](./08-discount-report.md) | Owner | [tester](./test-cases/08-discount-report.tester.md) | [developer](./test-cases/08-discount-report.developer.md) |
| 09 | [Download a report](./09-download-a-report.md) | Owner | [tester](./test-cases/09-download-a-report.tester.md) | [developer](./test-cases/09-download-a-report.developer.md) |
| 10 | [View the KOT Report](./10-kot-report.md) | Owner | [tester](./test-cases/10-kot-report.tester.md) | [developer](./test-cases/10-kot-report.developer.md) |
| 11 | [View the Zone/Table Wise Report](./11-zone-table-report.md) | Owner | [tester](./test-cases/11-zone-table-report.tester.md) | [developer](./test-cases/11-zone-table-report.developer.md) |
| 12 | [View the Cash Report](./12-cash-report.md) | Owner | [tester](./test-cases/12-cash-report.tester.md) | [developer](./test-cases/12-cash-report.developer.md) |

## Key concepts

See the [glossary](../../project-overview.md#glossary) and RPT's [key concepts](../reports/README.md#key-concepts). Terms specific to this feature:

- **Range:** one of the chips `Today` (the default), `7 days`, `15 days` and `30 days`, or a `Custom` from–to. There is no `Yesterday` chip, unlike today's Dashboard: a single day is picked in Custom with the same start and end date.
  - Days are IST calendar days.
  - `7 days` means today and the 6 days before it, and `15 days` and `30 days` work the same way (as in RPT since 2026-12-07).
- **Counted order:** a paid order (`orderStatus` 2) whose `created_at` falls in the range (LRP-D3). Live (unpaid) orders are never counted. The document's payment-time rule was decided against (LRP-Q1, 2026-12-09).
- **Total Revenue:** the bill total, Σ `grandTotal` of the counted orders = Taxable value + GST ± Rounding (LRP-D4, decided 2026-12-09).
- **Total collected:** Σ(`receivedAmount` − `changeAmount`) of the completed payments, i.e. Cash + UPI. It equals Total Revenue unless an order was paid short (only in data stored before 2026-12-04).
- **Bill terms:** these are read from the values saved on each order and never recalculated (LRP-D4):
  - **Gross sales:** Σ `subTotal`.
  - **Discount:** Σ `discountAmount`.
  - **Taxable value:** Gross sales − Discount.
  - **CGST / SGST:** each is half of `taxAmount`.
  - **Rounding:** Σ `roundOff`.
- **Split order:** a counted order with a completed CASH leg and a completed UPI leg. It counts once, as Split, and its parts add to Cash and to UPI (LRP-D6).
- **Item revenue:** Σ `order_items.total`, which is before the order-level discount. Item totals therefore match Gross sales, not Total Revenue (LRP-D8).
- **Report slug:** `sales-summary`, `sales-trend`, `day-wise-sales`, `payment-mode`, `order-channel`, `item-wise-sales`, `category-wise-sales`, `tax` and `discount`. These are the same slugs as ARP.

## Documents

- [data-model.md](./data-model.md): the tables read, how each term maps to columns, and the counting rules
- [api-contract.md](./api-contract.md): the proposed report endpoints (LRP-Q6), their parameters and responses, and the downloads
- [ui-ux.md](./ui-ux.md): navigation, the page template, the texts of each report, states, design tokens, components and charts
- [test-cases/README.md](./test-cases/README.md): fixtures, coverage matrix and the endpoint checklist
- [developer-guide.html](./developer-guide.html): a plain-language overview
- Implementation: `laravel-pos-api/api/specs/lite-reports/` and the app's plan (created with the first plan)

## Depends on

- **[RPT](../reports/README.md):** today's Dashboard and its six endpoints. LRP replaces them.
- **[HIST](../order-history/README.md):** the date chips, the date-range picker, the `Updating…` banner, `Load More`, and the order card that the Discount Report opens in a sheet.
- **[ORD](../orders/README.md) and [BILL](../billing/README.md):** orders, lines, the saved totals (`subTotal`, `taxPercent`, `taxAmount`, `discountAmount`, `roundOff`, `grandTotal`), and payment legs. BILL's open `payments.amount` column limits how exact the split parts can be (LRP-D6).
- **[MENU](../menu/README.md):** item categories (LRP-Q3). **[TBL](../tables/README.md):** the table count for the turnover rate.
- **[ARP](../admin-restaurant-profile/README.md):** the super-admin panel shows the same 9 reports and must read the same figures (ARP-D4). Its ARP-Q1, ARP-Q7 and ARP-Q8 are the same questions as LRP-Q6, LRP-Q1 and LRP-Q2.

## Replaces

| Today (RPT) | New place in LRP |
|---|---|
| Drawer `Analytics` → `Dashboard`; tablet rail `Dashboard` | Drawer `Analytics` → `Reports` / `Order History`; tablet rail `Orders`, `Reports` ([01](./01-open-reports-list.md)) |
| The Dashboard ([RPT-01](../reports/01-view-dashboard.md)) | Sales Summary ([03](./03-sales-summary.md)) |
| Revenue and Order Trend with fixed windows (this week, this month, this year) ([RPT-02](../reports/02-see-trends.md)) | Sales Trend Report, grouped over the selected range ([04](./04-sales-trend.md)) |
| `Export Report (CSV)`: two files, `reports_<timestamp>.csv` and `orders_<timestamp>.csv` ([RPT-03](../reports/03-export-report.md)) | A download on each report: PDF, CSV or both ([09](./09-download-a-report.md)) |
| Period chip `Yesterday` | `Custom`, with the same start and end date |
| `POST /api/reports/*` (six endpoints) | One endpoint per report (built 2026-12-08, LRP-Q6). The app stopped calling the old six on 2026-12-09, so they can be removed |

RPT's spec stays valid until LRP is built. When it ships, RPT's use cases are marked replaced in the same change. *2026-12-09:* the app is built and no longer has the Dashboard or its CSV export, and RPT is marked replaced.

## Decisions

Design decisions come from the document of 4 Nov 2026 and from the answers of 2026-12-08. Status **To build** means designed and not built yet, as in ARP. **API built 2026-12-08** means the server part is built (not committed yet) and the app part is still to build. When the app is built too, the decision becomes *Fixed in code YYYY-MM-DD* (built). Since 2026-12-09 LRP-D1 to LRP-D13 are all *Fixed in code 2026-12-09*. **Accepted** marks a difference from the design that stays (LRP-D14 to LRP-D18).

| ID | Status | Short |
|---|---|---|
| LRP-D1 | **Fixed in code 2026-12-09** (app) | A Reports page with 9 reports in four sections replaces the Dashboard; tablet list and detail side by side |
| LRP-D2 | **Fixed in code 2026-12-09** (app) | One page template: header and download, date chips (no `Yesterday`), range line, states; no other filters |
| LRP-D3 | **Fixed in code 2026-12-09** (API and app) | Counted orders: paid orders by the order's `created_at` (today's rule kept; LRP-Q1) |
| LRP-D4 | **Fixed in code 2026-12-09** (API and app) | Total Revenue is the bill total (Σ `grandTotal`; LRP-Q2 decided 2026-12-09); Cash / UPI are the money collected; bill terms read from the saved order values |
| LRP-D5 | **Fixed in code 2026-12-09** (API and app) | Channels: one row per channel that is enabled or has counted orders; rows add up to Total Orders |
| LRP-D6 | **Fixed in code 2026-12-09** (API and app) | Split orders count once as Split; their parts add to Cash and UPI |
| LRP-D7 | **Fixed in code 2026-12-09** (API and app) | Table Turnover Rate: Dine In only |
| LRP-D8 | **Fixed in code 2026-12-09** (API and app) | Item revenue is before the order discount and adds up to Gross sales |
| LRP-D9 | **Fixed in code 2026-12-09** (app) | Number format `₹1,23,456.00` everywhere on screen; counts without decimals |
| LRP-D10 | **Fixed in code 2026-12-09** (app) | Downloads: formats per report, file name, PDF header, plain-number CSV, toasts |
| LRP-D11 | **Fixed in code 2026-12-09** (API and app) | Sales Trend follows the selected range, with Monday–Sunday weeks, edge labels and a single-day view |
| LRP-D12 | **Fixed in code 2026-12-09** (API and app) | Tax at the rate each order was billed at; CGST = SGST = half; by-rate block only when there is more than one rate |
| LRP-D13 | **Fixed in code 2026-12-09** (app) | The Dashboard's look is reused: tokens, type scale, 14 shared components, three chart types |
| LRP-D14 | Accepted (2026-12-09) | The save toasts show at the top, not the bottom |
| LRP-D15 | Accepted (2026-12-09) | Sales Summary's Tax and Discount links read `Tax report` and `Discount report` |
| LRP-D16 | Accepted (2026-12-09) | Category-wise is a list of expandable two-line rows, not a 5-column table |
| LRP-D17 | Accepted (2026-12-09) | PDF charts are inline SVG |
| LRP-D18 | Accepted (2026-12-09) | On a phone, the Android back button doesn't close a bottom sheet |
| LRP-D19 | **Fixed in code 2026-12-11** (API); **fixed in the app 2026-12-14** | Three more reports on the same endpoint: KOT, Zone/Table wise, Cash |
| LRP-D28 | **Fixed in the app 2026-12-17** (new 2026-12-17, asked by the product owner; app only) | The Sales Summary shows 4 KPI cards, not 5; the 5 figures all stay, with `Items Sold` as the second line of the `Total Orders` card (this pairing is not confirmed by the product owner, LRP-Q19) |
| LRP-D27 | **Fixed in the app 2026-12-17** (new 2026-12-17, asked by the product owner; app only) | The `Download as` sheet matches the other sheets: a `✕` at the top, no `Cancel` button, and `PDF` and `CSV` side by side |
| LRP-D26 | **To fix** (new 2026-12-16, asked by the product owner; app only) | `My Downloads` is grouped by day: today's requests under `Today`, the other days each under their own date |
| LRP-D25 | **Fixed in code 2026-12-17** (new 2026-12-16, asked by the product owner; API and app) | The KOT Report has a channel filter (`All channels` and each channel) |
| LRP-D24 | **To fix** (new 2026-12-16, asked by the product owner; app only) | The Tax Report's `By tax rate` headings read `CGST` and `SGST`, with no percentage in brackets |
| LRP-D23 | **To fix** (new 2026-12-16, asked by the product owner; app only) | A day's date in the Day-wise report (phone: in the expanded card; tablet: in the table) is tappable and opens the Item-wise Sales Report for that day |
| LRP-D22 | **Partly fixed in the app 2026-12-15** (new 2026-12-15, asked by the product owner; chart hints not built) | Every tappable item in a report shows that it can be tapped, and each report's tappable items are listed |
| LRP-D21 | **Fixed in code 2026-12-15** (app; new 2026-12-15, asked by the product owner) | The chosen date range is kept when the owner opens another report; it no longer returns to `Today` |
| LRP-D20 | **Fixed in the app 2026-12-15** (server part: ARP-D21) | Report CSVs are requested from the server and collected in `My Downloads`; Sales Summary offers PDF and CSV |

- **LRP-D1: Fixed in code 2026-12-09 (app).** The Reports page lists the 9 reports in four sections, with the names and one-line descriptions of [ui-ux.md §2](./ui-ux.md#2-reports-list).
  - **Phone:** drawer `Analytics` → `Reports` | `Order History`. Tapping a row opens the report full screen.
  - **Tablet:** the left rail items become `Orders` and `Reports`, and `Reports` replaces `Dashboard`. The list stays on the left and the selected report opens on the right, as Order History does on a tablet.
  - Only the owner sees Reports, as RPT is owner only today (X-D1).
  - *Built (app):* the drawer's `Analytics` group holds `Reports` and `Order History`, and the tablet rail item reads `Reports`. On a tablet, Sales Summary is selected first (LRP-Q8). Each report choice loads once: one request, with that report's own range (`Today`), never first with the previous report's range.
- **LRP-D2: Fixed in code 2026-12-09 (app).** Every report page has:
  - **Header:** a back arrow, the report name, and a download button at the top right. The button is at 40 % opacity when there is nothing to download.
  - **Date chips:** `Today` (the default), `7 days`, `15 days`, `30 days` and `Custom`. Custom opens the date-range picker, and a single day is picked as the same start and end date.
  - **Range line:** `<from> – <to> · <n> orders`, for example `1 Nov – 4 Nov 2026 · 51 orders`. A count of one is singular (`1 order`; `1 item sold` on Category-wise).
  - **States:**
    - Loading uses pull to refresh with the existing `Updating…` banner. *Built:* the first load shows skeleton bars (LRP-Q8); the `Updating…` banner shows when a report already on screen reloads.
    - Empty shows `No paid orders in this period` with the range, and download is disabled. *Built:* the empty and error states are centred in the space below the chips, on phone and tablet.
    - Offline or error shows `Couldn't load this report` with `Retry`.
  - **No other filters** on any report.
  - **Opening range:** each report opens on `Today`. A `View report ›` link keeps the current range. *Changed by LRP-D21 (fixed in the app 2026-12-15): the first report opens on `Today`; every later report opens on the range already chosen. Original text: "each report opens on `Today`".*
- **LRP-D3: Fixed in code 2026-12-09 (API 2026-12-08, app 2026-12-09). Today's rule kept (decided 2026-12-09, LRP-Q1).** A counted order is a paid order (`orderStatus` 2) whose `created_at` falls in the range (IST days, converted to UTC bounds), as in RPT since 2026-12-07.
  - Live orders (`orderStatus` 0 or 1) are left out of every report.
  - The document instead counts "closed (paid) orders whose payment falls in the selected range". That is LRP-Q1.
- **LRP-D4: Fixed in code 2026-12-09 (API and app).** Total Revenue is the **bill total**, Σ `grandTotal` of the counted orders = Taxable value + GST ± Rounding, as in the document (decided 2026-12-09, LRP-Q2; before that the spec and RPT used the money collected). Avg Order Value = Total Revenue ÷ Total Orders.
  - **All other terms** are read from the values saved on each order (`subTotal`, `discountAmount`, `taxAmount`, `roundOff`, and `taxPercent` for the rate), never recalculated.
  - **Cash, UPI and `Total collected`** stay the money collected, Σ(`receivedAmount` − `changeAmount`) of the completed payments. For an order paid short (only in data stored before BILL-D1 was fixed on 2026-12-04), Total Revenue is the full bill total and Cash + UPI is lower.
  - **The Payment Mode Report's** by-type amounts are bill totals, so its Total row equals Total Revenue. Its `Collected by method` block shows the collected money.
  - **The admin panel** reads the same figures (ARP-D4), so its Total Revenue changed with this decision (ARP-Q8).
- **LRP-D5: Fixed in code 2026-12-09 (API 2026-12-08, app 2026-12-09).** The document compares Dine In and Takeaway only. It was decided on 2026-12-08 to list one row per channel instead: Dine In, Takeaway, Delivery and Room Service.
  - **Which channels show:** a channel shows when the restaurant has it enabled (its `order_channels` row is active, `isActive` 1, the same source as the panel) **or** has counted orders on it in the range. An order whose channel is unknown shows in a row `Other`. The rows therefore add up to Total Orders.
  - An order counts under the channel saved on it (`orders.orderChannelId`).
  - The same rule applies to the Sales Summary's Order Channels card and the Order Channel Report.
  - **Colours** (as in ARP-D3): Dine In `#F8A94C`, Takeaway `#0F172A`, Delivery `#2563EB`, Room Service `#A855F7`.
  - `Most Popular` names the channel with the most counted orders.
- **LRP-D6: Fixed in code 2026-12-09 (API 2026-12-08, app 2026-12-09).** A counted order with completed CASH and UPI legs counts once, as **Split**, in the Payment Mode Report's order counts. Its cash part and UPI part add to Cash and to UPI in `Collected by method` and in the Sales Summary's Revenue Breakdown. A note reads `Includes <n> split-payment orders`.
  - **Leg amounts:** a leg's amount is its `receivedAmount` − `changeAmount`, as RPT's breakdown computes it today. It becomes the leg's `amount` when BILL's open schema part adds that column.
  - **Check:** the Payment Mode Total row equals Total Orders and Total Revenue.
- **LRP-D7: Fixed in code 2026-12-09 (API 2026-12-08, app 2026-12-09).** Table Turnover Rate = counted Dine In orders ÷ the restaurant's tables (not deleted), as the panel computes it (one source, ARP-D4). The API returns `null` when the restaurant has no tables or the range has no Dine In orders (the LRP-Q8 proposal). It shows only against Dine In: the Sales Summary card labelled `Dine In only`, and the Dine In row of the Order Channel Report, where every other channel's cell is blank. What the card shows for a period with no Dine In orders is LRP-Q8.
- **LRP-D8: Fixed in code 2026-12-09 (API 2026-12-08, app 2026-12-09).** Item-wise, Category-wise and Top Selling figures are Σ `order_items.total` and Σ `quantity` over the counted orders' lines, which is before the order-level discount. Item revenue therefore adds up to Gross sales.
  - RPT's Top Selling and items export also require the payments to cover the grand total. That extra check is dropped (LRP-Q2, decided 2026-12-09), so the item totals match Gross sales.
  - Ranking is by quantity, with ties broken by revenue.
  - Items with no sales are not listed.
- **LRP-D9: Fixed in code 2026-12-09 (app).** On screen, money shows `₹`, Indian digit grouping and two decimals (`₹1,23,456.00`), and counts have no decimals. This fixes today's mix of `₹4265.00` and `₹4,265`.
  - **Tables:** numbers are right-aligned, with tabular digits. *Built:* the first column stays fixed while the other columns scroll sideways; on a wide tablet pane the columns stretch to fill the card.
  - **CSV files:** plain numbers (`1050.00`).
  - **Chart axis labels:** rounded (`₹8k`).
- **LRP-D10: Fixed in code 2026-12-09 (app).** Each report downloads exactly what is on screen for the selected range.
  - **Formats:**
    - PDF only: Sales Summary. *Changed 2026-12-15 (LRP-D20): Sales Summary now offers PDF and CSV.*
    - CSV only: Sales Trend, Day-wise, Item-wise, Category-wise and Discount.
    - Both, chosen in a `Download as` sheet: Payment Mode, Order Channel and Tax.
  - **Where the file goes:** the device's Downloads folder.
  - **File name:** `<file key>_<from>_<to>.<pdf|csv>`, for example `tax_report_2026-11-01_2026-11-04.csv`.
  - **PDF:** A4, with a header that has the restaurant name, report name, date range and the generated date and time.
  - **CSV:**
    - one header row, then plain numbers with no `₹` and no grouping commas;
    - every field quoted per RFC 4180;
    - a cell that starts with `=`, `+`, `-` or `@` gets an apostrophe in front, the rule from RPT-D3's app part.
  - **Toasts:** green `File saved to Downloads folder`; red `Couldn't save the file. Try again.` Both hide after 3 s. They show at the top (LRP-D14).
  - **Empty range:** download is disabled at 40 % opacity.
  - **Changed 2026-12-15 (LRP-D20):** the CSV rules above now describe the file the server makes. The app builds a CSV itself only as a fallback. PDFs are still built on the phone.
  - *Built:* `reports/reports.download.ts` (file name, Downloads), `reports/reports.pdfHtml.ts` (A4 PDF; charts as inline SVG, LRP-D17) and `reports/reports.csv.ts` (RFC 4180, formula-safe cells).
- **LRP-D11: Fixed in code 2026-12-09 (API 2026-12-08, app 2026-12-09).** The Sales Trend Report and the Sales Summary's trend cards group the **selected range** `Daily`, `Weekly` or `Monthly`. Today's trends use fixed windows: this week, this month in weeks 1–5, and this year.
  - Weeks run Monday to Sunday.
  - Partial weeks and months at the edges of the range are labelled with their actual dates (`1–2 Nov`).
  - An option is selectable only if it gives at least two points. The document's examples: Weekly is off for 7 days, and Monthly is off for 7 and 15 days. The exact rule is LRP-Q7.
  - A one-day range hides the toggle, and each chart shows that day's total as one labelled value.
- **LRP-D12: Fixed in code 2026-12-09 (API 2026-12-08, app 2026-12-09).** The Tax Report uses each order's saved `taxPercent` and `taxAmount`. A change of rate in setup affects new orders only.
- **LRP-D19: Fixed in code 2026-12-11 (API, not committed yet; new 2026-12-11, asked by the product owner; from the KOT, Zone/Table and Cash reports spec of 11 Dec 2026).** `POST /api/reports/kot`, `/zone-table` and `/cash` (owner only, same range parameters, same figures as the panel: ARP-D17). **KOT:** every KOT sent in the range (by the time it was sent), paid order or not, newest first, 20 a page (`page` / `all`); each row carries its slip (items, quantities, note); there is no KOT status field (removed the same day). **Zone/Table wise:** paid Dine In orders by zone and table, with table turnover = orders ÷ (tables × days in range); idle tables show zeros; zones with no active tables are left out; Dine In orders without a table sit under `No table`. **Cash:** one row per COMPLETED cash payment that moved money; cash part = received − change; net cash equals the Payment mode report's Cash, and `check.matches` says so. Limits: *time occupied* is not recorded anywhere, so `avg_time_occupied_minutes` is always `null`; zone and table names are today's names (no history); the Cash report is dated by the order's day, like every other report, not the payment time; PDF files (one KOT, all KOT slips, Cash) and the Cash box card on Sales Summary are not built. *App (fixed in the app 2026-12-14, `POS_APP` branch `dev_spec`, not committed yet):* the list has 12 reports in five sections — `Cash Report` and `Zone/Table Wise Report` under PAYMENTS AND CHANNELS, a new KITCHEN section with the `KOT Report` before TAX AND DISCOUNTS ([ui-ux.md §2](./ui-ux.md#2-reports-list)); the three pages as in [ui-ux.md §12a](./ui-ux.md#12a-kot-zonetable-and-cash-reports-lrp-d19), CSV only; a KOT opens its ticket with `Print` (10).
  - CGST = SGST = `taxAmount` ÷ 2, each rounded to 2 places and **equal** (since 2026-12-10, as the admin panel — ARP-D13; before, SGST was the remainder, so an odd paise gave 0.03 and 0.02).
  - The `By tax rate` block shows only when the range has more than one rate.
  - Orders billed at 0 % count in Orders and Taxable value, with zero tax.
- **LRP-D20: Fixed in the app 2026-12-15 (`POS_APP` branch `dev_spec`, as reported by the app developer; the server part is ARP-D21, fixed in code 2026-12-15, not committed yet).** Report CSVs are made by the server in the background, and the owner collects them in a new `My Downloads` screen. Owner only.
  - **Request:** choosing `CSV` sends `POST /api/reports/downloads/request` with `{report, from, to, group?}` and shows the server's `message` as a success toast: `Report requested. Find it in My Downloads.` The file is **not** saved to the phone at that moment.
  - **Reports:** every report CSV goes through the server: Sales Summary, Sales Trend, Day-wise, Payment Mode, Order Channel, Item-wise, Category-wise, Tax, Discount, Cash, Zone/Table and KOT.
  - **PDFs** are still built on the phone (LRP-D10).
  - **Sales Summary** now offers PDF and CSV (before: PDF only). The panel already had the CSV (ARP-D18).
  - **Fallback:** if the request answers 404, 405 or 422 on `report` (report not supported), the app builds the CSV on the phone as in LRP-D10. **Exception:** Sales Summary has no phone CSV builder, so it shows `The CSV isn't available yet. Try again later.`
  - **My Downloads:** opened from a button at the top of the Reports list. It calls `POST /api/reports/downloads` with `{page}` and lists the owner's requests. Each row has a status chip: `Ready`, `Failed`, `Expired`, or `Waiting` / `Preparing` with a progress bar. The download icon shows only when `ready` is true; tapping it fetches `GET /api/reports/downloads/{id}/file` and saves the CSV to the phone's Downloads folder. `Failed` and `Expired` rows say `Request it again from the report.` (the app has no owner retry endpoint). The list polls every 3 seconds while `pending` is greater than 0, then stops. Empty state: `No downloads yet…`. If the file is gone the server answers 404 `File not found`.
  - **Texts and layout:** [ui-ux.md §4a](./ui-ux.md#4a-my-downloads). **Contract:** [api-contract.md → Downloads](./api-contract.md#downloads). **Open:** LRP-Q10, LRP-Q11.
- **LRP-D21: Fixed in code 2026-12-15 (app; new 2026-12-15, asked by the product owner). App only.** *Before 2026-12-15 (history):* every report page started on `Today`. If the owner picks `7 days`, `15 days`, `30 days` or a `Custom` range on one report and then opens another report (from the list, on the phone or the tablet), the new report is on `Today` again, and the owner must pick the range again. *Now:* **one date range is shared by all reports.**
  - The app keeps the selected chip, or the `Custom` from and to dates, in one place for the whole Reports area. A report opens on that range, with one request for it (the new report, on the kept range; never first on `Today`).
  - Changing the range on any report changes it for every report. Pull to refresh and `Retry` use it.
  - **First open:** `Today`.
  - **`View report ›` links and tablet row taps** no longer carry a range of their own: they open the report on the shared range.
  - **How long it is kept (as built):** in memory while the app is open. A restart or a sign-out goes back to `Today`. A kept preset (`Today`, `7 days`, `15 days`, `30 days`) follows the current day, so a kept `Today` moves to the new day after midnight. A `Custom` range stays as its dates.
  - The `Sales Trend` grouping (`Daily` / `Weekly` / `Monthly`) is part of the range rules of LRP-D11, not of this decision: it still follows the kept range.
  - **Not confirmed:** how long the range is kept is the spec's own proposal (LRP-Q12), now built; the product owner has not confirmed it. What a report shows if the kept range breaks one of its rules was not reported.
  - **Tests:** LRP-02-T08 … T11 and LRP-01-T08 assert it. The `Fails until LRP-D21 is fixed` tags were removed 2026-12-15 and the cases should now pass (reported by the app developer; not run here).
- **LRP-D22: Partly fixed in the app 2026-12-15 (new 2026-12-15, asked by the product owner). App only.** *Before 2026-12-15 (history):* several report items do something when tapped (open a sheet, expand, show a tooltip, open another report), but the spec never lists them all and the app does not clearly show the owner which ones are tappable. *Target:* **an owner can tell what is tappable without trying.**
  - **Inventory.** [ui-ux.md §3a](./ui-ux.md#3a-tappable-items) lists every tappable item of every report and what a tap does. A new tappable item must be added there.
  - **Cue (as chosen by the product owner, 2026-12-15).** A tappable row's label is **blue (`info-600`) with a dotted underline**. Built for the **Discount order row, the Cash payment row and the KOT title**. Other rows, KPI cards and the range line show no cue and do nothing. *The spec's first proposal (a chevron `›` and a pressed fill on those rows) was not chosen and is not built.*
  - **Rows that already had a cue are unchanged:** Reports list rows, `View report ›` links, and the turning chevron on Day-wise phone cards and Category-wise rows.
  - **Not built:** the chevron `›` and the pressed fill on the three rows above (replaced by the blue label), and the one-line hints under charts (`Tap a bar for details` and the others). Whether charts should get the hints is a question for the product owner (LRP-Q13).
  - **Not tappable:** KPI cards, plain table rows (Zone/Table rows included, decided 2026-12-15), and the range line. The Cash report's payment rows stay tappable.
  - **Tests:** LRP-02-T12 (the three labelled rows) partly passes; LRP-02-T13 (chart hints) still fails, and keeps `Fails until LRP-D22 is fixed`.
- **LRP-D28: Fixed in the app 2026-12-17 (new 2026-12-17, asked by the product owner). App only; no API change.** *Before (history):* the Sales Summary has five KPI cards: `Total Revenue`, `Total Orders`, `Items Sold`, `Avg Order Value`, `Table Turnover Rate` (the fifth, `Items Sold`, was added 2026-12-15, ARP-D23). Five cards fill two rows badly (two per row on a phone, four on a tablet), and the product owner finds the design poor. *Target:* **four KPI cards that still show all five figures.** Nothing is dropped.
  - **Which figures share a card:** *Built 2026-12-17:* `Items Sold` is the second line of the `Total Orders` card (for example `3` with `9 items sold` under it), because both count what was sold. The other three cards stay as they are. This is the pairing that was proposed in LRP-Q19; **it is still not confirmed by the product owner**, so LRP-Q19 stays open. The second line is left out when the server sends no `kpi.items_sold`.
  - **Layout (built 2026-12-17):** four cards fit the tablet's four in a row, and two rows of two on a phone.
  - **Unchanged:** the figures and their rules (LRP-D4, LRP-D7, ARP-D23), `kpi.items_sold`, the Cash box card and the sections below the cards. The cards are still not tappable (LRP-D22).
  - **Tests:** LRP-03-T09 asserts it and now passes (`Fails until LRP-D28 is fixed` removed 2026-12-17). LRP-03-T08 says where `Items Sold` shows.
- **LRP-D27: Fixed in the app 2026-12-17 (new 2026-12-17, asked by the product owner). App only; no API change.** *Before (history):* the `Download as` bottom sheet (Sales Summary, Payment Mode, Order Channel, Tax) lists `PDF` and `CSV` one under the other, with a `Cancel` button at the bottom and no `✕`. *Target:* **it looks like the app's other bottom sheets** (the Custom range, the order detail, the KOT ticket).
  - **Close icon:** the shared bottom sheet's own `✕` at the top of the sheet, as in the other sheets (built 2026-12-17). A tap on it closes the sheet and downloads nothing.
  - **No `Cancel` button.** It is removed. A tap outside the sheet still closes it (LRP-D18).
  - **`PDF` and `CSV` side by side** in one row, with the same size, not one under the other. *Built 2026-12-17:* equal width, each with its file icon and its label; the title `Download as` stays.
  - **Unchanged:** which reports show the sheet, what each choice does (PDF is built on the phone; CSV is requested from the server, LRP-D20) and the toasts.
  - **Decided 2026-12-17 (LRP-Q18, resolved):** the `✕` is the shared sheet's own, the buttons keep the existing button style, and they show no loading state.
  - **Tests:** LRP-09-T14 asserts it and now passes (`Fails until LRP-D27 is fixed` removed 2026-12-17); LRP-09-T02 describes the sheet without `Cancel`.
- **LRP-D26: To fix (new 2026-12-16, asked by the product owner). App only; no API change.** *Today:* `My Downloads` is one flat list of requested files, each row showing the report, its range and when it was requested. *Target:* **the list is broken down by the day of the request.**
  - **`Today`:** every request made today (IST) is shown under a `Today` heading.
  - **Other days:** the older requests are shown in one group per day, each under its own date heading. *Proposed heading:* `<d Mon yyyy>`, as in the range line (`14 Dec 2026`); whether the previous day reads `Yesterday` was not said (LRP-Q17).
  - **Order:** `Today` first, then the older days, newest first; inside a group the newest request first. *Proposed.*
  - **Unchanged:** the row, its chip, the download icon, the `Failed` / `Expired` text, the 3 s refresh while anything is pending, the empty state and paging (LRP-D20). A request that is still `Waiting` or `Preparing` stays in the group of the day it was requested.
  - **Day of a request:** taken from the row's `requested` value. Its format and time zone were not reported (LRP-Q17), so the app's grouping rule cannot be stated more exactly.
  - **Tests:** LRP-09-T13 asserts it and carries `Fails until LRP-D26 is fixed`.
- **LRP-D25: Fixed in code 2026-12-17, not committed yet (new 2026-12-16, asked by the product owner). API and app.** *Today:* the KOT Report lists every KOT of the range, for all channels. *Target:* **the owner can filter the KOT Report by order channel.**
  - **Options:** `All channels` (the default) and each channel, the same list as the Order History filter sheet (`All Channels` plus each active channel; [HIST 03](../order-history/03-filter-and-search.md)). *Proposed.*
  - **Request:** one optional field on `POST /api/reports/kot`, `channelCode` (nullable string, must exist in `order_channels.channelCode`), as in Order History (HIST-D1); an unknown code gives 422 `The selected channel code is invalid.` *Proposed name and rule; additive: without it the report is as today.*
  - **Effect:** only the KOTs of orders of that channel are listed, and the four summary cards count only those. *Proposed (LRP-Q16).*
  - **Not asked, so not changed:** the other reports, the date chips, paging (20 a page) and the ticket sheet. The panel's KOT report shares the service (ARP-D17); whether it gets the same filter was not asked (LRP-Q16).
  - **Not decided:** where the filter sits and what it looks like, whether it is kept when the owner changes report, and whether the CSV follows it (LRP-Q16).
  - **Tests:** LRP-10-T06 (app) and LRP-10-D06, LRP-10-D07 (API) assert it and carry `Fails until LRP-D25 is fixed`.
- **LRP-D24: To fix (new 2026-12-16, asked by the product owner). App only; no API change.** *Before (history):* the `By tax rate` block of the Tax Report headed its columns `CGST (2.5%)` and `SGST (2.5%)`, half of the row's rate (LRP-D12; original text: "`CGST (half the rate)` | `SGST (half the rate)`"). *Target:* **the headings read `CGST` and `SGST`, with no percentage.** The owner does not want the percentage shown.
  - **Still shown:** the `Rate` column (`0%`, `5%`), which is the order's tax rate, and the amounts.
  - **Not changed:** the Tax summary cards and the `Tax by day` table already read `CGST` and `SGST`. CGST = SGST = half of the GST (LRP-D12) is unchanged; only the label changes.
  - **Not covered:** the Bill Payment receipt's `SGST 2.5%` and `CGST 2.5%` rows (BILL, FE-06) were not mentioned and are not changed. The PDF and CSV headings of the Tax Report were not reported (LRP-Q15).
  - **Tests:** LRP-06-T05 now asserts the target and carries `Fails until LRP-D24 is fixed`.
- **LRP-D23: To fix (new 2026-12-16, asked by the product owner). App only; no API change.** *Today:* on a phone, a Day-wise card expands to show the other columns, and the date is plain text; on a tablet the `Date` cell of the table is plain text. *Target:* **the day's date is tappable (phone: inside the expanded card; tablet: the `Date` cell), and a tap opens the Item-wise Sales Report for that day.** *The tablet was added 2026-12-16, at the product owner's request.*
  - **Where:** the Day-wise Sales Report. **Phone:** in the expanded day card; tapping the card itself still expands and collapses it. **Tablet:** the `Date` cell of each day row of the table (the `Total` row is not tappable).
  - **A tap** opens the Item-wise Sales Report for that one day (start date = end date = the tapped day, IST). The range line reads `<d Mon yyyy> · <n> orders`, and the report lists only that day's items, with the rules of [07](./07-items-and-categories.md) (ranking, `% of revenue`, `Load More`). The API already takes `from` and `to` ([api-contract.md](./api-contract.md#common-parameters)); no new field.
  - **Cue:** the date shows as a tappable item. *Proposed:* the blue (`info-600`) dotted-underlined label chosen for LRP-D22. Added to [ui-ux.md §3a](./ui-ux.md#3a-tappable-items).
  - **Back:** the back arrow returns to the Day-wise report.
  - **Not asked, so not changed:** the `Total` row and the Tax Report's `Tax by day` dates stay as they are.
  - **Not confirmed:** see LRP-Q14 (does the day replace the shared range of LRP-D21; what the tablet's report pane and list selection show after the tap; days with no orders).
  - **Tests:** LRP-06-T06 (phone) and LRP-06-T07 (tablet) assert it and carry `Fails until LRP-D23 is fixed`.
- **LRP-D13: Fixed in code 2026-12-09 (app).** The reports reuse the Dashboard's look ([ui-ux.md §13–§15](./ui-ux.md#13-design-tokens)): the colour tokens, the type scale, spacing, the 14 shared components and three chart types. There are two chart fixes: the channel donut gets distinct colours, and order bars become tappable like revenue dots. On a tablet, KPI cards sit four in a row and section cards pair up two per row.
- **LRP-D14: Accepted (2026-12-09).** The toasts `File saved to Downloads folder` and `Couldn't save the file. Try again.` show at the top of the screen, where the app's shared `Toast` sits. The design puts them at the bottom.
- **LRP-D15: Accepted (2026-12-09).** On the Sales Summary's Tax and Discount card, the two links read `Tax report ›` and `Discount report ›`. The design has two `View report ›` links. Every other card keeps `View report ›`.
- **LRP-D16: Accepted (2026-12-09).** Category-wise is a list of expandable two-line rows, not the 5-column table. Each row shows the category and its revenue, then `<n> items sold · <n> qty sold · <x>% of revenue`. A `Total` row closes the list. A tap expands `Item | Qty sold | Revenue`. Accepted for the phone. As built, the tablet shows the same list.
- **LRP-D17: Accepted (2026-12-09).** PDF charts are inline SVG in the PDF's page, not static images. The period total is still printed above each chart.
- **LRP-D18: Accepted (2026-12-09).** On a phone, the Android back button doesn't close a bottom sheet (the Custom range, `Download as`, the order detail). This is the existing behaviour of the shared `BottomSheetModal`. The `✕` button or a tap outside closes the sheet. *(`Download as` has no `Cancel` button since LRP-D27, built in the app 2026-12-17; before that, `Cancel` closed it too.)* On a tablet, back closes the dialog.
- *Status history:* LRP-D1 to D13 were *To build (2026-12-08)*. The table showed *API built 2026-12-08; app to build* for D3 to D8, D11 and D12 (D4: API built 2026-12-09). The app was built on 2026-12-09.

**Inherited:**

- RPT-D3's app part: CSV quoting (fixed in the app 2026-12-09; the code moved from `analytics/csv.ts` to `reports/reports.csv.ts` with LRP the same day), which LRP-D10 includes.
- BILL-D1 / BILL-D3 schema parts: the `payments.amount` column (LRP-D6).
- X-D1: owner only.
- X-D5: no exception text.
- AUTH-D2: switched-off and unapproved callers get 403.

## Cross-cutting open questions

LRP-Q3 to Q5 come from the document's *Open items*. The others were found while checking the document against the code on 2026-12-08. **Answered 2026-12-09:** Q1–Q4 and Q7–Q9 (details under each). **Still open, to be addressed later:** Q5 and Q6.

- **LRP-Q1: Payment time or creation time.** The document counts orders "whose payment falls in the selected range". On 2026-12-08 it was decided to keep today's rule (the order's `created_at`, LRP-D3) and to record the document's rule here.
  - An order opened at 23:50 and paid at 00:10 lands on different days under the two rules.
  - `orders` has no paid-at column. The payment time would be the `created_at` of the completing `payments` row, with a split order's time being its last completed leg.
  - Same question as ARP-Q7. Under ARP-D4 both must answer it the same way.

  **Resolved 2026-12-09:** the order's creation day stays (LRP-D3). The document's payment-time rule is not adopted. The same for the admin panel (ARP-Q7).
- **LRP-Q2: Which revenue.** The document defines Total Revenue as Taxable value + GST ± Rounding (Σ `grandTotal`, "the amount collected"). On 2026-12-08 it was decided to keep the money collected (LRP-D4).
  - The two differ only for orders paid short, which exist only in data stored before 2026-12-04.
  - The related question is whether item figures keep RPT's "payments cover the grand total" check. *Proposed:* drop it, so item totals equal Gross sales (LRP-D8).
  - Same question as ARP-Q8.

  **Resolved 2026-12-09:** Total Revenue is the **bill total**, Taxable value + GST ± Rounding = Σ `grandTotal`, as in the document. Cash, UPI and `Total collected` stay the money collected. The item full-payment check is dropped. The API and the admin panel were changed the same day (ARP-Q8).
- **LRP-Q3: Category at billing time.** The document says "an item moved to another category is counted under the category it had when the order was billed" (Category-wise report), and asks whether the category is saved on each order line.
  - *Found 2026-12-08:* `order_items` saves only `menuItemId` and `menuItemName`, so the rule needs new columns (for example `categoryId` and `categoryName`, filled when the line is created). Older lines would fall back to the item's current category (`menu_items.categoryId`).
  - The alternative is to drop the rule and always use the current category.
  - *Until answered:* the tests that depend on it are Blocked.

  **Resolved 2026-12-09:** remains as it is: an item counts under its current category. No new column on `order_items`.
- **LRP-Q4: Business day past midnight.** This is an open item of the document. Does an order at 12:30 am count for the previous day? Today days are IST calendar days. Is a cut-off time needed, and per restaurant? Same as ARP-Q4. **Resolved 2026-12-09:** remains as it is: IST calendar days, no business-day cut-off.
- **LRP-Q5: 80 mm thermal print.** This is an open item of the document. Is an 80 mm thermal print of the End Day Report needed, alongside the A4 PDF? The app already prints bills ([PRN](../printer/README.md)). **Open — to be addressed later (2026-12-09).**
- **LRP-Q6: Endpoints and where files are made.** Today's six RPT endpoints cover parts of Sales Summary, Sales Trend and Item-wise only. Payment Mode, Order Channel (with revenue), Day-wise, Category-wise, Tax and Discount have no endpoint.
  - *Proposed:*
    - one endpoint per report, `POST /api/reports/{report}` with `from` / `to` ([api-contract.md](./api-contract.md));
    - backed by a report service that takes the restaurant ID, so ARP's panel reads the same figures (ARP-Q1);
    - the app builds the PDF and CSV files from the same responses (it already has `react-native-html-to-pdf` and `react-native-blob-util`).
  - The alternative is server-made files, shared with ARP's downloads.

  **Open — to be addressed later (2026-12-09).** The nine report endpoints are built; no download endpoint exists.
- **LRP-Q7: Grouping and range rules the document leaves open.**
  - The rule "selectable only if it gives at least two points" disagrees with the examples:
    - a 7-day range that doesn't start on a Monday spans two Monday–Sunday weeks, yet Weekly is "off for 7 days";
    - a 30-day range ending on the 30th or 31st can fall in one calendar month, which gives Monthly one point.

    *Proposed:* Weekly needs a range of 8 days or more and Monthly 16 days or more, and each then also needs at least two points.
  - The default grouping isn't given. *Proposed:* Daily.
  - Custom has no stated limits. *Proposed:* no dates after today (IST), `from` ≤ `to`, and at most 366 days.

  **Resolved 2026-12-09:** as proposed: Weekly from 8 days, Monthly from 16 days (each with at least two points), default Daily, no future dates, at most 366 days.
- **LRP-Q8: Texts and states the document doesn't give.** Each item has a proposal:
  - **Turnover with no Dine In orders:** what the Table Turnover card shows for a period with no Dine In orders, since "never shown for a Takeaway-only period". *Proposed:* the card shows `—`.
  - **Most Popular tie:** *Proposed:* the channel that comes first in the order Dine In, Takeaway, Delivery, Room Service.
  - **Discount (%) column:** the stored `discountPercent` when `isDiscountPercent` is 1, otherwise `discountAmount` ÷ `subTotal` × 100. *Proposed:* always `discountAmount` ÷ `subTotal` × 100, to 2 dp.
  - **Storage permission refused** (Android 9 and earlier): today's toast is `Storage permission denied`. *Proposed:* keep it.
  - **Page size for Load More** on Item-wise and Discount. *Proposed:* 20, as in Order History.
  - **Tablet's first selection:** which report is selected when Reports opens. *Proposed:* Sales Summary, as in the mock-up.
  - **First load:** whether it still shows `Loading analytics data...`. *Proposed:* the KPI skeleton bars, with no full-screen text.

  **Resolved 2026-12-09:** as proposed, every item above (turnover `—`, tie order, Discount % = discount ÷ subtotal, page size 20, `Storage permission denied`, Sales Summary first on a tablet, skeleton bars).
- **LRP-Q9: White text on `primary`.** The document fills the active chip and toggle with `primary` `#F8A94C` and white text, which is only about 2:1 contrast. ARP-D12 says the panel uses `primary-strong` `#C2410C` for white-text fills, and that the same change applies to the Lite Reports Spec. Adopt `#C2410C` for white-text fills in the app, or keep `#F8A94C` with dark text? **Open — needs answer.**

  **Resolved 2026-12-09:** kept as it is: `primary` `#F8A94C` with white text, as in the document. The app is built that way (2026-12-09).
- **LRP-Q19: Which figures share a KPI card (new 2026-12-17, LRP-D28; needs the product owner or designer).** The request: four KPI cards, with the five details in them. Not said: which two figures are combined and how the combined card looks. *Proposal:* `Total Orders` + `Items Sold` in one card (the count of orders as the big number, `<n> items sold` as the second line), because both are counts of what was sold. *Other possible pairs:* `Avg Order Value` + `Total Orders`, or `Table Turnover Rate` with `Avg Order Value` (the two Dine In and per-order ratios). Also not said: the order of the four cards, and whether the second line is smaller or the same size. **Open.** *Built in the app 2026-12-17 (LRP-D28) as proposed: `Items Sold` is the second line of the `Total Orders` card. The product owner has not confirmed the pairing, so the question stays open.*
- **LRP-Q18: The look of the `Download as` sheet (new 2026-12-17, LRP-D27; needs the product owner or designer).** The request says "like the other sheets" but gave no more. *Proposal:* the `✕` on the same side and in the same style as the other bottom sheets (the app's shared sheet header); `PDF` and `CSV` as two equal buttons in one row, each with its file icon above or beside its label; the title `Download as` kept. Not said: whether the sheet can still be closed by a tap outside (kept, LRP-D18) and whether the buttons show a loading state while the CSV is requested. **Resolved 2026-12-17:** the shared sheet's own `✕`, the existing button style, and no loading state on the buttons; a tap outside still closes the sheet. Built in the app 2026-12-17 (LRP-D27).
- **LRP-Q17: `My Downloads` day groups (new 2026-12-16, LRP-D26; needs the product owner and the app).** Not said in the request:
  - **(a) The heading of other days.** `<d Mon yyyy>`, or `Yesterday` for the day before and dates after that? *Proposal:* the date only, as in the range line.
  - **(b) The day.** The `requested` value's format and time zone were not reported; the day must be an IST day, as in the rest of Reports. To confirm with the app and backend.
  - **(c) Paging.** The list is loaded a page at a time (`currentPage`, `lastPage`). A day can continue on the next page. *Proposal:* the group continues; no second heading for the same day.
  - **(d) A group's state.** Whether a day's group can be collapsed, and whether the groups show a count. *Proposal:* neither; plain headings.
  - **(e) Empty days.** No heading for a day without requests. *Proposal.* **Open.**
- **LRP-Q16: KOT Report channel filter (new 2026-12-16, LRP-D25; needs the product owner, app and backend).** Not said in the request:
  - **(a) Look and place.** A dropdown or chips, and where on the page (under the date chips?). *Proposal:* a single-choice control under the date chips, with `All channels` first.
  - **(b) Summary cards.** Do `KOTs sent`, `Orders with KOTs`, `Items sent` and `Avg KOTs per order` follow the filter? *Proposal:* yes, the whole report follows it.
  - **(c) Range line.** Whether the line shows the channel (for example `· Takeaway`). *Proposal:* yes.
  - **(d) How long it is kept.** Whether the choice survives a change of date chip, of report, or leaving Reports. *Proposal:* kept across date chips on this report; back to `All channels` when the report is reopened. LRP-D21's shared range does not cover it.
  - **(e) CSV.** Whether the download follows the filter. *Proposal:* yes, and its file name is not changed.
  - **(f) Which channels are listed.** Enabled channels only, or also a switched-off channel that has KOTs in the range (as in the Order Channel Report, CH-OFF). *Proposal:* both.
  - **(g) The panel.** Whether the super-admin panel's KOT report gets the same filter (ARP). *Not asked; not changed.*
  - **(h) Request field.** `channelCode` is proposed from Order History; the backend has not confirmed it. **Open.**
- **LRP-Q15: Tax Report downloads (new 2026-12-16, LRP-D24; needs the app and backend).** Whether the Tax Report's PDF and CSV also show a percentage in the CGST and SGST headings was not reported. *Proposal:* the same as the screen, no percentage. **Open.**
- **LRP-Q14: What the tapped Day-wise date does to the shared range, and where it applies (new 2026-12-16, LRP-D23; needs the product owner).** The request: in an expanded Day-wise card, tapping the date opens the Item-wise report on that day. Not said:
  - **(a) The shared range (LRP-D21).** All reports share one range. Does the one-day view replace it (so the back arrow returns to Day-wise on that one day), or only Item-wise shows the day and the shared range stays as it was? *Proposal:* the shared range stays, and the day applies to Item-wise only until the owner taps a chip there. To confirm.
  - **(b) The chips on Item-wise.** What it shows as active when it opened on one day. *Proposal:* `Custom`, as for a single day picked in the picker (LRP-02 AC4).
  - **(c) The tablet.** *Resolved 2026-12-16:* the `Date` cell of the tablet table is tappable too (asked by the product owner). *Still open:* on a tablet the reports list is on the left and the report on the right, so after the tap does the right pane switch to Item-wise on that day, and does the list highlight `Item-wise Sales`? *Proposal:* yes to both, as when the owner taps that row in the list.
  - **(d) Days with no orders.** Whether their date is tappable (Item-wise would show its empty state). *Proposal:* tappable, with the empty state.
  - **(e) The collapsed card.** Whether the date in the card's top line is also tappable. *Assumed:* no; the request says "when it expands".
  
  **Open.**
- **LRP-Q13: What the "tappable" cue looks like (new 2026-12-15, LRP-D22; needs the product owner or designer).** The request is that the user can see which items are tappable. The look was not given. *Proposal (2026-12-15, not chosen for rows):* a chevron `›` on rows and links that open something, the turning chevron on expandable rows (already built), the Reports-list pressed fill on all of them, and a one-line caption under each chart (`Tap a bar for details`, `Tap a slice to highlight it`).
  - **Chosen look for tappable rows (product owner, reported 2026-12-15):** a blue (`info-600`) label with a dotted underline, on the Discount order row, the Cash payment row and the KOT title. Built.
  - **Resolved 2026-12-15:** the Zone/Table rows stay not tappable; the Cash report's payment rows stay tappable (they open the order sheet).
  - **Still open:** should the charts get the hints (`Tap a bar for details`, `Tap a slice to highlight it`)? The app has none. To ask the product owner. Also not built: the chevron and the pressed fill on the three rows.
- **LRP-Q12: How long the shared range is kept (new 2026-12-15, LRP-D21).** The product owner asked that the range is kept when the owner changes report. Not said: (a) is it kept when the owner leaves Reports (for example opens Order History) and comes back; (b) after the app is closed; (c) after sign-out or a different owner signing in; (d) the `Custom` dates are kept as dates, so does a kept `Today` still mean the new day after midnight. *Proposal:* kept in memory while the app is open, so a different owner or a restart starts on `Today`, and a kept `Today` follows the current day. *Built 2026-12-15 (LRP-D21): the proposal is built as written.* **Still open — the product owner has not confirmed it.**
- **LRP-Q10: The `report` values the app sends, and the 404 / 405 / 422 fallback (new 2026-12-15; needs backend confirmation).** The app's fallback to a phone-built CSV (LRP-D20) assumes the server answers 404, 405 or 422 on `report` when it does not support a report. ARP-D21 says only "a panel report slug such as `tax`", and the slug table in [ARP api-contract](../admin-restaurant-profile/api-contract.md) lists nine slugs (no KOT, Zone/Table or Cash, and Sales Summary as PDF only). To confirm with the backend developer: (a) the exact `report` value the app sends for each of the 12 reports; (b) that the server accepts all 12 for an owner; (c) that an unsupported `report` returns 404, 405 or 422 and nothing else. **Open.**
- **LRP-Q11: Saving from My Downloads (new 2026-12-15; needs app confirmation).** The app saves a ready CSV to the phone's Downloads folder, but the report did not give the file name, the toast texts for saved and failed, or what happens when the storage permission is refused (Android 9 and earlier). Until confirmed, nothing is assumed beyond LRP-D20. **Open.**
## Feature-wide out of scope

From the document:

- people reports such as cashier-wise;
- income and expense (finance);
- all inventory and stock reports;
- the HSN summary;
- a cancelled items report;
- any filter other than the date;
- changes to Order History.

Also:

- the super-admin panel ([ARP](../admin-restaurant-profile/README.md));
- the User Guide's section 7.2, which the document says will be rewritten for Reports once the screens are final (it is a document task, outside this spec).
