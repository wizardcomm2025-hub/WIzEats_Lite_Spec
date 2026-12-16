# Super-admin restaurant profile — UI / UX

**Status: designed, not built (2026-12-08).** These are pages of the Blade super-admin panel, for a desktop browser drawn at 1440 px wide. The texts are in English, copied verbatim from the design ([assets/design-spec-2026-12-08.pdf](./assets/design-spec-2026-12-08.pdf), [assets/screens-2026-12-08.pdf](./assets/screens-2026-12-08.pdf)). Translations into es, de and bn are ARP-Q14. The tester cases quote this file. There is no POS app screen.

## 1. Pages and entry points

| Page | URL | Reached from | Who |
|---|---|---|---|
| Restaurant Directory | `/admin` | sign-in; `← All restaurants` | any signed-in super admin |
| Restaurant Profile → tab | `/admin/restaurants/{id}/…` | a directory row; old URLs (redirect) | same |

## 2. Top bar (every page)

`WhizEats Lite Admin` on the left (it was `WizardComm`), then the **restaurant dropdown** — a 340 px pill (store icon, label `Restaurant`, the open restaurant's name) that opens a 460 px card: a search box, `All restaurants`, then every onboarded restaurant A–Z with its name in bold and its address below (ARP-D14, since 2026-12-11; it replaced the `Super Admin` badge). The language menu (`English` …) and `Logout` are on the right. It uses the gradient of ARP-D12. There is no date dropdown, bell or `Export Report` (ARP-D7).

## 3. Restaurant Directory

| Part | Content |
|---|---|
| Heading | `Restaurant Management` / `Manage all registered restaurants and their compliance details` |
| Counts | `Total Restaurants`, `Active`, `Inactive`, `Pending approval`. Clicking a count filters the table to it, and clicking it again clears the filter. The active count looks selected |
| Card | `Restaurant Directory`; search placeholder `Search name, owner, phone or ID` |
| Columns | `#` (`01`, `02`, … continuing across pages), `RESTAURANT` (name; below it `ID 01a1158a…4022` in caption size, a copy icon, and the full ID on hover), `OWNER`, `CONTACT`, `LOCATION` (2 lines at most, full text on hover), `LAST ORDER ↓` (e.g. `Today, 1:10 PM`, `3 Dec, 2:27 PM`, or `No orders yet`), `STATUS` (an on / off switch labelled `Active` / `Inactive`: green when on, grey when off; ARP-D19), `APPROVAL` (`Approved` chip, `Rejected` chip, or `Accept` and `Reject` buttons) |
| Row | Clicking anywhere on the row opens the profile, except on the status cell, `Accept`, `Reject` or the copy icon. The hover fill is page-bg. There is no expand chevron and no details row |
| Sorting | Default `LAST ORDER`, newest first; `RESTAURANT` (name) and `LAST ORDER` headers sort, and clicking again reverses (ARP-Q9) |
| Footer | `Showing 1 to 6 of 6 results` and pagination, 25 rows a page |
| Empty search | `No restaurants found` |
| Status popup | Turning off: title `Turn off <name>?`, text `The restaurant becomes Inactive. Its owner and staff cannot use the app until you turn it on again.`, buttons `Cancel` and `Turn off` (red). Turning on: title `Turn on <name>?`, text `The restaurant becomes Active and its users can use the app again.`, buttons `Cancel` and `Turn on` (green). `Esc` cancels (ARP-D19) |
| Status saved | Green message at the top: `<name> is now Inactive.` / `<name> is now Active.` |

The `ID` is shortened to its first 8 and last 4 characters (`01a1158a…4022`). The copy icon copies the full 32-character ID, and the toast says `Copied` (proposed). `Last order` uses `Today, h:mm AM`, `Yesterday, h:mm AM`, or `D Mon, h:mm AM` (IST).

## 4. Profile header (every tab)

| Zone | Content |
|---|---|
| Top line | `← All restaurants`. This goes back to the directory with its last filter, search and page |
| Identity | A logo tile (the first letter on primary-soft when there is no logo); the name (24 / 700); the `WhizEats Lite` label; the `Active` / `Inactive` chip; the `Approved` / `Pending approval` / `Rejected` chip |
| Facts row 1 | owner name · phone (click to copy) · address |
| Facts row 2 | `GST <number>` · `FSSAI <number>` · `ID 01a1158a…4022` (copy icon) |
| Since | `On WhizEats since 12 Nov 2026` (ARP-Q5) |
| Setup chips | Each enabled channel (`Dine In`, `Takeaway`, `Delivery`, `Room Service`, each with its colour dot), plus `KOT on` / `KOT off` |
| At a glance (right) | `LAST ORDER`, e.g. `5 days ago` with `3 Dec, 2:27 PM` under it (the exact time on hover), or `No orders yet`. `ORDERS THIS MONTH`, e.g. `27` with `Dec 2026`. `REVENUE THIS MONTH`, e.g. `₹11,905.00` with `Dec 2026`. `USERS`, e.g. `4` with `1 owner · 3 staff`. These ignore the range |

A missing value shows `Not added` in ink-muted, never an empty gap. A missing GST or FSSAI also shows a small amber warning icon, written as `GST not added` and `FSSAI not added` on a pending profile.

**Pending restaurant** (`isApproved` 0): a yellow banner under the header reads `Awaiting approval. Check GST and FSSAI before approving.`, with `Accept` and `Reject`. Accepting or rejecting reloads the profile with the new chip, and the banner goes. These are the ONB-03 actions.

## 5. Tab bar

`Reports` · `Order History` with the live count (`6 live`) · `Menu` · `Tables & Zones` · `Users` with the total (`4`) · `Settings`. The active tab has a 3 px primary underline and ink text, and the others are ink-muted. The bar sticks to the top while scrolling. The browser title is the restaurant's name on every tab.

## 6. Reports tab

**Report list (left, 280 px).** It has the section headings `SALES`, `PAYMENTS AND CHANNELS`, `MENU`, `KITCHEN` and `TAX AND DISCOUNTS` (twelve reports, ARP-D17). Each row shows a name and a one-line description:

| Section | Name | Description |
|---|---|---|
| SALES | `Sales Summary` | `The period at a glance (End Day Report)` |
| SALES | `Sales Trend Report` | `Revenue and order charts by day, week or month` |
| SALES | `Day-wise Sales Report` | `Sales, tax and collections for each day` |
| PAYMENTS AND CHANNELS | `Payment Mode Report` | `Cash, UPI and split payments` |
| PAYMENTS AND CHANNELS | `Cash Report` | `Cash received, change given and net cash` |
| PAYMENTS AND CHANNELS | `Order Channel Report` | `Orders and revenue by channel` |
| PAYMENTS AND CHANNELS | `Zone/Table Wise Report` | `Dine In sales by zone and table` |
| MENU | `Item-wise Sales Report` | `Every item sold, best sellers first` |
| MENU | `Category-wise Sales Report` | `Sales by menu category` |
| KITCHEN | `KOT Report` | `Every kitchen ticket, ready to download` |
| TAX AND DISCOUNTS | `Tax Report` | `GST collected, split into CGST and SGST` |
| TAX AND DISCOUNTS | `Discount Report` | `Discounts given and on which orders` |

The selected row has a primary-soft fill and a 3 px primary bar on the left.

**Report header.** The report name (20 / 700) with its description under it. On the right is `Download PDF` or `Download CSV` for a single-format report, or `Download ▾` with a menu for a two-format one: `DOWNLOAD AS`, `PDF` / `A4, with charts`, `CSV` / `For Excel or Google Sheets`.

**Date filter.** The chips are `Today`, `Yesterday`, `7 days`, `15 days`, `30 days` and `Custom` (with a calendar icon). The active chip is filled in primary-strong. The line under the chips reads `9 Nov – 8 Dec 2026 · 62 paid orders`, or for a single day `Tue 8 Dec 2026 · 0 paid orders`. The count uses `1 paid order` in the singular.

**Custom picker.** It shows two months side by side. The heading reads `Custom range · 1 Nov – 4 Nov 2026`, and under it `4 days selected. Click one date twice for a single day.` The buttons are `Cancel` and `Apply`. Days after today can't be picked.

**Per-report admin differences** (everything else is as in the Lite Reports Spec, ARP-Q1):

| Report | Admin difference |
|---|---|
| Sales Summary | 5 KPI cards in one row: `TOTAL REVENUE`, `TOTAL ORDERS`, `ITEMS SOLD`, `AVG ORDER VALUE`, `TABLE TURNOVER` (sub-line `Dine In · 20 orders, 7 tables`). Order Channels lists every channel shown (ARP-D3), with `Most popular: Takeaway`. Top Selling shows a `BEST SELLER` card plus ranks `02`–`10`. Cards: `Revenue Breakdown` (`Cash`, `UPI`, `Total Collected`, `Includes 4 split-payment orders`), `Order Channels`, `Tax and Discount`, `Top Selling`, `Revenue and Order Trend`, each with a link to its full report (`Payment Mode Report ›` …) Revenue Breakdown is followed by a `Cash box` card: `Cash received` (green), `Change given` (amber), `Net cash` (outlined), `N cash payments. Net cash matches Cash in Revenue Breakdown.` and a `Cash Report ›` link (ARP-D17) |
| Sales Trend Report | Toggle `Daily` / `Weekly` / `Monthly`. The revenue line chart and the order bar chart are each 280 px tall at full width. Hovering a point shows a tooltip (`Fri 20 Nov` / `₹10,029.00`, `25 orders`). Table `By day` (`Period`, `Orders`, `Revenue`, `Avg Order Value`, `Total`) lists only days with orders, with the note `20 days with no orders are hidden here and listed with zeros in the CSV.` |
| Day-wise Sales Report | Always the full table: `Date`, `Orders`, `Gross sales`, `Discount`, `Taxable value`, `CGST`, `SGST`, `Rounding`, `Total Revenue`, `Cash`, `UPI`, and a `Total` row. One row per day, zeros included (`30 rows for 30 days; days without orders show zeros.`). The date column stays fixed when the table scrolls sideways |
| Payment Mode Report | `Collected by method` (`Cash (split parts included)`, `UPI (split parts included)`, `Total Collected`). `Orders by payment mode` rows `Cash only`, `UPI only`, `Split · cash ₹438.00 + UPI ₹660.00`, `Total`, then the check line `Total orders = 62 and total amount = ₹39,887.00, matching Sales Summary.` |
| Order Channel Report | A donut with the total in the centre (`62` / `orders`) and the legend to the **right**, never over the chart (dot, channel, orders, %). Table `Channel comparison`: `Channel`, `Orders`, `% of orders`, `Revenue`, `% of revenue`, `Avg Order Value`, `Table Turnover` (Dine In row only), `Total`. Note: `Table Turnover = Dine In orders ÷ tables (20 ÷ 7). Shown on Dine In only.` |
| Item-wise Sales Report | Search `Search items`. Columns `Rank`, `Item`, `Category`, `Qty sold`, `Revenue`, `% of revenue`. 50 rows a page with page numbers (`Showing <a> to <b> of <n> items`) instead of Load More |
| Category-wise Sales Report | `Category`, `Qty sold`, `Revenue`, `% of revenue`, `Total`. Clicking a category expands its items under it (chevron) |
| Tax Report | Cards `TAXABLE VALUE`, `CGST`, `SGST`, `TOTAL GST`. `By tax rate` (only when the range has more than one rate: `Shown because the range has two rates.`), and `Tax by day` (days without orders left out: `Days with no orders are left out of this table.`). The PDF header has the GST number |
| KOT Report | The range line counts KOTs (`3 KOTs`; empty: `No KOTs in this period`). Cards `KOTS SENT`, `ORDERS WITH KOTS` (`2 paid · 1 open`), `ITEMS SENT` (`8 qty`), `AVG KOTS PER ORDER`. Table `KOTs sent`: `KOT No.`, `Order No.` (with the order date and an amber `Open` tag when unpaid), `Sent`, `For` (`Main Hall · Table 2` or the channel), `Items` (`3 items · 5 qty`); no status column. 50 rows a page with page numbers. A row opens the 420 px ticket dialog (restaurant, KOT, order, time, for, items, note; closed with ×, Esc or a click outside; no Print button) |
| Zone/Table Wise Report | Cards `DINE IN REVENUE`, `DINE IN ORDERS`, `AVG ORDER VALUE`, `AVG TIME OCCUPIED` (`—`, `Not recorded yet`). Table `Sales by zone and table`: `Zone / Table`, `Tables`, `Orders`, `Revenue`, `% of Dine In revenue`, `Avg order value`, `Table turnover`, and a `Total` row. A zone row opens and closes its tables (indented, `4 seats`); the first zone is open; idle tables are greyed with `idle` |
| Cash Report | Cards `CASH RECEIVED`, `CHANGE GIVEN`, `NET CASH`, `CASH PAYMENTS`. The check line: green `✓ Net cash matches Cash in Payment Mode Report (₹…)`, or red with both amounts and a `Payment Mode Report ›` link. `Cash by day` (`Date`, `Cash payments`, `Cash received`, `Change given`, `Net cash`, `Total`; hidden for a one-day range). `Cash payments`: `Bill No.` (a link to the order panel, with a blue `Split` tag), `Time`, `Channel`, `Bill total`, `Cash part`, `Cash received`, `Change given`; 50 a page |
| Discount Report | Cards `TOTAL DISCOUNT`, `DISCOUNTED ORDERS` (`9 of 62`), `AVG PER DISCOUNTED ORDER`, `% OF GROSS SALES`. Table `Discounted orders`: `Order no.` (a link), `Date and time`, `Channel`, `Gross bill`, `Discount (₹)`, `Discount (%)`, `Bill after discount`, newest first. Note `Newest first. Click an order number to open its detail. Bill after discount is before tax.` Clicking an order opens the History detail panel (§7) |

## 7. Order History tab

The sub-tabs are `Live Orders <n>` (the default, with a green dot) and `History <n>`.

**Live Orders:**

| Part | Content |
|---|---|
| Intro | `Running orders that are not paid yet. View only: payment is collected in the WhizEats Lite app.` |
| Refresh | `Updated 1:03 PM · refreshes every 30 s` and a `Refresh` button |
| Summary | `LIVE ORDERS` `6` / `4 Dine In · 2 Takeaway`; `AMOUNT SO FAR` `₹2,579.00` / `Before tax`; `TABLES IN USE` `3 of 7` / `Main Hall 2 · Balcony 1`; `OLDEST OPEN` `6 days` / `ALQGMO/9 · 2 Dec` |
| Channel chips | `All 6`, `Dine In 4`, `Takeaway 2` (and other enabled channels, each with its count) |
| Stale banner | `2 orders have been open for more than 12 hours. They may need closing in the app.` (`1 order has been open …` in the singular); shown only when there is at least one |
| Columns | `Order No.` (`ALQGMO/9 · 2 Dec`), `Channel`, `Table` (Dine In; `Not saved` when the order has none; `—` for other channels), `Items`, `Amount so far`, `Opened` (the time today, or `2 Dec, 11:23 AM`), `Open for` (`55 min`, `5 h`, or an amber tag `Open 6 days` once stale) |
| Footer note | `Oldest first. An order leaves this list when it is paid (it moves to History) or cancelled.` |
| Detail panel | `RUNNING ORDER`; `ALQGMO/2 · 8 Dec`; chips `Live · unpaid` and the channel; `Table` `Balcony 1 · 8 seats`, `Taken by`, `Opened` `8 Dec 2026, 12:15 PM`, `Open for`; `ITEMS · 6` rows (item, `2 × 200`, amount); `Amount so far`; `Before discount and tax. The bill is worked out when payment is collected in the app.`; lock note `View only. Collect payment, edit items, cancel and print happen in the WhizEats Lite app, not here.` |
| Empty | `No live orders right now` |

There is no date filter and no Download on Live Orders (ARP-D7).

**History:**

| Part | Content |
|---|---|
| Intro | `Closed orders in the period: paid and cancelled` |
| Controls | The date filter (§6) and the range line; a status control `All <n>`, `Paid <n>` (the default), `Cancelled <n>`; search `Order number or order ID`; `Download CSV` |
| Columns | `Order No.` (`ALQGMO/1 · 3 Dec`), `Channel` (dot and name), `Items`, `Payment` (`Cash` / `UPI` / `Split`), `Total`, `Status` (`Paid` success-soft / `Cancelled` danger-soft), `Date and time` (`3 Dec 2026, 02:27 PM`). A paid order at `₹0.00` also gets a grey `₹0 bill` tag |
| Footer | `Showing 1 to 25 of 62 results` and pagination, 25 a page |
| Detail panel (440 px, slides in from the right) | `ORDER DETAIL`; `ALQGMO/11 · 2 Dec`; the status and channel chips; `Order ID` (shortened, full on hover), `Date and time`, `Table` (Dine In), `Waiter`; `ITEMS` (item, `1 × 180`, amount); `Gross sales`, `Discount`, `Taxable value`, `CGST (2.5%)`, `SGST (2.5%)`, `Rounding`, `Total`; payment `Paid by Cash ₹268.00`, or for Split the cash and UPI parts. It closes with `×` or Esc. View only |
| Empty | `No paid orders in this period`, with the range repeated |

## 8. Menu tab

The sub-tabs are `Categories` and `Items`, with the counts `11 categories · 41 items`.
- **Categories:** `SL No`, `Category`, `Items` (`4 items`), `Visible` (switch), `Actions` (edit), and `+ Add Category`.
- **Items:** a category filter (`Category: Classic Veg Pizza`, or all), search `Search items`, then `SL No`, `Category`, `Item`, `Price` (`₹75.00`), `Visible`, `Actions`, and `+ Add Item`.

The dialogs and the switches are MENU-03's. The Delete icon shown on the screens is ARP-Q10.

## 9. Tables & Zones tab

The sub-tabs are `Zones` and `Tables`, with the counts `5 zones · 7 tables · 32 seats`, and the buttons `+ Add Zone` and `+ Add Table`.
- **Tables** groups tables into one card per zone: the zone name, `4 tables · 16 seats`, the zone's Visible switch and edit, then a tile per table (`Table 1` / `4 seats`). A zone with no tables shows `No tables in this zone`.
- Zones with the same name are numbered for display only: `Main Hall`, `Main Hall (2)`, `Main Hall (3)`.

The dialogs are TBL-03's.

## 10. Users tab

The heading is `Users` with a summary such as `4 users · 1 owner, 1 waiter, 2 chefs`, and `+ Add User` (ARP-Q10).
- **Columns:** `SL No`, `Name` (with an initial avatar), `Phone`, `Role` (a chip: `Owner`, `Waiter`, `Chef`), `Active` (switch), `Actions` (edit).
- **Owner row:** pinned first. Its switch is on and disabled, with `Owner, always active`.

The edit dialog is STAFF-04's.

## 11. Settings tab

Four cards in one form (ARP-D24). There is **one `Save` button**, in a bar fixed to the bottom of the screen, with the state text `No changes` / `Unsaved changes` beside it; `Save` is disabled (40 % opacity) until a field changes. A server error for a field shows under it; an error with no field shows at the left of the bar. The browser warns before leaving with unsaved changes.

| Card | Fields |
|---|---|
| `DETAILS` / `Restaurant details` | `Restaurant name`, `Contact number`, `Email` (hint `The owner's PIN reset and approval mails go here`), `Owner name`, `Address` |
| `COMPLIANCE` / `Compliance` | `GST number` (hint `15 characters`), `FSSAI number` (hint `14 digits`) |
| `CONFIGURATION` / `Configuration` | switches: `Enable Restaurant` / `Takes orders. Turning this off asks for confirmation.`; `Enable Take Away` / `Shows Takeaway as an order channel`; `Enable Delivery` / `Shows Delivery as an order channel`; `Enable Room Service` / `Shows Room Service as an order channel`; `Enable KOT` / `Prints kitchen order tickets`; `Group items in a KOT` / `Puts the items of one order in one kitchen ticket`; `Show KOT in bill` / `Prints the KOT number on the bill`; `Enable Discount` / `Lets staff give a discount on a bill`; read-only lines `Product` (`WhizEats Lite`), `Restaurant code`, `QR` (`Set` / `Not set`) |
| `BILLING AND KOT` / `Billing and KOT` | `Tax %` and `Service charge %` (hint `0 to 100. Leave empty for none.`), `Invoice prefix`, `KOT display name` (hint `Up to 100 characters`) |

Turning `Enable Restaurant` off opens a confirmation at once (`Turn off` keeps it off until `Save`; `Cancel` puts it back on):
- Title: `Turn off The Wooddy Pizza?`
- Text: `The Wooddy Pizza will stop taking orders until it is turned back on. Past orders and reports stay.`
- Buttons: `Cancel` and `Turn off` (red).

A successful save shows a green toast, and the profile header updates straight away. The toast text is not in the design; *proposed:* `Saved` (ARP-Q12). A validation error shows the server's message under the field, and nothing is saved.

## 12. Feedback states (Reports and History)

| State | What the admin sees |
|---|---|
| Loading | Skeleton bars in place of values and charts; the report list stays usable |
| Empty | `No paid orders in this period`, with the range repeated (e.g. `Tue 8 Dec 2026. Wooddy Pizza's last paid order was on 3 Dec.`); Download disabled at 40 % opacity |
| Error | `Couldn't load this report` / `Check the connection and try again.` / `Retry` |
| Pending restaurant (Reports tab) | `No reports yet` / `Reports will appear once this restaurant is approved and takes its first order.` |
| Download requested | Green toast `Report requested. Find it in Downloads.` with an `Open Downloads` link; bottom-centre (ARP-D20) |
| Download request failed | Red toast `Couldn't request the report. Try again.` |

**Downloads page (`/admin/downloads`, ARP-D20).** Opened from `Downloads` in the top bar (before the language menu). A table of the signed-in admin's own requests, newest first: `Restaurant`, `Report`, `Date range`, `Requested` (IST), `Status` chip (`Waiting`, `Preparing`, `Ready`, `Failed`, `Expired`), `Progress` (a bar with the percentage) and an action: a download icon when `Ready`, `Try again` when `Failed` or `Expired`, a disabled icon while waiting. While a row is `Waiting` or `Preparing` the bars update every 3 seconds, and the page reloads when a status changes. Empty: a short text that downloads appear here. 25 to a page.

## 13. Design tokens and layout

Reuse the Lite Reports design system, sized for desktop (ARP-D12).

| Item | Value |
|---|---|
| Layout | content max width 1440 px; page side padding 32; gap between cards 16; card padding 24; report list 280 px |
| Type | Lite's sp values in px; profile name 24 / 700; report name 20 / 700; font Inter |
| Tables | rows 48 px; hovered row page-bg; numbers right-aligned, tabular digits |
| Grids | KPI cards 5 a row on Sales Summary, 4 elsewhere; section cards 2 a row at ≥ 1280 px, 1 below |
| Charts | 280 px tall, full card width, tooltips on hover |
| Top bar | gradient `#C2410C` → `#9A3412` (white text ≥ 5:1) |
| `primary-strong` | `#C2410C`: Download, the active date chip, active toggles, page numbers, Save and Apply |
| `primary` | `#F8A94C`: fills without text only (tab underline, selected report bar, Dine In slice, chart bars) |
| Chip text | success `#15803D`, amber `#B45309`; `WhizEats Lite` label on primary-soft with `#9A5B13` text |
| Channel colours | Dine In `#F8A94C`, Takeaway `#0F172A`, Delivery `#2563EB`, Room Service `#A855F7` |
| Numbers | `₹1,23,456.00`; counts without decimals (ARP-D8) |

## 14. Sizes

The design is drawn at 1440 px. Section cards drop to one a row below 1280 px. No phone layout is specified.
