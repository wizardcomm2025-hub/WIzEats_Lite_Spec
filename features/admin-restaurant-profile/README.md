# Super-admin restaurant profile & reports

Super admins today reach a restaurant's data through a left sidebar of separate pages. Those pages show 3 of the 9 WhizEats Lite reports, and their numbers disagree with each other ([ADM](../admin-panel/README.md)). This feature replaces those pages with one **Restaurant Profile** page per restaurant. A fixed header shows the restaurant's identity, compliance and setup. Six tabs below it hold the data: **Reports** (the 9 Lite reports), **Order History** (Live Orders and History), **Menu**, **Tables & Zones**, **Users** and **Settings**. The aim is that a super admin sees everything the owner sees, plus compliance and setup, without signing in as the owner, and that both see the same numbers for the same range.

**Status: designed, not built (spec written 2026-12-08).** This spec is written first, and the backend and the panel UI are then built from it. Every test case in [test-cases/](./test-cases/README.md) therefore fails until the feature is built. A feature-wide note replaces the per-case `Fails until` tags (a deviation from [conventions.md → Decision status](../../conventions.md#decision-status), noted here). Cases whose expected result depends on an open question are marked `Blocked: ARP-Qn`.

**Sources:**
- *WhizEats Super Admin: Restaurant Profile & Reports Spec*, 8 Dec 2026, by Debansu Paul: [assets/design-spec-2026-12-08.pdf](./assets/design-spec-2026-12-08.pdf).
- *Restaurant Profile Screens*: [assets/screens-2026-12-08.pdf](./assets/screens-2026-12-08.pdf). These are 17 screens at 1440 px, drawn with The Wooddy Pizza's data for 9 Nov – 8 Dec 2026. The cash / UPI split, tax, discount and rounding figures on them are sample values.
- **How much of the 9 reports is covered:** this spec records only what the admin design says about them. That covers the download format, the admin differences and the data rules. Each report's full contents (figures, columns, chart and CSV / PDF layout) come from the **WhizEats Lite Reports Spec (4 Nov 2026)**, which is not yet in this folder (decided 2026-12-08; see ARP-Q1). *Update 2026-12-08:* that document is now specified as its own feature, [LRP](../lite-reports/README.md).

**Feature code:** `ARP` (test IDs `ARP-01-T01`, `ARP-03-D04`, …)

## Use cases

| # | Use case | Actor | Tester file | Developer file |
|---|---|---|---|---|
| 01 | [Browse the restaurant directory](./01-browse-directory.md) | Super admin | [tester](./test-cases/01-browse-directory.tester.md) | [developer](./test-cases/01-browse-directory.developer.md) |
| 02 | [Open a restaurant's profile](./02-open-restaurant-profile.md) | Super admin | [tester](./test-cases/02-open-restaurant-profile.tester.md) | [developer](./test-cases/02-open-restaurant-profile.developer.md) |
| 03 | [View a report](./03-view-a-report.md) | Super admin | [tester](./test-cases/03-view-a-report.tester.md) | [developer](./test-cases/03-view-a-report.developer.md) |
| 04 | [Download a report](./04-download-a-report.md) | Super admin | [tester](./test-cases/04-download-a-report.tester.md) | [developer](./test-cases/04-download-a-report.developer.md) |
| 05 | [Watch live orders](./05-watch-live-orders.md) | Super admin | [tester](./test-cases/05-watch-live-orders.tester.md) | [developer](./test-cases/05-watch-live-orders.developer.md) |
| 06 | [Browse order history](./06-browse-order-history.md) | Super admin | [tester](./test-cases/06-browse-order-history.tester.md) | [developer](./test-cases/06-browse-order-history.developer.md) |
| 07 | [Use the Menu, Tables & Zones and Users tabs](./07-use-setup-tabs.md) | Super admin | [tester](./test-cases/07-use-setup-tabs.tester.md) | [developer](./test-cases/07-use-setup-tabs.developer.md) |
| 08 | [Edit settings](./08-edit-settings.md) | Super admin | [tester](./test-cases/08-edit-settings.tester.md) | [developer](./test-cases/08-edit-settings.developer.md) |

## Key concepts

See the [glossary](../../project-overview.md#glossary) and ADM's [key concepts](../admin-panel/README.md#key-concepts) (super admin, panel day, Paid). Terms specific to this feature:

- **Profile:** the page `/admin/restaurants/{restaurantId}` and its tabs. It replaces the per-restaurant sidebar pages.
- **Range:** the date filter shared by the Reports tab and Order History → History. It is one of `Today`, `Yesterday`, `7 days`, `15 days`, `30 days` or `Custom` (from – to). The range is carried in the URL as `?range=` or `?from=&to=` and is kept across tabs, reports, reloads and shared links. Days are IST calendar days. `7 days` means today and the 6 days before it, and `15 days` and `30 days` work the same way, as in RPT and ADM.
- **Counted order:** a paid order whose payment falls in the range (ARP-D5; how this sits against RPT is ARP-Q7). Unpaid running orders are never counted. They appear only in Live Orders.
- **Live order:** a running order that is not paid yet (`orderStatus` 0 or 1; see ARP-Q11).
- **Channel:** Dine In, Takeaway, Delivery and Room Service, read from the order's `order_channels` row. A channel shows if the restaurant has it enabled **or** has orders on it in the range.
- **Stale order:** a live order that has been open for more than 12 hours.
- **Shared report endpoint:** one server-side source per report. The owner's app and the panel both read it, the panel passing a restaurant ID (ARP-D4, ARP-Q1).

## Documents

- [data-model.md](./data-model.md): tables read, the counting rules and the one new table
- [api-contract.md](./api-contract.md): panel routes, query parameters, redirects and responses
- [ui-ux.md](./ui-ux.md): layout, texts, states and design tokens
- [test-cases/README.md](./test-cases/README.md): fixtures, coverage matrix and the endpoint checklist
- [developer-guide.html](./developer-guide.html): a plain-language overview
- Implementation: `laravel-pos-api/api/specs/admin-restaurant-profile/` (plan, tasks and test results; this folder is created with the first plan)

## Depends on

- **[ADM](../admin-panel/README.md):** sign-in, the session guard `auth:admin`, the language switch and the panel layout. ARP replaces ADM's Overview, Order History and Item History pages, the sidebar and the restaurant list's details row (see [Replaces](#replaces)).
- **[RPT](../reports/README.md):** the owner's reports. ARP reads the same figures (ARP-D4). RPT's endpoints are app-only today (Sanctum, `role:owner`).
- **[ONB](../onboarding/03-approve-or-reject.md):** Accept and Reject, unchanged, now also on the profile's pending banner.
- **[ORD](../orders/README.md) and [BILL](../billing/README.md):** orders, lines, totals, tax, discount, rounding and payments. BILL's open `payments.amount` column limits the split-payment figures (ARP-Q2).
- **[RST](../restaurant-settings/03-edit-in-panel.md), [STAFF](../staff/04-edit-users-in-panel.md), [TBL](../tables/03-zones-tables-in-panel.md), [MENU](../menu/03-menu-in-panel.md):** the panel forms that move under the Settings, Users, Tables & Zones and Menu tabs. Their behaviour is specified there.

## Replaces

| Today (ADM and other features) | New place in ARP | Old URL |
|---|---|---|
| Overview ([ADM-03](../admin-panel/03-view-restaurant-overview.md)) | Reports → Sales Summary | `/admin/analytics/{id}` → redirect |
| Item History ([ADM-04](../admin-panel/04-see-orders-and-items.md)) | Reports → Item-wise Sales Report | `/admin/items/{id}` → redirect |
| Order History ([ADM-04](../admin-panel/04-see-orders-and-items.md)) | Order History tab | `/admin/orders/{id}` → redirect |
| Category / Item Management ([MENU-03](../menu/03-menu-in-panel.md)) | Menu tab | `/admin/categories-management/{id}`, `/admin/items-management/{id}` → redirect |
| Zone / Table Management ([TBL-03](../tables/03-zones-tables-in-panel.md)) | Tables & Zones tab | `/admin/zones-management/{id}`, `/admin/table-management/{id}` → redirect |
| User Management ([STAFF-04](../staff/04-edit-users-in-panel.md)) | Users tab | `/admin/user-management/{id}` → redirect |
| Restaurant Settings ([RST-03](../restaurant-settings/03-edit-in-panel.md)) | Settings tab and the profile header | `/admin/restaurant-management/{id}` → redirect |
| `Export Report` in the header (dead, ADM-D3) | `Download` on each report and on Order History → History | — |
| The details row on the restaurant list (`View Analytics`) | The profile header | — |

The old pages' specs stay valid until ARP is built. When it ships, the ADM, MENU, TBL, STAFF and RST panel use cases are updated in the same change to point here.

## Decisions

Design decisions were confirmed on 2026-12-08 in the design document. Status **To build** means designed and not built yet, and is used by this feature only (see Status above). When the code is built, each decision becomes *Fixed in code YYYY-MM-DD* (built).

| ID | Status | Short |
|---|---|---|
| ARP-D1 | To build (2026-12-08) | One profile page per restaurant, with six tabs; the per-restaurant sidebar is removed |
| ARP-D2 | To build (2026-12-08) | Range: Today / Yesterday / 7 / 15 / 30 days / Custom, kept in the URL across tabs and reports |
| ARP-D3 | To build (2026-12-08) | All channels the restaurant has enabled or used |
| ARP-D4 | To build (2026-12-08) | One source: every figure comes from the shared report endpoints; no page runs its own query |
| ARP-D5 | To build (2026-12-08) | Counted orders = paid orders whose payment falls in the range; unpaid orders appear only in Live Orders |
| ARP-D6 | To build (2026-12-08) | Order identity: the date always beside the order number; search also matches the order ID |
| ARP-D7 | To build (2026-12-08) | The date filter and Download only on Reports and Order History → History |
| ARP-D8 | To build (2026-12-08) | Number format `₹1,23,456.00` everywhere; counts without decimals |
| ARP-D9 | To build (2026-12-08) | Live Orders and every order detail panel are view only |
| ARP-D10 | To build (2026-12-08) | Downloads are logged with admin, restaurant, report and range |
| ARP-D11 | To build (2026-12-08) | Product: every restaurant is on WhizEats Lite; a read-only label |
| ARP-D12 | To build (2026-12-08) | Design tokens: a darker top bar, `primary-strong` `#C2410C` for white-text fills, darker chip text |
| ARP-D13 | **Fixed in code 2026-12-10** (new 2026-12-10) | CGST and SGST are equal everywhere in the panel; for an odd number of paise they differed by a paisa | 06-D03 (CGST = SGST) |
| ARP-D14 | **Fixed in code 2026-12-11** (new 2026-12-11; restyled 2026-12-11) | The top bar's `Super Admin` badge is replaced by a restaurant dropdown; the brand is `WhizEats Lite Admin` | 03-D07 |
| ARP-D16 | **Fixed in code 2026-12-11** (new 2026-12-11) | The sign-in page uses the brand colours and the name `WhizEats Lite Admin` | 03-D09 |
| ARP-D15 | **Fixed in code 2026-12-11** (new 2026-12-11) | In the Day-wise Sales Report each date opens Item-wise Sales for that day | 03-D08 |
| ARP-D17 | **Fixed in code 2026-12-11** (new 2026-12-11) | The Reports tab gets three reports: KOT, Zone/Table Wise and Cash (CSV downloads) | 03 |
| ARP-D18 | **Fixed in code 2026-12-14** (new 2026-12-14) | Sales Summary has a `Download CSV` button like the other reports | 03-D12 |
| ARP-D19 | **Fixed in code 2026-12-14** (new 2026-12-14) | The directory's Status column is an on / off switch with a confirmation popup | 01-D10 to D13 |
| ARP-D20 | **Fixed in code 2026-12-15** (new 2026-12-15) | Report downloads are built in the background, in the server's `admin` folder, and taken from a Downloads page | 04 |
| ARP-D25 | **Fixed in code 2026-12-16** (new 2026-12-16) | Admin reports show percentages with two decimals; Category-wise Sales has no Items sold column; KOT report has channel chips; Order History has channel and payment filters | 03, 06 |
| ARP-D24 | **Fixed in code 2026-12-16** (new 2026-12-16) | The Settings tab has one form and one fixed Save button, saved by one combined endpoint; it also edits the rest of `restaurant_configs` | 08 |
| ARP-D22 | **Fixed in code 2026-12-15** (new 2026-12-15) | A daily cleanup deletes report files and their rows after 7 days | 04 |
| ARP-D21 | **Fixed in code 2026-12-15** (new 2026-12-15) | The owner app requests the same reports; files are built in the restaurant's own folder | 04 |

- **ARP-D1: To build (2026-12-08).** The panel has two levels: the Restaurant Directory (`/admin`) and one profile per restaurant (`/admin/restaurants/{id}`).
  - Clicking a directory row opens the profile on its Reports tab.
  - The profile header is on every tab. The tab bar (Reports, Order History, Menu, Tables & Zones, Users, Settings) sticks to the top while scrolling.
  - The old pages redirect to their new place, as in the [Replaces](#replaces) table.
  - The page title is always the restaurant's name, and the active tab names the section. This fixes the wrong titles (`Dashboard Overview`, `Category Overview`, accepted today as ADM-D3).
- **ARP-D2: To build (2026-12-08).** Date filter chips: `Today` (the default), `Yesterday`, `7 days`, `15 days`, `30 days`, `Custom`.
  - `Custom` opens a two-month date-range picker. A single day is picked by clicking the same date twice.
  - The range is in the URL (`?range=30d`, or `?from=2026-11-01&to=2026-11-04` for Custom). It is kept when switching reports and tabs, and when reloading or sharing a link.
  - Days are IST (Asia/Kolkata), whatever the browser's time zone.
  - This fixes today's reset to `Today` on every page change.
- **ARP-D3: To build (2026-12-08).** A report shows every channel the restaurant has enabled in `restaurant_configs` **or** has counted orders on in the range: Dine In, Takeaway, Delivery and Room Service. A channel switched off later still shows for ranges that have orders on it. An order counts under the channel saved on it. Channel colours: Dine In `#F8A94C`, Takeaway `#0F172A`, Delivery `#2563EB`, Room Service `#A855F7`.
- **ARP-D4: To build (2026-12-08).** All 9 reports, the header's *At a glance* figures and the Live Orders summary read the **shared report endpoints**, passing the restaurant ID and the range. No panel page runs its own query. An admin and the owner looking at the same range therefore see the same numbers. This fixes issues 1 and 2 of the design: 62 vs 64 orders, and item figures that differ between Overview and Item History. How the endpoints are shared is ARP-Q1.
- **ARP-D5: To build (2026-12-08).** A counted order is a paid order whose payment falls in the range.
  - Unpaid, running and cancelled orders are left out of every report and every count.
  - Running orders show in Live Orders, and cancelled orders in History under `Cancelled` (ARP-Q11).
  - ₹0 paid orders count as orders, add ₹0 to revenue and add their items to Items Sold (ARP-Q3).
  - All Lite data rules apply unchanged: Gross sales, Discount, Taxable value, CGST / SGST, Rounding, Total Revenue, Avg Order Value, tax-rate history, split payments, Table Turnover for Dine In only, and item revenue before the order discount.
  - Conflicts with today's RPT: ARP-Q7 (payment time vs `created_at`) and ARP-Q8 (which revenue).
- **ARP-D6: To build (2026-12-08).** Order numbers restart every day (ALQGMO/2 exists on 2 Dec and on 3 Dec). Every list therefore shows the date beside the number (`ALQGMO/2 · 3 Dec`), and search matches the order ID as well as the number. The order ID moves into the detail panel.
- **ARP-D7: To build (2026-12-08).** The date filter and Download show only on the Reports tab and on Order History → History. Live Orders, Menu, Tables & Zones, Users and Settings have neither. Language and Logout stay in the top bar on every page. This replaces the dead header `Export Report` and the period dropdown on every page.
- **ARP-D8: To build (2026-12-08).** Money is shown with `₹`, Indian digit grouping and two decimals (`₹1,23,456.00`). Counts have no decimals. Numbers in tables are right-aligned, with tabular digits. CSVs carry plain numbers, with no `₹` and no commas. This fixes today's mix of `₹39,887.00` and `₹ 1003.00`.
- **ARP-D9: To build (2026-12-08).** Live Orders and the order detail panels have no button that changes an order: no Collect Payment, edit, cancel, discount or print. The live detail panel says so in a fixed text ([ui-ux.md §7](./ui-ux.md#7-order-history-tab)).
- **ARP-D10: To build (2026-12-08).** Every report or history download is logged with the super admin, restaurant, report, format and range ([data-model.md](./data-model.md#new-table-admin_report_downloads), ARP-Q13). Viewing reports writes nothing. *Changed by ARP-D20 (2026-12-15): the table is now also the request queue, and there is one row per **request**, not per finished file.*
- **ARP-D11: To build (2026-12-08).** Every restaurant is on WhizEats Lite. A `WhizEats Lite` label shows on the profile header and in Settings → Configuration, read-only. There is no product column, product filter or product column in the database (ARP-Q9 covers the screens that disagree).
- **ARP-D12: To build (2026-12-08).**
  - The admin panel reuses the Lite Reports design system, sized for desktop (see [ui-ux.md §13](./ui-ux.md#13-design-tokens-and-layout)).
  - Filled controls with white text use a new token, `primary-strong` `#C2410C` (5.2:1). Lite's `primary` `#F8A94C` gives white text only 2:1, so it stays only for fills without text.
  - The top bar becomes a `#C2410C` → `#9A3412` gradient.
  - Chip text is darkened: success `#15803D`, amber `#B45309`.
  - The design says the same token change applies to the WhizEats Lite Reports Spec. That is outside this folder (ARP-Q1).

**Inherited:** ADM-D1 (accounts, sessions and roles of super admins: unchanged); ONB-D2 (approve / reject rules); BILL-D1 / BILL-D3 schema parts (open: the `payments.amount` column, needed for split figures, ARP-Q2); RPT-D3 app part (CSV quoting, fixed in the app 2026-12-09 — ARP's CSVs follow the same rule, [api-contract.md → Downloads](./api-contract.md#downloads)).

## Cross-cutting open questions

Status **Open — needs answer** (2026-12-08). Questions 1–6 come from the design's *Open items*; 7–14 were found while checking the design against the code on 2026-12-08.

- **ARP-D13: Fixed in code 2026-12-10 (not committed yet; new 2026-12-10).** In the admin panel the CGST and SGST figures are always **equal**: each is the GST rounded to 2 places and halved, `round(GST ÷ 2, 2)`.
  - *Was:* CGST = `round(GST ÷ 2, 2)` and SGST = GST − CGST, so an odd number of paise gave unequal halves (GST ₹5.01 → CGST ₹2.51, SGST ₹2.50).
  - *Now* (panel only): the order detail panel, the Sales Summary and Tax reports (including the by-rate table), the day-wise sales table and the tax and day-wise CSVs / downloads show the same figure in both columns (GST ₹5.01 → ₹2.51 and ₹2.51).
  - *Side effect:* CGST + SGST can be a paisa more than Total GST, which stays the exact sum of the orders' tax.
  - *At the source (2026-12-11):* new bills now save GST as two equal halves (BILL-D5), so for them CGST + SGST equals Total GST exactly; the equal split above still covers older orders.
  - *Same in the app:* the Lite reports ([LRP](../lite-reports/README.md)) use the same equal split since 2026-12-10, because both read one report builder.
- **ARP-D14: Fixed in code 2026-12-11 (not committed yet; new 2026-12-11, asked by the product owner).** The `Super Admin` badge in the top bar is gone. In its place a **restaurant dropdown** lists `All restaurants` and every onboarded restaurant by name (A–Z).
  - *On a restaurant's page* the open restaurant is selected. Picking another one opens **the same page for that restaurant**: the same tab and report, with the same date range and filters in the URL (the page number is dropped). Every figure is read by the restaurant in the URL, so the reports, statistics, orders, menu, tables and users all change to the picked restaurant.
  - *On the directory* `All restaurants` is selected; picking a restaurant opens its Reports tab (Sales Summary).
  - `All restaurants` returns to the directory (`/admin`).
  - The dropdown shows on every signed-in panel page, to the left of the language menu and `Logout`.
  - *Restyled 2026-12-11:* the closed dropdown is a wide pill (340 px) with a store icon, the small label `Restaurant` and the name. It opens a card (460 px) with a search box (`Search restaurant or address`, filters as you type), an `All restaurants` row, then one row per restaurant: a round initial, the **name** in bold and below it the **address** with a pin icon (one line, cut with an ellipsis; `No address` when empty); the open restaurant is highlighted with a check mark. It closes on a click outside or `Esc`.
  - The logo text in the top bar is now `WhizEats Lite Admin` (it was `WizardComm`).
  - Not built: a combined, all-restaurants dashboard; the figures always belong to one restaurant. The list loads every onboarded restaurant; the search box makes a long list usable.
- **ARP-D15: Fixed in code 2026-12-11 (not committed yet; new 2026-12-11, asked by the product owner).** In the **Day-wise Sales Report** each date is a link (orange, underlined on hover). Clicking it opens the **Item-wise Sales Report** of the same restaurant for that single day: `/admin/restaurants/<id>/reports/item-wise-sales?from=<day>&to=<day>`, a Custom range of one day, so the range chips, the items list, search and paging all work as usual. The `Total` row is not a link.
- **ARP-D16: Fixed in code 2026-12-11 (not committed yet; new 2026-12-11, asked by the product owner).** The sign-in page (`/`) changes from the dark indigo look to the panel's brand colours: a light orange background, the logo tile and the `Sign In` button in `#C2410C` (hover `#9A3412`), focus rings and links in the same orange. The heading and the browser title are `WhizEats Lite Admin` (they were `Admin Panel` and `Admin Login`). Fields, messages and behaviour are unchanged.
- **ARP-D17: Fixed in code 2026-12-11 (not committed yet; new 2026-12-11, asked by the product owner).** The Reports tab goes from 9 to 12 reports, with no other change to the look: **Cash Report** and **Zone/Table Wise Report** in `PAYMENTS AND CHANNELS`, **KOT Report** in a new `KITCHEN` section; each has a CSV download (`cash_report`, `zone_table_report`, `kot_report`). The KOT report lists every KOT of the range, paid or not (an `Open` tag when the order isn't paid), 50 to a page, and a click on a row opens the ticket (no `Status` column and no `Print` button: removed 2026-12-11, also from the CSV). Figures come from the same service as the app (LRP-D19). The Sales Summary also gets the `Cash box` card (Cash received, Change given, Net cash, with a `Cash Report ›` link) right after Revenue Breakdown; its net cash equals Cash in Revenue Breakdown. Not built from the design: the regrouped six-section list, PDF downloads (including the Sales Summary PDF), the per-row KOT download, the status pills and the Print button.
- **ARP-D18: Fixed in code 2026-12-14 (not committed yet; new 2026-12-14, asked by the product owner).** **Sales Summary** has the same `Download CSV` button as the other reports (file key `sales_summary_report`, download logged). Columns `Section`, `Item`, `Count`, `Amount`: the summary cards, Revenue Breakdown, Cash box, Tax and Discount, Order Channels, Top Selling and the trend by day. No PDF for now (the design's Sales Summary PDF is not built).
- **ARP-D19: Fixed in code 2026-12-14 (not committed yet; new 2026-12-14, asked by the product owner).** In the **Restaurant Directory** the `Status` chip is replaced by an **on / off switch** with the label `Active` / `Inactive`. A click does not save at once: a popup asks `Turn off <name>?` or `Turn on <name>?`, and only its confirm button saves (`restaurants.status`). The page reloads with the message `<name> is now Inactive.` or `<name> is now Active.`, keeping the filter, search and page. An inactive restaurant's owner and staff are refused by the app with `Your restaurant is inactive.` (X-D2, unchanged). Approval is not changed, and the switch is shown for pending and rejected restaurants too. Who switched a restaurant, and when, is not recorded (only `updated_at`).
- **ARP-D20: Fixed in code 2026-12-15 (not committed yet; new 2026-12-15, asked by the product owner).** A report download no longer streams a file to the browser. `Download CSV` only **saves a request** (`admin_report_downloads`, status `queued`) and shows the toast `Report requested. Find it in Downloads.`. A background command, `php artisan reports:process`, builds the file on the server in the private `admin` folder (`storage/app/private/reports/admin/<id>_<file name>`) and moves it into place only when complete. The admin takes it from the new **Downloads** page (`/admin/downloads`, link in the top bar): a table of the signed-in admin's **own** requests across all restaurants, with a status chip, a **progress bar** (the server's file-creation progress: Order History moves in steps because it is read 1,000 orders at a time; the other reports jump from 0 to 100 %) and a **download icon** once ready. A ready file is kept **7 days** and then shows `Expired`; `Failed` and `Expired` rows have `Try again`. The same waiting request is not saved twice. The file name is unchanged. The CSV content is unchanged. The server needs one cron entry (`* * * * * php artisan schedule:run`); the scheduler runs `reports:process` every 5 seconds. The cleanup is ARP-D22; the owner side is ARP-D21 (the app's `My Downloads` screen is the app developer's). **Not built:** a limit on the admin panel's range (the owner API has 366 days).
- **ARP-D21: Fixed in code 2026-12-15 (not committed yet; new 2026-12-15, asked by the product owner).** The owner app gets background downloads on the same table and builder as ARP-D20. `POST /api/reports/downloads/request` (owner only; body `report` = a panel report slug such as `tax`, `from`, `to` as IST dates not in the future, at most 366 days, `group` for `sales-trend`) saves a `queued` row with `userId` set and `superAdminId` NULL, for the token's restaurant. `reports:process` builds the file in `reports/<restaurantId as 32 hex>/<id>_<file name>`. `POST /api/reports/downloads` lists the owner's own requests (25 a page, with `status`, `progress`, `expiresAt`, and `pending` for polling); `GET /api/reports/downloads/{id}/file` returns the owner's own ready, unexpired file, else 404. Waiters and chefs are refused (403). Order History is not offered to owners. The app screen (`My Downloads`) is the app developer's: **built in the app 2026-12-15** ([LRP-D20](../lite-reports/README.md#decisions)). The cleanup of old files is ARP-D22.
- **ARP-D22: Fixed in code 2026-12-15 (not committed yet; new 2026-12-15, asked by the product owner).** `php artisan reports:cleanup` runs daily at 5:00 AM IST through the same `schedule:run` cron. It deletes the file of every `ready` request whose `expiresAt` is past (admin and owner) **and its row** from `admin_report_downloads`: the table is a request queue, not a permanent log, so ARP-D10's "log of every download" holds for 7 days only. It also deletes `failed` rows not changed for 7 days and rows left `expired` by an earlier version; `queued` and `processing` rows are never deleted. Unfinished `.part` files older than one day are deleted. If a file cannot be deleted, its row stays and the next run tries again. Between `expiresAt` and the next cleanup the row shows `Expired` with `Try again`; after the cleanup it is gone, and the user asks for the report again.
- **ARP-D25: Fixed in code 2026-12-16 (not committed yet; new 2026-12-16, asked by the product owner).** (1) Every percentage in the admin reports (shares, discount %, tax rate, % of gross sales, and the same columns in the CSVs) shows two decimals (`25.00%`, `5.00%`); counts and quantities stay whole. (2) The Category-wise Sales Report and its CSV lose the `Items sold` column; the CSV lists each category's items (`Category, Item, Qty sold, Revenue, % of revenue`), then a `<category> (category total)` line, and a `Total` line at the end, like the Zone/Table CSV (2026-12-17). (3) The KOT report gets channel chips (`All` plus each channel that has a KOT, with counts of the whole period) that filter the cards, the list and the CSV (`channel` query). (4) Order History gets a `Channel` and a `Payment` (Cash / UPI / Split) dropdown that work with the status control and the search and are kept by the paging and the download (`channel`, `payment`). No "No payment" choice: a ₹0 bill shows under All only.
- **ARP-D24: Fixed in code 2026-12-16 (not committed yet; new 2026-12-16, asked by the product owner).** The Settings tab's three cards, each with its own save button, become **one form with one `Save` button** fixed at the bottom of the screen. `POST /admin/restaurant/settings` saves `restaurants` (name, contact, **email**, owner, address, GST, FSSAI) and `restaurant_configs` in **one transaction**: any invalid field → nothing is saved. The Configuration card now has eight switches (the old four plus Take Away, Group items in a KOT, Show KOT in bill, Discount) and shows `Restaurant code` and `QR` read-only; a new `Billing and KOT` card edits Tax %, Service charge %, Invoice prefix and KOT display name. Delivery, Room Service and **Take Away** also turn their order channel on or off (RST-D5). An empty Tax % or Service charge % is saved as not set. Email is editable (empty or a valid address; it is where the owner's PIN reset and the approval mail go). Not editable: logo, company address, alternate mobile (`restaurants`), `restaurantCode` and `qr`. The older `POST /admin/restaurant/update` and `/config/update` stay. The `Turn off` confirmation now asks when the switch is moved and the save happens with `Save`. Changes ARP-Q10's "each card sends only its own fields".
- **ARP-Q1: Shared report endpoints.** The design asks for "shared report endpoints that take a restaurant ID, so admin and Lite read one source". Today RPT has six app endpoints (`auth:sanctum`, `restaurant.tenant`, `role:owner`; restaurant from the token). They cover parts of Sales Summary, Sales Trend and Item-wise Sales only. Payment Mode, Order Channel (with revenue), Day-wise Sales, Category-wise Sales, Tax and Discount have no endpoint. *Proposed:* a report service per report in `app/Services/Report/` that takes `restaurantId` and the range. The app endpoints pass the token's restaurant, and the panel routes pass the URL's restaurant. The 9 reports' figures come from the Lite Reports Spec (4 Nov 2026), specified since 2026-12-08 as [LRP](../lite-reports/README.md), which proposes the endpoints (LRP-Q6). Also needed: whether the Lite Reports Spec's token change (ARP-D12) is tracked anywhere. **Open — needs answer.**
- **ARP-Q2: Does every order save tax, discount, rounding and the payment split?** *Found 2026-12-08:* `orders` stores `subTotal`, `taxPercent`, `taxAmount` (one GST figure; CGST and SGST would be half each), `discountAmount` / `discountPercent`, `roundOff` and `grandTotal`, and BILL computes them on the server since 2026-12-04. `order_items` stores `taxPercent` and `taxAmount` per line. The split: each payment leg is a `payments` row (`paymentType` `CASH` / `UPI`) with `receivedAmount` and `changeAmount`, but the leg's `amount` column is still missing (BILL-D1 schema part). Remaining question: is the CASH / UPI part of a split order derivable without that column, or does BILL's schema part have to land first? **Open — needs answer.**
- **ARP-Q3: ₹0 paid orders.** Should a paid ₹0 bill be allowed, and if so, is it a complimentary order? Today such orders count (ARP-D5), and History tags them `₹0 bill`. Wooddy's examples are test data: ALQGMO/8 on 2 Dec, ALQGMO/6 on 20 Nov, and a ₹1.00 order, ALQGMO/8 on 20 Nov. **Open — needs answer.**
- **ARP-Q4: Business day past midnight.** This is inherited from the Lite spec. Days are IST calendar days today. A restaurant open past midnight puts late orders on the next day; Wooddy has a ₹15,356.00 Takeaway order paid at 5:02 AM on 21 Nov (ALQGMO/25, test data). Is a business-day cut-off needed, and is it configurable per restaurant? **Open — needs answer.**
- **ARP-Q5: "On WhizEats since".** The design says "the date of the first order, or the registration date where saved". *Found 2026-12-08:* `restaurants.created_at` exists and is filled when the restaurant registers. The directory sorts by it today. It can be `NULL` on old rows. Which comes first: registration date (`created_at`), with the first order's date when that is `NULL`? **Open — needs answer.**
- **ARP-Q6: Edit or view only.** Should admins keep editing Menu, Tables & Zones, Users and Settings, as today, or only view them? Until answered, the spec keeps today's editing (07, 08). **Open — needs answer.**
- **ARP-Q7: Which time puts an order in a range.** The design counts "paid orders whose payment falls in the range". RPT and ADM today filter on the order's `created_at` (IST days). An order opened at 23:50 and paid at 00:10 lands on different days under the two rules. The tables have no paid-at column on `orders`. The payment time would be the `created_at` of the completing `payments` row. Under ARP-D4 the owner's app must change too. Confirm payment time, and define the payment time of a split order as its last completed leg? *Resolved 2026-12-09 (with LRP-Q1):* the order's creation day stays; the payment-time rule is not adopted.
- **ARP-Q8: Which revenue.** RPT's `total_revenue` is the money collected: Σ(`receivedAmount` − `changeAmount`) of completed payments. ADM's Overview, and the design's reference figure ₹39,887.00, use Σ `grandTotal`. These differ when an order was paid for less than its total (data stored before BILL-D1). Which one is Total Revenue in all 9 reports? *Resolved 2026-12-09 (with LRP-Q2):* Total Revenue is the bill total, Σ `grandTotal`. Cash and UPI stay the money collected. The shared report service and the panel's header figure were changed the same day.
- **ARP-Q9: Screens that disagree with the decisions.**
  - The decisions table says "the directory has no product column or filter". Screen 1's caption says "Product column", and the row-behaviour text makes `Name, Product and Last order` sortable. *Proposed:* no Product column; sortable Name and Last order.
  - The profile header's "Product badge" is the `WhizEats Lite` label (ARP-D11).

  **Open — needs answer.**
- **ARP-Q10: Forms that the design says move "as they are" but differ from today's code.**
  - **Users:** `+ Add User` does nothing today (STAFF-04). The design's role chips list Owner, Manager, Cashier, Waiter and Chef, but the roles are `owner`, `waiter` and `chef`. Today the role is free text in the edit dialog.
  - **Menu and Tables:** the screens show a Delete icon on every row. Today's panel has no delete action for categories, items, zones or tables. Items have a Category filter and search, and each category row shows an item count. These are new.
  - **Settings:** the design has three cards with their own Save. Today's panel has two forms (details with GST / FSSAI, and configuration). Today's Configuration also has `Tax %`, `Service Charge %` and `Invoice Prefix`, which the design's card drops. The `restaurant_configs.enableTakeAway` switch is not on either.
  - **Validation:** GST checked as 15 characters and FSSAI as 14 digits is new (RST-03 has none).

  Which of these are built with ARP? *Until answered:* the spec includes the new list features (item counts, filter, search, zone grouping, owner pinned) and the new GST / FSSAI checks, and leaves out Delete, Add User and new roles. **Open — needs answer.**
- **ARP-Q11: Cancelled orders.** History filters `All`, `Paid` and `Cancelled`, and Live Orders says "a cancelled order leaves the list". *Found 2026-12-08:* `orders.orderStatus` has 0 (in progress), 1 (bill generated) and 2 (paid). No feature can cancel an order, and no status means cancelled. Is cancelling an order part of this work, or does `Cancelled` stay empty until an ORD / BILL feature adds it? Also, does Live Orders include `orderStatus` 1 (bill generated, unpaid)? *Proposed:* yes. **Open — needs answer.**
- **ARP-Q12: Range and input rules not in the design.**
  - **Proposed for the range:**
    - an unknown `range` value means Today, as the panel's `filter` does today;
    - a Custom range with an unreadable date, `from` > `to`, or `to` after today (IST) also falls back to Today;
    - there is no limit on the length of a Custom range.
  - **Proposed for unknown values:**
    - an unknown report slug gives 404;
    - an unknown, non-hex or not-onboarded restaurant ID gives the panel's 404 page (today: a page of zeros, ADM-D3);
    - an order ID of another restaurant in the detail URL gives 404.

  - **Proposed for downloads:**
    - a `format` the report doesn't offer gives 404;
    - a direct download of an empty range returns a header-only CSV, or a PDF with the empty-state text;
    - letters of non-Latin scripts are kept in the file name.
  - **Texts the design doesn't give:**
    - the copy toast (*proposed:* `Copied`);
    - the save toast on Settings (*proposed:* `Saved`);
    - the message when the owner's `status` is set to 0 through `POST /admin/user/update` (no proposal).

  **Open — needs answer.**
- **ARP-Q13: Where downloads are logged.** *Proposed:* a new table `admin_report_downloads` ([data-model.md](./data-model.md#new-table-admin_report_downloads)). The alternative is the Laravel log, which can't be queried. Retention? **Open — needs answer.**
- **ARP-Q14: Languages.** The panel supports en, es, de and bn (ADM-05). The design gives English texts only. Are all new texts translated into es, de and bn at build time (to be reviewed by a native speaker, as for ADM-D2), or English only at first? **Open — needs answer.**

## Feature-wide out of scope

- Cross-restaurant analytics (platform totals, comparing restaurants), billing and subscription, and signing in as the owner. Excluded by the design.
- The owner-facing apps; the approve / reject flow itself ([ONB-03](../onboarding/03-approve-or-reject.md)); the forms of Menu, Tables, Users and Settings beyond what 07 and 08 list.
- Super-admin accounts and roles (ADM-D1).
- The full contents of the 9 reports (Lite Reports Spec, ARP-Q1).
