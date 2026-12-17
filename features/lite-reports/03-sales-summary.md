# 03 — View the Sales Summary (End Day Report)

## Summary

The Sales Summary is today's Dashboard, kept as the owner's one-screen view of the period and used as the restaurant's End Day Report. It has six sections, and each ends with a link to the detailed report: `View report ›`, or on Tax and Discount `Tax report ›` and `Discount report ›` (LRP-D15). It downloads as an A4 PDF with all six sections and the charts.

## Prerequisites

- **Backend:** `POST /api/reports/sales-summary` (proposed, [api-contract.md](./api-contract.md#post-apireportssales-summary)).
- **Data:** counted orders, their payments and lines ([data-model.md](./data-model.md)).
- **Depends on:** [02](./02-pick-a-date-range.md). The download is in [09](./09-download-a-report.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** the `Sales Summary` row.
- **Preconditions:** signed in as the owner.

## Main flow

1. **KPI cards:** *Fixed in the app 2026-12-17 (LRP-D28, asked 2026-12-17): four cards, not five. All five figures stay. `Items Sold` is the second line of the `Total Orders` card (for example `3` with `9 items sold` under it); this pairing is not confirmed by the product owner (LRP-Q19, open). The second line is left out when the server sends no `kpi.items_sold`. The list below is the five figures.*
   - `Total Revenue`: the bill total, Taxable value + GST ± Rounding (LRP-D4).
   - `Total Orders`.
   - `Items Sold`: the number of items (quantities) sold in the range, as in the panel (ARP-D23).
   - `Avg Order Value`: Total Revenue ÷ Total Orders.
   - `Table Turnover Rate`, labelled `Dine In only` (LRP-D7).
2. **Revenue Breakdown** (`COLLECTIONS`):
   - `Cash`, `UPI`, and `Total collected` under a divider.
   - Split parts add to their own method. When the range has split orders, a note reads `Includes <n> split-payment orders` (`Includes 1 split-payment order` for one).
   - Link → Payment Mode Report.
   - **Cash box** (ARP-D23, as in the panel): `Cash received`, `Change given`, `Net cash` and the number of cash payments. Net cash equals `Cash` in the breakdown. Link → Cash Report.
3. **Order Channels** (`DISTRIBUTION`):
   - A donut of orders by channel, one row per channel shown (LRP-D5), with orders and %, and `Most popular <channel>`.
   - Link → Order Channel Report.
4. **Tax and Discount** (`BILL BREAKDOWN`):
   - `Gross sales`, `Discount` (shown negative), `Taxable value`, `CGST`, `SGST`, `Rounding` (signed) and `Total Revenue`.
   - Links `Tax report ›` → Tax Report and `Discount report ›` → Discount Report (LRP-D15).
5. **Top Selling** (`LEADERBOARD`):
   - The best seller card (`#1 Best seller`, units, revenue), then the next 4 with units and revenue.
   - Ranked by quantity, ties broken by revenue (LRP-D8).
   - Link → Item-wise Sales Report.
6. **Revenue Trend and Order Trend:** the same charts and grouping rules as the Sales Trend Report ([04](./04-sales-trend.md)). Link → Sales Trend Report.
7. **Layout:** on a phone the cards stack. *(LRP-D28, fixed in the app 2026-12-17: the KPI cards are four, two rows of two on a phone and four in a row on a tablet.)* On a tablet, the KPI cards sit four in a row and the section cards pair up two per row.

## Alternative flows

- **Empty range.** The empty state of [02](./02-pick-a-date-range.md), with no cards.
- **No split orders.** The note is not shown.
- **The server sends no `cash_box`** (an older server). The Cash box card is left out and nothing breaks; the rest of the page shows. *(Built in the app 2026-12-15.)*
- **No Dine In orders in the range.** The turnover card is Decided 2026-12-09 (LRP-Q8): `—`.
- **Fewer than 5 items sold.** Top Selling shows only those items.
- **Orders paid short** (only in data stored before 2026-12-04). Total Revenue still counts the full bill total, while `Total collected` (Cash + UPI) is lower. This is accepted (LRP-D4, LRP-Q2).

## Acceptance criteria

Fixture DAY-A ([test-cases/README.md](./test-cases/README.md#fixtures)), range `Today`:

1. KPI cards: `Total Revenue ₹1,928.00`, `Total Orders 3`, `Items Sold 9`, `Avg Order Value ₹642.67`, `Table Turnover Rate 0.5x` labelled `Dine In only`.
2. Revenue Breakdown: `Cash ₹1,350.00`, `UPI ₹578.00`, `Total collected ₹1,928.00`, and the note `Includes 1 split-payment order`.
3. Order Channels: Dine In 2 (66.67 %), Takeaway 1 (33.33 %), `Most popular Dine In`. The slices are `#F8A94C` and `#0F172A`.
4. Tax and Discount: `Gross sales ₹1,880.00`, `Discount −₹40.00`, `Taxable value ₹1,840.00`, `CGST ₹46.00`, `SGST ₹46.00`, `Rounding −₹4.00`, `Total Revenue ₹1,928.00`.
5. Top Selling: `#1 Best seller` Paneer Tikka, 5 sold, ₹1,250.00. Then Masala Dosa (3, ₹600.00) and Lassi (1, ₹30.00).
6. Each section's link (`View report ›`, or `Tax report ›` / `Discount report ›`) opens the report named in the main flow, with the same range.
7. Given today only (one day), then the trend cards show a single labelled value each, with no toggle.
8. Given CH-ALL, then Order Channels lists Dine In, Takeaway, Delivery and Room Service, and their counts add up to Total Orders.
9. Given DAY-A, then the cards `Items Sold` (9) and `Cash box` show; the Cash box card shows `Cash received`, `Change given`, `Net cash` and the number of cash payments, the same figures as the Cash Report for the same range, and its link opens the Cash Report on the same range. *(Items Sold and Cash box: ARP-D23, built in the app 2026-12-15.)*
10. Given a reply without `cash_box`, then no Cash box card shows and the page still loads.
11. **(LRP-D28, fixed in the app 2026-12-17)** Given DAY-A on `Today`, then the Sales Summary shows four KPI cards, not five, and the five figures are all on screen: `Total Revenue ₹1,928.00`, `Total Orders 3`, `Items Sold 9`, `Avg Order Value ₹642.67` and `Table Turnover Rate 0.5x` (`Dine In only`). On a tablet the four cards fit one row; on a phone they fill two rows of two. `Items Sold` is the second line of the `Total Orders` card (`3` with `9 items sold` under it); the product owner has not confirmed this pairing (LRP-Q19, open). When the server sends no `kpi.items_sold`, the second line is left out.

## Platform notes

### POS API

One proposed endpoint returns all six sections ([api-contract.md](./api-contract.md#post-apireportssales-summary)). It replaces `dashboard-summary`, `top-selling-items`, `order-count-by-channel` and `revenue-and-order-trend` (LRP-Q6).

### Data — MySQL

Read only ([data-model.md](./data-model.md)).

### POS app

The Dashboard's cards are reused with the fixes of LRP-D9 (number format) and LRP-D13 (two donut colours, tappable bars). Since 2026-12-15 the page also has an `Items Sold` KPI card (`kpi.items_sold`) and a `Cash box` card (`cash_box`, linking to the Cash Report), as in the panel (ARP-D23); without `cash_box` the card is left out. Texts are in [ui-ux.md §5](./ui-ux.md#5-sales-summary).

### Super-admin panel

The panel shows the same report (ARP, Reports → Sales Summary).

### Integrations

PDF: [09](./09-download-a-report.md).

## Configuration

None.

## Out of scope

- An 80 mm thermal print (LRP-Q5).

## Open questions

- LRP-Q2, LRP-Q5, LRP-Q6 and LRP-Q8. See the [README](./README.md#cross-cutting-open-questions).
