# 12 — Reports (Lite reports): tester UI test cases

**Screens:** Reports list, the 9 report pages, Download as and order-detail sheets. · **Spec:** [12-Owner-Dashboard-Reports](../../Frontend-Specifications/12-Owner-Dashboard-Reports/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **53 cases**

> Copied from `features/*/test-cases/` at spec commit `2c834ed`, re-synced 2026-12-09 for the HIST-D2 and RPT-D3 app fixes and HIST-D5 (server and app); since 2026-12-09 this folder holds the Lite reports (LRP) cases, which replaced the Owner Dashboard (RPT) (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## LRP-01 — Open the Reports list

Use case: [01-open-reports-list.md](../../features/lite-reports/01-open-reports-list.md) · Source of these rows: [01-open-reports-list.tester.md](../../features/lite-reports/test-cases/01-open-reports-list.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-open-reports-list.md](../../features/lite-reports/01-open-reports-list.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-01-T01 | LRP-01 | Reports (Lite reports) | AC1 | Phone | `Analytics` | Open the drawer, expand `Analytics`. | `Reports` and `Order History`; no `Dashboard`. | High |
| LRP-01-T02 | LRP-01 | Reports (Lite reports) | AC2 | Tablet | Fixtures in the shared setup | Look at the left rail. | `Orders` and `Reports`; no `Dashboard`. | High |
| LRP-01-T03 | LRP-01 | Reports (Lite reports) | AC3 | Phone | `Reports` | Open `Reports`. | Sections `SALES`, `PAYMENTS AND CHANNELS`, `MENU`, `TAX AND DISCOUNTS` with the 9 rows, names and descriptions of ui-ux §2, in order, each with a chevron. | High |
| LRP-01-T04 | LRP-01 | Reports (Lite reports) | AC4 | Phone | `Tax Report` | Tap `Tax Report`, then back. | The Tax Report opens full screen; back returns to the list. | High |
| LRP-01-T05 | LRP-01 | Reports (Lite reports) | AC5 | Tablet | `Tax Report` | Tap `Tax Report`. | It opens on the right; the list stays; the row has the soft orange fill and a bar on its left. | High |
| LRP-01-T06 | LRP-01 | Reports (Lite reports) | AC6 | Sign in as WTR-A, then as CHEF-A | Fixtures in the shared setup | Look through every menu. | No `Reports` entry. | High |
| LRP-01-T07 | LRP-01 | Reports (Lite reports) | Alt: first selection | Tablet | `Reports` | Open `Reports`. | Decided 2026-12-09 (LRP-Q8): Sales Summary is selected and shown. | Medium |
| LRP-01-T08 | LRP-01 | Reports (Lite reports) | AC7 (regression) | Tablet; DAY-A; the app's requests visible (API log or a proxy) | `Order Channel Report`, `30 days`, `Tax Report` | Open `Order Channel Report`, tap `30 days`. Then tap `Tax Report`. | Exactly one request after the tap: `POST /api/reports/tax` with the 30-day range (today and the 29 days before); none with `Today` first. The Tax Report shows `30 days` active. *(Until LRP-D21 the expected range was `Today`.)* | High |

## LRP-02 — Pick a date range (common report page)

Use case: [02-pick-a-date-range.md](../../features/lite-reports/02-pick-a-date-range.md) · Source of these rows: [02-pick-a-date-range.tester.md](../../features/lite-reports/test-cases/02-pick-a-date-range.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-pick-a-date-range.md](../../features/lite-reports/02-pick-a-date-range.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-02-T01 | LRP-02 | Reports (Lite reports) | AC1, AC2 | DAY-A | Fixtures in the shared setup | Open Sales Summary. | Chips `Today` (active), `7 days`, `15 days`, `30 days`, `Custom`; no `Yesterday`. Range line `8 Dec 2026 · 3 orders`. | High |
| LRP-02-T02 | LRP-02 | Reports (Lite reports) | AC3 | DAY-A | `7 days` | Tap `7 days`. | `Updating…` shows; range line `2 Dec – 8 Dec 2026 · 3 orders`. | High |
| LRP-02-T03 | LRP-02 | Reports (Lite reports) | AC4 | DAY-A and two paid orders on 7 Dec | `Custom` | `Custom`, pick 7 Dec as start and end, confirm. | Range line `7 Dec 2026 · 2 orders`; DAY-A's orders are not counted. | High |
| LRP-02-T04 | LRP-02 | Reports (Lite reports) | AC5 | DAY-A (has ORDER-LIVE) | `Today` | Read the range line on `Today`. | `3 orders`; the live order is not counted. | High |
| LRP-02-T05 | LRP-02 | Reports (Lite reports) | AC6 | No paid orders today | Fixtures in the shared setup | Open the Tax Report. | `No paid orders in this period` with today's date; the download button is faded and does nothing. | High |
| LRP-02-T06 | LRP-02 | Reports (Lite reports) | AC7 | DAY-A | `7 days`, `Retry` | Turn on airplane mode, tap `7 days`; turn it off, tap `Retry`. | `Couldn't load this report` with `Retry`; then the report loads. | High |
| LRP-02-T07 | LRP-02 | Reports (Lite reports) | AC8 | Paid orders totalling ₹1,23,456 today (by SQL) | Fixtures in the shared setup | Open Sales Summary. | `₹1,23,456.00`. | High |
| LRP-02-T08 | LRP-02 | Reports (Lite reports) | AC10 | DAY-A | Fixtures in the shared setup | Phone. Open Tax Report, tap `7 days`, go back, open Discount Report. | `7 days` is active on the Discount Report; the range line is `2 Dec – 8 Dec 2026 · …`, the same as on the Tax Report. | High |
| LRP-02-T09 | LRP-02 | Reports (Lite reports) | AC11 | DAY-A and two paid orders on 7 Dec | Fixtures in the shared setup | Open Day-wise, `Custom` 1–4 Nov, confirm. Go back, open Item-wise. | `Custom` is active; the range line reads `1 Nov – 4 Nov 2026 · …`. | High |
| LRP-02-T10 | LRP-02 | Reports (Lite reports) | AC12 | Tablet; the app's requests visible (API log or a proxy) | Fixtures in the shared setup | Tap `15 days` on one report; tap another report in the list. | One request for the new report with the 15-day `from` and `to`; none with `Today` first. | High |
| LRP-02-T11 | LRP-02 | Reports (Lite reports) | AC13 | DAY-A | Fixtures in the shared setup | Open Tax Report (kept `7 days`), tap `30 days`; open Sales Summary, then Payment Mode. | Both show `30 days` active, with the same range line. The open question LRP-Q12 (how long it is kept) is not tested. | High |
| LRP-02-T12 | LRP-02 | Reports (Lite reports) | AC14; **partly passing** (the three blue labelled rows pass; chart cues are T13) | DAY-A with a discount, a KOT and a cash payment | Fixtures in the shared setup | Open every report in turn. For each item in [ui-ux.md §3a](../../features/lite-reports/ui-ux.md#3a-tappable-items), look at it without tapping, then tap it. Then look at a KPI card and a plain table row. | Every listed item shows its cue and does what the table says: the Discount order row, the Cash payment row and the KOT title as a blue dotted-underlined label; the others as a chevron, turning chevron, link or button (charts excepted: T13). No pressed state is built (not tested). KPI cards, Zone/Table rows and plain rows show no cue and do nothing. KPI cards and plain rows show no cue and do nothing. | High |
| LRP-02-T13 | LRP-02 | Reports (Lite reports) | AC15; **Fails until LRP-D22 is fixed** | DAY-A | Fixtures in the shared setup | Open Sales Trend and the Order Channel Report; read under each chart. Tap a bar, a dot and a slice. | A one-line hint under each chart (texts per LRP-Q13); the tap gives the tooltip or highlight described. | High |

## LRP-03 — View the Sales Summary (End Day Report)

Use case: [03-sales-summary.md](../../features/lite-reports/03-sales-summary.md) · Source of these rows: [03-sales-summary.tester.md](../../features/lite-reports/test-cases/03-sales-summary.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-sales-summary.md](../../features/lite-reports/03-sales-summary.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-03-T01 | LRP-03 | Reports (Lite reports) | AC1, AC2 | DAY-A | `Today` | Open Sales Summary on `Today`. | KPI cards `₹1,928.00`, `3`, `₹642.67`, `0.5x` (`Dine In only`). Revenue Breakdown `Cash ₹1,350.00`, `UPI ₹578.00`, `Total collected ₹1,928.00`, `Includes 1 split-payment order`. | High |
| LRP-03-T02 | LRP-03 | Reports (Lite reports) | AC3, AC4 | DAY-A | Fixtures in the shared setup | Scroll to Order Channels and Tax and Discount. | Dine In 2 (66.67 %) in orange, Takeaway 1 (33.33 %) in dark navy, `Most popular Dine In`. `Gross sales ₹1,880.00`, `Discount −₹40.00`, `Taxable value ₹1,840.00`, `CGST ₹46.00`, `SGST ₹46.00`, `Rounding −₹4.00`, `Total Revenue ₹1,928.00`. | High |
| LRP-03-T03 | LRP-03 | Reports (Lite reports) | AC5 | DAY-A | Fixtures in the shared setup | Scroll to Top Selling. | `#1 Best seller` Paneer Tikka, 5 sold, ₹1,250.00; then Masala Dosa 3 (₹600.00), Lassi 1 (₹30.00). | High |
| LRP-03-T04 | LRP-03 | Reports (Lite reports) | AC6 (accepted LRP-D15) | DAY-A, `7 days` | `7 days`, `View report ›`, `Tax report ›`, `Discount report ›` | Tap each link: the `View report ›` links, `Tax report ›` and `Discount report ›`. | Payment Mode, Order Channel, Tax, Discount, Item-wise and Sales Trend open; each shows `7 days`' range. | High |
| LRP-03-T05 | LRP-03 | Reports (Lite reports) | AC7 | DAY-A | `Today` | Look at the trend cards on `Today`. | No toggle; each chart shows one value with today's date. | High |
| LRP-03-T06 | LRP-03 | Reports (Lite reports) | AC8 | CH-ALL | Fixtures in the shared setup | Look at Order Channels. | Four channels in four colours; counts add up to Total Orders. | High |
| LRP-03-T07 | LRP-03 | Reports (Lite reports) | Alt: no Dine In | NO-DINEIN | Fixtures in the shared setup | Look at the turnover card. | Decided 2026-12-09 (LRP-Q8): `—`. | Medium |
| LRP-03-T08 | LRP-03 | Reports (Lite reports) | AC9 | DAY-A | Fixtures in the shared setup | Open Sales Summary on `Today`. Look at the KPI cards and the Cash box card. Tap the Cash box link. | `Items Sold` showing `9 items sold` as the second line of the `Total Orders` card (LRP-D28, built 2026-12-17). A Cash box card with `Cash received`, `Change given`, `Net cash` and the number of cash payments, the same figures as the Cash Report for `Today`. The link opens the Cash Report on `Today`. | High |
| LRP-03-T09 | LRP-03 | Reports (Lite reports) | AC11 (LRP-D28, fixed in the app 2026-12-17) | DAY-A | Fixtures in the shared setup | Open Sales Summary on `Today`, on a phone and then on a tablet. Count the KPI cards. | Four KPI cards, with the five figures on screen: `₹1,928.00`, `3` with `9 items sold` under it (`Items Sold`), `₹642.67`, `0.5x` (`Dine In only`). Phone: two rows of two. Tablet: one row of four. Nothing is cut off. | High |

## LRP-04 — View the Sales Trend Report

Use case: [04-sales-trend.md](../../features/lite-reports/04-sales-trend.md) · Source of these rows: [04-sales-trend.tester.md](../../features/lite-reports/test-cases/04-sales-trend.tester.md)

**Shared setup (copied from the source file):**

> Use case: [04-sales-trend.md](../../features/lite-reports/04-sales-trend.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-04-T01 | LRP-04 | Reports (Lite reports) | AC1 | DAY-A | `7 days` | Open Sales Trend, tap `7 days`. | `Daily` active; `Monthly` faded and not tappable. `Weekly` is also faded (it needs 8 days; LRP-Q7, decided 2026-12-09). | High |
| LRP-04-T02 | LRP-04 | Reports (Lite reports) | AC2 | DAY-A | `15 days` | Tap `15 days`. | `Monthly` faded; `Weekly` tappable. | High |
| LRP-04-T03 | LRP-04 | Reports (Lite reports) | AC3 | DAY-A | `Today` | `Today`. | No toggle; both charts show one centred value (`₹1,928.00`, `3`) with `8 Dec 2026` under it, no axes. | High |
| LRP-04-T04 | LRP-04 | Reports (Lite reports) | AC4 | Paid orders on 31 Oct, 5 Nov and 12 Nov 2026 | `Weekly` | Custom 31 Oct – 14 Nov, `Weekly`. | Periods `31 Oct–1 Nov`, `2–8 Nov`, `9–14 Nov`, one order each. | High |
| LRP-04-T05 | LRP-04 | Reports (Lite reports) | AC5, AC8 | DAY-A, `7 days`, `Daily` | `7 days`, `Daily` | Read the table. | 7 rows `Wed 2` … `Tue 8`; Orders sum to 3 and Revenue to ₹1,928.00, matching the totals above the charts; today's AOV ₹642.67. | High |
| LRP-04-T06 | LRP-04 | Reports (Lite reports) | AC6, AC7 | DAY-A, `7 days` | `7 days` | Tap today's dot, then today's bar, then outside. | Tooltip `Tue 8` `₹1,928.00` and the dot fills blue; then `Tue 8` `3` and the bar turns solid orange (the first tooltip closes); tapping outside closes it. | High |

## LRP-05 — View the Payment Mode and Order Channel reports

Use case: [05-payments-and-channels.md](../../features/lite-reports/05-payments-and-channels.md) · Source of these rows: [05-payments-and-channels.tester.md](../../features/lite-reports/test-cases/05-payments-and-channels.tester.md)

**Shared setup (copied from the source file):**

> Use case: [05-payments-and-channels.md](../../features/lite-reports/05-payments-and-channels.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-05-T01 | LRP-05 | Reports (Lite reports) | AC1, AC2 | DAY-A | `Today` | Open Payment Mode on `Today`. | Tiles `Cash ₹1,350.00`, `UPI ₹578.00`, total `₹1,928.00`. Table: `Cash only` 1 · ₹1,050.00 · 54.46 %; `UPI only` 1 · ₹378.00 · 19.61 %; `Split` 1 · ₹500.00 (cash ₹300.00, UPI ₹200.00) · 25.93 %; `Total` 3 · ₹1,928.00 · 100.00 %. | High |
| LRP-05-T02 | LRP-05 | Reports (Lite reports) | AC3 | DAY-A plus paid orders on other days | `30 days` | `30 days`; compare with Sales Summary on `30 days`. | Total row Orders = Total Orders; Amount = Total Revenue. | High |
| LRP-05-T03 | LRP-05 | Reports (Lite reports) | AC4 | DAY-A | `Today` | Open Order Channel on `Today`. | Dine In 2 · 66.67 % · ₹1,550.00 · 80.39 % · ₹775.00 · `0.5x`; Takeaway 1 · 33.33 % · ₹378.00 · 19.61 % · ₹378.00 · blank; Total 3 · ₹1,928.00. | High |
| LRP-05-T04 | LRP-05 | Reports (Lite reports) | AC5, AC6 | CH-ALL; then CH-OFF | Fixtures in the shared setup | Open Order Channel. | Four rows; only Dine In has a turnover value. Under CH-OFF, Delivery still shows its order. | High |
| LRP-05-T05 | LRP-05 | Reports (Lite reports) | AC7 | CH-ALL | Fixtures in the shared setup | Look at the donut; tap the Delivery slice, then the Takeaway legend item. | Orange, dark navy, blue and purple slices; `Most popular` named; the tapped slice is highlighted each time. | High |

## LRP-06 — View the Day-wise Sales and Tax reports

Use case: [06-day-wise-and-tax.md](../../features/lite-reports/06-day-wise-and-tax.md) · Source of these rows: [06-day-wise-and-tax.tester.md](../../features/lite-reports/test-cases/06-day-wise-and-tax.tester.md)

**Shared setup (copied from the source file):**

> Use case: [06-day-wise-and-tax.md](../../features/lite-reports/06-day-wise-and-tax.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-06-T01 | LRP-06 | Reports (Lite reports) | AC1 | DAY-A, tablet | `Today` | Open Day-wise on `Today`. | One row: 3 · ₹1,880.00 · ₹40.00 · ₹1,840.00 · ₹46.00 · ₹46.00 · −₹4.00 · ₹1,928.00 · ₹1,350.00 · ₹578.00; Total row the same. | High |
| LRP-06-T02 | LRP-06 | Reports (Lite reports) | AC2 | DAY-A only, tablet | `7 days` | `7 days`. | 7 rows `Wed 2` … `Tue 8`; 6 rows of zeros. | High |
| LRP-06-T03 | LRP-06 | Reports (Lite reports) | AC3 | DAY-A, phone | Fixtures in the shared setup | Open Day-wise; tap today's card. | Each card shows Date, Orders, Total Revenue; the tap expands the other columns. | High |
| LRP-06-T04 | LRP-06 | Reports (Lite reports) | AC4, AC7 | DAY-A | `Today` | Open the Tax Report on `Today`. | Cards `₹1,840.00`, `₹46.00`, `₹46.00`, `₹92.00`; no By tax rate block; `Tax by day` Total equals the cards. | High |
| LRP-06-T05 | LRP-06 | Reports (Lite reports) | AC5, AC6; **Fails until LRP-D24 is fixed** | RATES-2 | `7 days` | Tax Report, `7 days`. | By tax rate rows `0%` (1 order, CGST / SGST ₹0.00) and `5%`; the headings read `CGST` and `SGST` with no percentage; the 0 % order counts in Orders and Taxable value. | High |
| LRP-06-T06 | LRP-06 | Reports (Lite reports) | AC9; 07 AC8; **Fails until LRP-D23 is fixed** | DAY-A, phone | `7 days` | On Day-wise, choose `7 days`; tap today's card to expand it; tap the date inside. Then tap the back arrow. | Item-wise opens for today only: range line `<today> · 3 orders`; Paneer Tikka 5, Masala Dosa 3, Lassi 1. The back arrow returns to Day-wise. | High |
| LRP-06-T07 | LRP-06 | Reports (Lite reports) | AC10; 07 AC8; **Fails until LRP-D23 is fixed** | DAY-A, tablet | `7 days` | On Day-wise, choose `7 days`; tap the date in today's row. Then tap the `Date` cell of the `Total` row. | Item-wise opens for today only (range line `<today> · 3 orders`; Paneer Tikka 5, Masala Dosa 3, Lassi 1), on the right pane. The `Total` row's cell does nothing. | High |

## LRP-07 — View the Item-wise and Category-wise Sales reports

Use case: [07-items-and-categories.md](../../features/lite-reports/07-items-and-categories.md) · Source of these rows: [07-items-and-categories.tester.md](../../features/lite-reports/test-cases/07-items-and-categories.tester.md)

**Shared setup (copied from the source file):**

> Use case: [07-items-and-categories.md](../../features/lite-reports/07-items-and-categories.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-07-T01 | LRP-07 | Reports (Lite reports) | AC1–AC3 | DAY-A | `Today` | Open Item-wise on `Today`. | 1 Paneer Tikka · Starters · 5 · ₹1,250.00 · 66.49 %; 2 Masala Dosa · Mains · 3 · ₹600.00 · 31.91 %; 3 Lassi · Drinks · 1 · ₹30.00 · 1.60 %. Revenues add up to Gross sales ₹1,880.00. | High |
| LRP-07-T02 | LRP-07 | Reports (Lite reports) | AC4 | ITEMS-25 | `Load More` | Scroll to the end; tap `Load More`. | Decided 2026-12-09 (LRP-Q8): 20 rows, then 5 more. | High |
| LRP-07-T03 | LRP-07 | Reports (Lite reports) | AC5, AC6 (accepted LRP-D16) | DAY-A | Fixtures in the shared setup | Open Category-wise; tap Starters. | Two-line rows: Starters ₹1,250.00 `1 item sold · 5 qty sold · 66.49% of revenue`; Mains ₹600.00 `1 item sold · 3 qty sold · 31.91% of revenue`; Drinks ₹30.00 `1 item sold · 1 qty sold · 1.60% of revenue`; Total ₹1,880.00 `3 items sold · 9 qty sold`. Starters expands to Paneer Tikka 5 · ₹1,250.00, the chevron rotates. | High |
| LRP-07-T04 | LRP-07 | Reports (Lite reports) | AC7 | ITEM-MOVED | Fixtures in the shared setup | Category-wise for yesterday. | Paneer Tikka is under Mains, its current category (LRP-Q3, decided 2026-12-09). | High |

## LRP-08 — View the Discount Report

Use case: [08-discount-report.md](../../features/lite-reports/08-discount-report.md) · Source of these rows: [08-discount-report.tester.md](../../features/lite-reports/test-cases/08-discount-report.tester.md)

**Shared setup (copied from the source file):**

> Use case: [08-discount-report.md](../../features/lite-reports/08-discount-report.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-08-T01 | LRP-08 | Reports (Lite reports) | AC1, AC2 | DAY-A | `Today` | Open the Discount Report on `Today`. | Cards `₹40.00`, `1 of 3 orders`, `₹40.00`, `2.13%`. One row: PAID-T1's number, today's date and time, `Takeaway`, ₹400.00, ₹40.00, 10.00 %, ₹360.00. | High |
| LRP-08-T02 | LRP-08 | Reports (Lite reports) | AC3 | DISC-25 | `Load More` | Scroll; tap `Load More`. | Newest first; 20 rows, then 5 more (page size 20, LRP-Q8 decided 2026-12-09). | High |
| LRP-08-T03 | LRP-08 | Reports (Lite reports) | AC4 (accepted LRP-D18) | DAY-A | `✕` | Tap the row; then tap `✕`. | A bottom sheet shows PAID-T1's Order History card, expanded; `✕` closes it and the report stays. On a phone, the Android back button doesn't close the sheet. | High |
| LRP-08-T04 | LRP-08 | Reports (Lite reports) | AC5 | PAID-D1 only | Fixtures in the shared setup | Open the report. | Cards `₹0.00`, `0 of 1 order`, `₹0.00`, `0.00%`; the list shows `No discounts in this period` (proposed). | High |

## LRP-09 — Download a report

Use case: [09-download-a-report.md](../../features/lite-reports/09-download-a-report.md) · Source of these rows: [09-download-a-report.tester.md](../../features/lite-reports/test-cases/09-download-a-report.tester.md)

**Shared setup (copied from the source file):**

> Use case: [09-download-a-report.md](../../features/lite-reports/09-download-a-report.md). Screen text: [ui-ux.md](../../features/lite-reports/ui-ux.md). Fixtures: [README.md](../../features/lite-reports/test-cases/README.md#fixtures).
> Signed in as OWN-A on REST-A unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| LRP-09-T01 | LRP-09 | Reports (Lite reports) | AC1, AC2 | Paid orders 1–4 Nov 2026; DAY-A | `CSV`, `Today` | Tax Report, Custom 1–4 Nov, download → `PDF`; then Sales Summary on `Today` → download → `PDF`. | `tax_report_2026-11-01_2026-11-04.pdf` and `sales_summary_2026-12-08_2026-12-08.pdf` in Downloads. *(Changed 2026-12-15: the CSV case moved to T08 and T12.)* | High |
| LRP-09-T02 | LRP-09 | Reports (Lite reports) | AC3, AC4, AC11 | DAY-A | Fixtures in the shared setup | Tap download on each report. | Sales Trend, Day-wise, Item-wise, Category-wise, Discount: a CSV request at once (T08). Sales Summary, Payment Mode, Order Channel, Tax: the sheet `Download as` with `PDF` and `CSV` side by side, with a `✕` at the top and no `Cancel` (LRP-D27, built 2026-12-17). | High |
| LRP-09-T03 | LRP-09 | Reports (Lite reports) | AC5, AC7 | DAY-A | Fixtures in the shared setup | Download the Sales Summary PDF and open it. | A4; header with REST-A's name, `Sales Summary`, the range and the generated date and time; all six sections with the charts (inline SVG, accepted LRP-D17). | High |
| LRP-09-T04 | LRP-09 | Reports (Lite reports) | AC6, AC17 | DAY-A | Fixtures in the shared setup | Request the Day-wise CSV; in `My Downloads` wait for `Ready`; tap the download icon; open the saved file in a spreadsheet. | One header row; `1928.00`-style numbers, no `₹`, no grouping commas; one row per day plus Total. | High |
| LRP-09-T05 | LRP-09 | Reports (Lite reports) | AC8 | DAY-A; then fill the device storage or revoke file access | Fixtures in the shared setup | Download any PDF; then download again. | Green `File saved to Downloads folder` at the top of the screen (accepted LRP-D14), gone after about 3 s; then red `Couldn't save the file. Try again.` | High |
| LRP-09-T06 | LRP-09 | Reports (Lite reports) | AC9 | No paid orders today | Fixtures in the shared setup | Tap download. | Disabled (faded); nothing happens. | High |
| LRP-09-T07 | LRP-09 | Reports (Lite reports) | AC10; alt comma | ITEM-LINK and ITEM-COMMA | Fixtures in the shared setup | Request the Item-wise CSV; save it from `My Downloads`; open it in a spreadsheet. | `=HYPERLINK("x")` shows as text (no link); `Tikka, Paneer` stays in one cell, columns aligned. | High |
| LRP-09-T08 | LRP-09 | Reports (Lite reports) | AC12 | DAY-A | Fixtures in the shared setup | On Day-wise, tap download (CSV). Look at the phone's Downloads folder. | Toast `Report requested. Find it in My Downloads.`; no new file in Downloads yet. Repeat on Sales Summary with `CSV` in the sheet: same toast. | High |
| LRP-09-T09 | LRP-09 | Reports (Lite reports) | AC15, AC16 | One `Ready`, one `Failed` and one `Expired` request (set up with the server developer); then a new owner with none | Fixtures in the shared setup | Open `My Downloads`. Then sign in as an owner with no requests. | Chips `Ready`, `Failed`, `Expired`; the icon only on the `Ready` row; `Request it again from the report.` on `Failed` and `Expired`. The new owner sees `No downloads yet…`. | High |
| LRP-09-T10 | LRP-09 | Reports (Lite reports) | AC15, AC16 | A request still queued or being built | Fixtures in the shared setup | Request a CSV and open `My Downloads` at once. Watch for 30 s without touching the screen. | The row shows `Waiting` or `Preparing` with a progress bar, then `Ready`, without a pull to refresh. Once nothing is pending the list stops reloading (check with the API log, about every 3 s while pending). | High |
| LRP-09-T11 | LRP-09 | Reports (Lite reports) | AC14 | Server where `report` is not supported (a build without the new endpoints, or a report the server rejects) | Fixtures in the shared setup | Request a CSV of Day-wise. | The CSV is built on the phone as before (`File saved to Downloads folder`). Blocked: LRP-Q10 until the backend confirms which codes it returns. | High |
| LRP-09-T12 | LRP-09 | Reports (Lite reports) | AC11, AC14, AC17 | DAY-A | Fixtures in the shared setup | Sales Summary → download → `CSV`; then, with the server not supporting it, the same again. | A request toast and, when `Ready`, a CSV in `My Downloads` that saves to Downloads. Where the server does not support it: `The CSV isn't available yet. Try again later.` Blocked: LRP-Q10, LRP-Q11. | High |
| LRP-09-T13 | LRP-09 | Reports (Lite reports) | AC18; **Fails until LRP-D26 is fixed** | Requests made today (two) and on two earlier days | Fixtures in the shared setup | Open `My Downloads`. | Three groups: `Today` with today's two rows, then the two earlier days newest first, each under its date. No heading for a day without requests. The rows, chips and icons are as in T09. | High |
| LRP-09-T14 | LRP-09 | Reports (Lite reports) | AC19 (LRP-D27, fixed in the app 2026-12-17) | DAY-A | Fixtures in the shared setup | On Sales Summary, tap download. Look at the sheet. Tap `✕`. Open it again; tap outside it. Open it again; tap `PDF`. | The sheet `Download as` has a `✕` at the top, no `Cancel` button, and `PDF` and `CSV` side by side in one row. `✕` and a tap outside close it and download nothing. `PDF` downloads the PDF as before. Repeat on Payment Mode, Order Channel and Tax. | High |
