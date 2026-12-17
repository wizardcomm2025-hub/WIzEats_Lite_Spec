# WhizEats Lite reports — UI / UX

Texts are copied from the design document of 4 Nov 2026 ([assets/reports-spec-2026-11-04.pdf](./assets/reports-spec-2026-11-04.pdf)). Texts marked *(proposed)* are not in the document (LRP-Q8). The app is English only. Built in the app 2026-12-09 (`POS_APP` commit `25d6a1e`, `src/app/main/reports/`). The accepted differences from the document are LRP-D14 to LRP-D18 ([README](./README.md#decisions)).

## 1. Navigation

| Device | Entry |
|---|---|
| Phone | Drawer `☰` → `Analytics` → `Reports` \| `Order History` (no `Dashboard`) |
| Tablet | Left rail: `Home`, `Tables`, `Menu`, `Orders`, `Reports`, `Setup`, `Logout` (as in the mock-up; `Reports` replaces `Dashboard`) |
| Role | Owner only |

## 2. Reports list

Title `Reports`. At the top of the list is a button that opens `My Downloads` (LRP-D20; its label and icon were not reported, LRP-Q11). Each row: the name (body strong), the description (caption, ink-muted) and a chevron.

| Section label | Report | Description |
|---|---|---|
| `SALES` | `Sales Summary` | `Your period at a glance · End Day Report` |
| | `Sales Trend Report` | `Revenue and order charts by day, week, month` |
| | `Day-wise Sales Report` | `Sales, tax and collections for each day` |
| `PAYMENTS AND CHANNELS` | `Payment Mode Report` | `Cash, UPI and split payments` |
| | `Order Channel Report` | `Dine In vs Takeaway` *(the document's text; with LRP-D5 the report lists every channel. Proposed: `Orders and revenue by channel`)* |
| | `Cash Report` | `Cash received, change given and net cash` (LRP-D19) |
| | `Zone/Table Wise Report` | `Dine In sales by zone and table` (LRP-D19) |
| `MENU` | `Item-wise Sales Report` | `Every item sold, best sellers first` |
| | `Category-wise Sales Report` | `Sales by menu category` |
| `KITCHEN` | `KOT Report` | `Every kitchen ticket, ready to download` (LRP-D19) |
| `TAX AND DISCOUNTS` | `Tax Report` | `GST collected, split into CGST and SGST` |
| | `Discount Report` | `Discounts given and on which orders` |

The descriptions are as on the phone mock-up. The document's table words Sales Summary as `Your day or period at a glance (End Day Report)`.

- **Phone:** a tap opens the report full screen.
- **Tablet:** the list stays on the left and the report fills the right. The selected row gets the `primary-soft` fill and a 3 px `primary` bar on its left. Sales Summary is selected first. Each choice loads the report once, on the kept range (LRP-D21, fixed in the app 2026-12-15).

## 3. Report page template

The order from top to bottom: header, date chips, range line, summary cards, then the detail cards or tables.

| Part | Content |
|---|---|
| Header | `←` back arrow, the report name (page title), and the download icon at the right; 40 % opacity when there is nothing to download |
| Chips | `Today` · `7 days` · `15 days` · `30 days` · `Custom`. 36 tall, scroll sideways if needed. Active: primary fill, white text (LRP-Q9, decided 2026-12-09) |
| Range line | `1 Nov – 4 Nov 2026 · 51 orders`; one day: `4 Nov 2026 · 8 orders`; one order: `1 order` |
| Opening range | `Today` on the first report; every later report opens on the range already chosen, and a change applies to all reports (LRP-D21, fixed in the app 2026-12-15). A `View report ›` link keeps the current range |
| Custom | The date-range picker of Order History. Half-picked: `Pick both a start and an end date.` |

## 3a. Tappable items

LRP-D22 (*partly fixed in the app 2026-12-15*). Nothing else in a report is tappable. Cue types: **chevron** `›` (opens a page, on rows that already had it), **turning chevron** (expands in place, 200 ms), **blue dotted-underlined label** (`info-600`; chosen by the product owner 2026-12-15 for the Discount order row, the Cash payment row and the KOT title; built), **hint** (a caption under a chart; proposed texts, **not built**). The chevron and the pressed fill proposed for those three rows are not built. See LRP-Q13.

| Report | Tappable item | A tap does | Cue |
|---|---|---|---|
| Reports list | Report row | Opens the report (phone: full screen; tablet: on the right) | Chevron (built) |
| Reports list | My Downloads button | Opens `My Downloads` (LRP-D20) | Button |
| Every report | Chip (`Today` … `Custom`) | Changes the range; `Custom` opens the picker | Chip |
| Every report | Download icon | Downloads, or opens `Download as` | Icon; faded when empty |
| Sales Summary | `View report ›`, `Tax report ›`, `Discount report ›` | Opens that report on the same range | Link with `›` |
| Sales Summary, Sales Trend | Revenue dot, order bar | Tooltip with the period and the figure | Hint *(proposed, **not built**; asked of the product owner)*: `Tap a point for details` / `Tap a bar for details` |
| Sales Summary, Order Channel | Donut slice, legend item | Highlights that channel | Hint *(proposed, **not built**)*: `Tap a slice to highlight it` |
| Sales Trend, Sales Summary trends | `Daily` / `Weekly` / `Monthly` | Changes the grouping | Toggle; unavailable at 40 % and not tappable |
| Day-wise (phone) | Day card | Expands the other columns | Turning chevron |
| Day-wise (phone) | The date inside an expanded day card | Opens Item-wise for that day *(LRP-D23, to fix)* | Blue dotted-underlined label *(proposed, as LRP-D22; not built)* |
| Day-wise (tablet) | The `Date` cell of a day row (not the `Total` row) | Opens Item-wise for that day *(LRP-D23, to fix; added 2026-12-16)* | Blue dotted-underlined label *(proposed; not built)* |
| Category-wise | Category row | Expands its items | Turning chevron (built) |
| Item-wise, Discount, KOT, Cash | `Load More` | Loads the next page | Button |
| Discount | Order row | Order sheet (Order History card, expanded) | Blue dotted-underlined label |
| KOT | KOT row (its title) | KOT slip sheet, with `Print` | Blue dotted-underlined label |
| Cash | Payment row | Order sheet *(in the app since 2026-12-14; kept, decided 2026-12-15, LRP-Q13)* | Blue dotted-underlined label |
| Error / empty | `Retry` | Reloads the report | Button |
| Sheets | `✕`, `Cancel` *(`Cancel` is removed from `Download as` by LRP-D27, fixed in the app 2026-12-17)* | Closes the sheet | Icon / button |

Not tappable: KPI cards, plain table rows (Day-wise's other cells and `Total` row, Tax, Payment Mode, Order Channel, Item-wise rows, Zone/Table rows, decided 2026-12-15), the range line and the section labels.

## 4. States, download and toasts

| State | Content |
|---|---|
| First load | Skeleton bars in the KPI values *(proposed: no full-screen text, LRP-Q8)* |
| Refresh | Pull down. When a report already on screen reloads (another chip), the `Updating…` banner shows |
| Empty | Icon (48), `No paid orders in this period`, then the range, centred in the space below the chips (phone and tablet). Download disabled (40 % opacity) |
| Error / offline | Icon, `Couldn't load this report`, `Retry` (primary, outlined), centred below the chips like Empty. Pull to refresh still works |
| Download sheet | `Download as` · `PDF` · `CSV` · `Cancel` (Sales Summary, Payment Mode, Order Channel, Tax; Sales Summary since 2026-12-15). *Fixed in the app 2026-12-17 (LRP-D27):* the shared sheet's `✕` at the top, no `Cancel`, `PDF` and `CSV` side by side in one row, equal width, each with its file icon, no loading state on the buttons; the line above is how it was built before (history) |
| CSV requested | Success toast with the server's message: `Report requested. Find it in My Downloads.` No file is saved at that moment (LRP-D20) |
| CSV not available | Toast `The CSV isn't available yet. Try again later.` Sales Summary only, when the server does not support the report (LRP-D20, LRP-Q10) |
| Saved | Green toast at the top (LRP-D14; the design has the bottom): `File saved to Downloads folder` (3 s) |
| Save failed | Red toast: `Couldn't save the file. Try again.` (3 s) |
| Permission refused | `Storage permission denied` *(proposed: today's text, LRP-Q8)* |

## 4a. My Downloads

Built in the app 2026-12-15 (LRP-D20). Owner only. Opened from the button at the top of the Reports list.

| Part | Content |
|---|---|
| Day groups *(LRP-D26, to fix)* | The rows are grouped by the day they were requested. A `Today` heading holds today's requests; each older day has its own heading with its date (`<d Mon yyyy>`, proposed, LRP-Q17), newest day first. No heading for a day without requests |
| Row | One per requested file: the report, its range and when it was requested (`report`, `range`, `requested`), and a status chip |
| Status chip | `Ready`, `Failed`, `Expired`, or `Waiting` / `Preparing` with a progress bar (`progress`) |
| Download icon | Only when `ready` is true. A tap fetches the file and saves the CSV to the phone's Downloads folder |
| `Failed` / `Expired` | `Request it again from the report.` There is no retry button |
| Polling | Every 3 s while `pending` is greater than 0; stops when it is 0 |
| Empty | `No downloads yet…` |
| Paging | `POST /api/reports/downloads` takes `{page}` and returns `currentPage` and `lastPage`; how the app asks for the next page was not reported |
| Not reported | The screen's title and the button's label; the toast texts for saved and failed; the error state when the list does not load (LRP-Q11) |

## 5. Sales Summary

| Card (eyebrow / title) | Content | Link |
|---|---|---|
| KPI cards *(LRP-D28, fixed in the app 2026-12-17: four cards, not five, with the same five figures; `ITEMS SOLD` is the second line of the `TOTAL ORDERS` card, for example `3` with `9 items sold` under it; the pairing is not confirmed by the product owner, LRP-Q19. The row below is how it was built before, with five cards)* | `TOTAL REVENUE`, `TOTAL ORDERS`, `ITEMS SOLD` (from `kpi.items_sold`; ARP-D23, built in the app 2026-12-15), `AVG ORDER VALUE`, `TABLE TURNOVER` with `Dine In only`. Now four cards: four in one row on a tablet, two rows of two on a phone. The second line of `TOTAL ORDERS` is left out when the server sends no `kpi.items_sold` | — |
| `COLLECTIONS` / `Cash box` | `Cash received`, `Change given`, `Net cash`, and the number of cash payments (from `cash_box`; ARP-D23, built in the app 2026-12-15). Left out when the server sends no `cash_box`. The exact title and layout were not reported | Link → Cash Report |
| `COLLECTIONS` / `Revenue Breakdown` | `Cash` tile, `UPI` tile, `Total collected`; `Includes <n> split-payment orders` (`Includes 1 split-payment order` for one) | `View report ›` → Payment Mode |
| `DISTRIBUTION` / `Order Channels` | Donut, legend with counts and %, `Most popular <channel>` | `View report ›` → Order Channel |
| `BILL BREAKDOWN` / `Tax and Discount` | `Gross sales`, `Discount` (`−₹…`), `Taxable value`, `CGST`, `SGST`, `Rounding`, `Total Revenue` | `Tax report ›` → Tax; `Discount report ›` → Discount (LRP-D15) |
| `LEADERBOARD` / `Top Selling` | `#1 Best seller · <n> sold` card (ink fill, amber badge), then ranks 2–5 `<item> · <n> sold` with revenue | `View report ›` → Item-wise |
| `PERFORMANCE` / `Revenue Trend` and `Order Trend` | As §6 | `View report ›` → Sales Trend |

The mock-up's tablet summary shows `CGST + SGST` as one line. The document's text lists CGST and SGST separately, and this spec follows the text.

## 6. Sales Trend Report

| Part | Content |
|---|---|
| Toggle | `Daily` \| `Weekly` \| `Monthly`: full card width, 36 tall, input-bg track. Unavailable: 40 % opacity. Hidden for one day |
| Revenue Trend | Period total above; line chart |
| Order Trend | Total orders above; bar chart |
| Table | `Period` \| `Orders` \| `Revenue` \| `Avg Order Value` |
| One day | A centred value in KPI value style with the date under it, no axes |

## 7. Payment Mode Report

| Part | Content |
|---|---|
| KPI / tiles | `Collected by method`: `Cash` tile, `UPI` tile, total |
| Table | `Mode` \| `Orders` \| `Amount` \| `% of revenue`; rows `Cash only`, `UPI only`, `Split` (with `Cash ₹<x> · UPI ₹<y>` under it *(proposed wording)*), `Total` |

## 8. Order Channel Report

| Part | Content |
|---|---|
| Chart | Donut of orders by channel, `Most popular <channel>` |
| Table | `Channel` \| `Orders` \| `% of orders` \| `Revenue` \| `% of revenue` \| `Avg Order Value` \| `Table Turnover` (Dine In only; others blank), `Total` row |

## 9. Day-wise Sales Report

| Device | Content |
|---|---|
| Tablet | Table `Date` \| `Orders` \| `Gross sales` \| `Discount` \| `Taxable value` \| `CGST` \| `SGST` \| `Rounding` \| `Total Revenue` \| `Cash` \| `UPI`, then `Total` |
| Phone | One card per day: Date, Orders, Total Revenue; tap to expand the rest |
| Date format | `Wed 29` (as in the Tax mock-up) |
| Date in an expanded card *(LRP-D23, to fix)* | A tappable date (blue dotted-underlined label, proposed) that opens the Item-wise Sales Report for that day. Phone: in the expanded card. Tablet: the `Date` cell of each day row; `Total` is not tappable. See LRP-Q14 |

## 10. Tax Report

| Part | Content |
|---|---|
| Cards | `TAXABLE VALUE`, `CGST`, `SGST`, `TOTAL GST` (the mock-up highlights Total GST with the accent-blue-soft tint) |
| `BY RATE` *(proposed eyebrow)* | Shown only with more than one rate. `Rate` \| `Orders` \| `Taxable value` \| `CGST` \| `SGST` \| `Total GST` *(LRP-D24, to fix: no percentage in the headings; built as `CGST (<half>%)` and `SGST (<half>%)`)* |
| `BY DAY` / `Tax by day` | `Date` \| `Orders` \| `Taxable` \| `CGST` \| `SGST` \| `GST` (the phone mock-up's short headings), `Total` |

## 11. Item-wise and Category-wise Sales reports

| Report | Content |
|---|---|
| Item-wise | `Rank` \| `Item` \| `Category` \| `Qty sold` \| `Revenue` \| `% of revenue`; `Load More` |
| Category-wise | Design: `Category` \| `Items sold` \| `Qty sold` \| `Revenue` \| `% of revenue`, `Total`. Built (LRP-D16): expandable two-line rows, the category and its revenue, then `<n> items sold · <n> qty sold · <x>% of revenue` (`1 item sold` for one), and a `Total` row (`<n> items sold · <n> qty sold`, revenue). A tap expands `Item` \| `Qty sold` \| `Revenue` (indented 16) |
| No category | `Uncategorised` *(proposed; the API returns `null`)* |

## 12. Discount Report

| Part | Content |
|---|---|
| Cards | `TOTAL DISCOUNT`, `DISCOUNTED ORDERS` (`12 of 51 orders`), `AVG DISCOUNT PER DISCOUNTED ORDER`, `DISCOUNT AS % OF GROSS SALES` |
| List | `Order no.` \| `Date and time` \| `Channel` \| `Gross bill` \| `Discount (₹)` \| `Discount (%)` \| `Bill after discount`; newest first; `Load More` |
| No discounts | `No discounts in this period` *(proposed)* |
| Tap | Opens the order in a bottom sheet: its Order History card, expanded. Not found: `Couldn't load this order. Try again.` Closed with `✕` (LRP-D18) |

## 12a. KOT, Zone/Table and Cash reports (LRP-D19)

API built 2026-12-11; app built 2026-12-14 (not committed yet), on the page template of §3. The panel shows the same figures ([ARP ui-ux §6](../admin-restaurant-profile/ui-ux.md#6-reports-tab)). Download: CSV only (requested from the server, LRP-D20).

| Report | Content |
|---|---|
| KOT Report *(LRP-D25, to fix: a channel filter, `All channels` plus each channel; look and place not decided, LRP-Q16)* | Cards `KOTs sent`, `Orders with KOTs`, `Items sent`, `Avg KOTs per order`; list of KOT cards (`KOT number`, order number with an `Open` tag when unpaid, time, `For`, `3 items · 5 qty`), newest first, `Load More`; a tap opens the ticket sheet (below). No status |
| Zone/Table Wise Report | Cards `Dine In revenue`, `Dine In orders`, `Avg order value`; expandable zone rows with their tables (idle tables greyed) and a total; no `time occupied` while it is not recorded |
| Cash Report | Cards `Cash received`, `Change given`, `Net cash`, `Cash payments`; a check line (matches or not); `Cash by day` (not for a one-day range); the list of cash payments with a `Split` tag, `Load More` |

**KOT ticket sheet** (bottom sheet, laid out like the printed KOT slip): the restaurant name, then `<KOT label> <n>`; `Date:` and `Time:` on the left, the channel and `Order No: <n>` on the right; `Zone: <zone>` on the left and the table on the right (Dine In only); `ORDER ITEMS` with `#`, `ITEM NAME`, `QTY` and the numbered items; `TOTAL ITEMS` with the total quantity; the note in a dashed box (`Note:`). `Print` reprints the KOT through the same print path as a fresh KOT (spinner while printing).

**CSV layouts:**

| Report | Rows | Columns |
|---|---|---|
| KOT | One row per item | `KOT No.`, `Order No.`, `Sent`, `For`, `Item`, `Qty`, `Note`, `Order paid` |
| Zone/Table | One row per table, a `(zone total)` row per zone, then `Total` | `Zone`, `Table`, `Seats`, `Tables`, `Orders`, `Revenue`, `% of Dine In revenue`, `Avg order value`, `Table turnover`, `Idle` |
| Cash | One row per payment | `Bill No.`, `Time`, `Channel`, `Bill total`, `Cash part`, `Cash received`, `Change given`, `Split` |

KOT and Cash are paged on screen, so the CSV fetches every page first.

## 13. Design tokens

The colours were sampled from the User Guide screenshots. The document marks three of them "confirm".

| Token | Hex | Used for |
|---|---|---|
| primary | `#F8A94C` | Download button, active chip and toggle, active tablet nav item, page icon tile |
| primary-soft | `#FDE5C9` | Bar chart fill (gradient from `#FBCD98` at the top), selected tablet row |
| ink | `#0F172A` | Primary text, tablet sidebar, best seller card |
| ink-muted | `#64748B` (confirm) | Labels, eyebrow text, axis labels, secondary values |
| border | `#E2E8F0` (confirm) | Card borders, table row dividers, input borders |
| page-bg | `#F1F5F9` | Screen background behind cards |
| surface | `#FFFFFF` | Cards, table backgrounds |
| input-bg | `#F9FBFD` | Date-range box, inactive chips |
| accent-blue | `#2563EB` | Revenue line and dots, `Most popular` value, links (`View report`) |
| accent-blue-soft | `#EFF6FF` | UPI tile, Total Orders card tint, revenue area fill (`#E9EFFD`) |
| success | `#22C55E` | Cash icon, success toast |
| success-soft | `#F0FDF4` | Cash tile, Total Revenue card tint |
| purple / purple-soft | `#A855F7` / `#FAF5FF` | Avg Order Value icon and card tint |
| amber / amber-soft | `#F59E0B` / `#FFFBEB` | Table Turnover icon and card tint, best seller badge |
| danger | `#EF4444` (confirm) | Error state |

**Type scale** (sp; the app's font):

| Style | Size / weight | Used for |
|---|---|---|
| Page title | 20 / 700 | `Reports`, the report name in the header |
| Card title | 18 / 700 | `Revenue Breakdown`, `Tax by day` |
| Eyebrow | 11 / 600, uppercase, 0.08em spacing | `COLLECTIONS`, `PERFORMANCE` |
| KPI value | 22 / 700 | Numbers on KPI and summary cards |
| KPI label | 11 / 600, uppercase | `TOTAL REVENUE` |
| Body | 14 / 400 | Rows, descriptions |
| Body strong | 14 / 600 | Report names in the list, table totals row |
| Caption | 12 / 400 | Range line, chart axis, table header |

**Spacing and shape:**

- **Spacing:** page side padding 16, gap between cards 12, card inner padding 16 (20 on a tablet).
- **Radius:** cards 16; tiles, tables and buttons 12; chips fully round.
- **Cards:** white, 1 px border, shadow `0 1 3 rgba(15,23,42,0.06)`.
- **Touch targets:** at least 44 × 44.
- **Numbers in tables:** right-aligned, with tabular digits.

## 14. Components

| Component | Anatomy | States | Used in |
|---|---|---|---|
| Report list row | 64 tall, 16 side padding; name over description, chevron; divider (the pattern LRP-D22 reuses for every tappable row) | Pressed: page-bg. Tablet selected: primary-soft + 3 px primary bar | Reports list |
| Section label | Eyebrow, 24 above the first row of each group | — | Reports list |
| Report header | Back arrow, report name, download icon | Download disabled (40 %) when empty | Every report |
| Date chips | Today, 7 days, 15 days, 30 days, Custom; 36 tall | Active: primary fill, white text (LRP-Q9) | Every report |
| Range line | `1 Nov – 4 Nov 2026 · 51 orders` | Updates with the filter | Every report |
| KPI card | Icon tile 36 (tinted), KPI label, KPI value; 2 per row phone, 4 tablet | Skeleton bar while loading | Sales Summary, Tax, Discount, Payment Mode |
| Section card | Eyebrow + card title left, icon tile right, content, optional `View report ›` | — | All reports |
| Breakdown tile | Tinted tile: icon, label, amount; total row under a divider | — | Revenue Breakdown, Collected by method |
| Segmented toggle | `Daily` \| `Weekly` \| `Monthly`, full width, 36 tall | Active: primary. Unavailable: 40 %, not tappable. Hidden for one day | Sales Trend, Sales Summary trends |
| Data table | Header row (caption, ink-muted, page-bg), rows 44 tall, Total row body strong on page-bg | The first column stays fixed while the others scroll sideways; on a wide tablet pane the columns stretch to fill the card | Day-wise, Item-wise, Category-wise, Tax, Discount, Payment Mode, Order Channel |
| Expandable row | Chevron; sub-rows indented 16 | Chevron rotates 90°, 200 ms | Category-wise (phone and tablet, LRP-D16), Day-wise phone cards |
| Download sheet | `Download as`, `PDF` and `CSV` with file icons, `Cancel`. *Fixed in the app 2026-12-17 (LRP-D27): the shared sheet's `✕` at the top, no `Cancel`, the two buttons in one row, equal width* | Two-format reports only | Sales Summary, Payment Mode, Order Channel, Tax |
| Toast | Top (LRP-D14); green / red | Hides after 3 s | Every report |
| Empty and error states | Icon 48, title (body strong), one line (body, ink-muted); error adds `Retry` | Pull to refresh works | Every report |

`Load More` reuses the Order History button and paging (Item-wise, Discount).

## 15. Charts

| Chart | Style | Interaction |
|---|---|---|
| Revenue Trend (line) | Smooth line 2 px accent-blue; dots 8 px, white fill, blue border; area accent-blue-soft; period total above (KPI value) | Tap a dot → tooltip with period label and amount (`₹8,079.00`); the dot fills blue |
| Order Trend (bar) | Vertical bars, gradient `#FBCD98` → `#FDE5C9`, top corners radius 4; total orders above | Tap a bar → tooltip with period label and count; the bar turns solid primary |
| Order Channels (donut) | 60 % inner radius; Dine In `#F8A94C`, Takeaway `#0F172A`, Delivery `#2563EB`, Room Service `#A855F7` (LRP-D5); total orders in the centre; legend right with counts and % | Tap a slice or legend item to highlight it |

**Common chart rules:**

- **Size:** height 200 on a phone and 260 on a tablet; the chart fills the card width.
- **Y-axis:** 4–5 gridlines in the border colour, with rounded labels (`₹8k`).
- **X-axis:** caption-size labels in ink-muted. The labels are:
  - Daily: `Sat 1`;
  - Weekly: `27 Oct–2 Nov`;
  - Monthly: `Oct`.

  They thin out automatically for 30 points.
- **Single day:** a centred value with the date under it, and no axes.
- **Tooltips:** one at a time; tapping outside the chart closes it.
- **PDF:** charts are inline SVG (LRP-D17; the document says static images), with the period total printed above.
