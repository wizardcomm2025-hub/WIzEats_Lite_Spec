# 03 — View a report

## Summary

On the Reports tab, a super admin picks one of the 12 WhizEats Lite reports (the nine, plus the KOT, Zone/Table Wise and Cash reports, ARP-D17) and a date range, and sees the same figures the owner sees for that range. The report list stays on the left, and the selected report fills the right. The range is kept in the URL across reports and tabs. Admin reports show every channel the restaurant uses, add `Yesterday` and `Custom` to the date filter, and apply the admin differences listed in [ui-ux.md §6](./ui-ux.md#6-reports-tab).

## Prerequisites

- **Backend:** `GET /admin/restaurants/{id}/reports/{report}` ([api-contract.md → Profile](./api-contract.md#profile)), and the shared report endpoints (ARP-D4). Blocked until ARP-Q1 is answered: their shape and the 9 reports' full contents (Lite Reports Spec).
- **Data:** counted orders and their lines and payments, per the [counting rules](./data-model.md#counting-rules-arp-d4-arp-d5).
- **Depends on:** [02](./02-open-restaurant-profile.md); [RPT](../reports/README.md) (the owner's side of the same figures).

## Actors & preconditions

- **Actor:** a super admin.
- **Trigger:** opening the Reports tab, picking a report, or changing the range.
- **Preconditions:** signed in. The restaurant is approved and has orders; otherwise see the alternative flows.

## Main flow

1. The Reports tab opens on Sales Summary with the range from the URL. With none, the range is `Today`.
2. The report list shows the five sections (`SALES`, `PAYMENTS AND CHANNELS`, `MENU`, `KITCHEN`, `TAX AND DISCOUNTS`) and twelve reports, with `KOT Report` above `Tax Report` ([ui-ux.md §6](./ui-ux.md#6-reports-tab)), with the selected one highlighted.
3. The report header shows the name, the description and the Download control ([04](./04-download-a-report.md)).
4. The date filter shows the chips, with the active one filled. The line under them states the range and the number of counted orders (`9 Nov – 8 Dec 2026 · 62 paid orders`).
5. The report shows its figures for the range, as the Lite Reports Spec defines them, with the admin differences.
6. Picking another report keeps the range, and so does switching tabs and coming back. The URL carries it, so a reload or a shared link shows the same.
7. Picking a chip reloads the report for that range. `Custom` opens the two-month picker; `Apply` sets `from` and `to`, and `Cancel` closes it without a change.
8. Money uses `₹1,23,456.00`, and counts have no decimals (ARP-D8).

## Alternative flows

- **No counted orders in the range.** The empty state shows `No paid orders in this period` with the range repeated, and Download is disabled ([ui-ux.md §12](./ui-ux.md#12-feedback-states-reports-and-history)).
- **Pending restaurant.** The tab shows `No reports yet` / `Reports will appear once this restaurant is approved and takes its first order.`
- **Approved but never ordered.** Each report shows the empty state.
- **Loading.** Skeleton bars, and the report list stays usable.
- **Load fails.** `Couldn't load this report` / `Check the connection and try again.` / `Retry`. Retry reloads the report.
- **Unpaid and running orders.** Never counted (ARP-D5). They show only in Live Orders ([05](./05-watch-live-orders.md)).
- **₹0 paid order.** Counted, adding ₹0 to revenue (ARP-Q3).
- **Channel off with orders in the range.** Still shown in Order Channels (ARP-D3).
- **Single day in Custom.** Clicking a date twice gives `from` = `to`, and the line reads e.g. `Tue 8 Dec 2026 · 0 paid orders`.
- **Bad range in the URL.** Blocked: ARP-Q12 (proposed: treated as Today).
- **Unknown report slug.** Blocked: ARP-Q12 (proposed: 404).
- **Order number in the Discount Report or the Cash Report.** Opens the order detail panel ([06](./06-browse-order-history.md)).
- **KOT Report.** Counts KOTs, not paid orders: the line reads `<n> KOTs`, unpaid orders' KOTs show with an `Open` tag, and an empty range reads `No KOTs in this period`. A click on a row opens the ticket (no Status, no Print). Chips above the list (`All`, then each channel that has a KOT in the period, each with its KOT count) filter the cards, the list and the CSV by the order's channel (ARP-D25); the counts stay those of the whole period.
- **Cash Report.** One-day range: no `Cash by day`. A mismatch with the Payment Mode Report turns the check line red with a link to it.
- **Zone/Table Wise Report.** Click a zone to show or hide its tables; the first zone is open; idle tables are greyed and tagged `idle`.
- **Sales Summary.** Shows a `Cash box` card after Revenue Breakdown (Cash received, Change given, Net cash, `Cash Report ›`).

## Acceptance criteria

1. Given REST-A with paid orders, when the Reports tab opens without a range, then Sales Summary shows, the `Today` chip is active, and the line reads `<Day D Mon YYYY> · <n> paid orders`.
2. Given `?range=30d`, when another report is picked and then another tab and back to Reports, then `30 days` is still active and the URL still carries `range=30d`.
3. Given a Custom range 1–4 Nov, when applied, then the URL carries `from=2026-11-01&to=2026-11-04`, and a reload shows the same range and figures.
4. Given ORDER-PAID (₹525.00, paid today) and ORDER-LIVE (unpaid) today, then Sales Summary shows `TOTAL ORDERS` `1` and `TOTAL REVENUE` `₹525.00`. Order History → Live lists ORDER-LIVE.
5. Given the same restaurant and range, then the admin's Sales Summary totals equal the owner's dashboard totals (the same shared endpoint, ARP-D4).
6. Given orders on Dine In, Takeaway, Delivery and Room Service, then Order Channels and the Order Channel Report show all four with their colours, and the legend sits beside the donut.
7. Given Delivery switched off after an order on it in the range, then Delivery still shows for that range and is absent for a range without its orders.
8. Given Table Turnover, then it shows on Dine In only (KPI sub-line, Dine In row).
9. Given more than 50 sold items, then the Item-wise Sales Report pages by 50 with page numbers, and searching an item name filters the list.
10. Given a range with no counted orders, then the empty state shows and Download is disabled.
11. Given REST-P, then the Reports tab shows `No reports yet` and the pending text.
12. Given any money figure of 123456, then it shows `₹1,23,456.00`.
13. Given 4 KOTs today (3 on paid orders, 1 unpaid), then the KOT Report reads `4 KOTs`, lists the unpaid one with `Open`, has no Status column and no Print button, and its CSV has no Status column (ARP-D17).
14. Given two paid Dine In orders at one table and a split order, then the Zone/Table Wise Report shows the zone with its orders and revenue, the idle tables greyed, and the Cash Report shows received, change and net cash, with Net cash equal to Cash in the Payment Mode Report.
15. Then the Sales Summary's Cash box card shows the same three figures as the Cash Report.

## Platform notes

### POS API

Not touched by this page. The shared report endpoints must take a restaurant ID (ARP-Q1). The owner's endpoints stay `role:owner` with the token's restaurant; the panel calls the same service with the URL's restaurant.

### Data — MySQL

Read only, by the [counting rules](./data-model.md#counting-rules-arp-d4-arp-d5). Writes nothing.

### POS app

Not touched here. Under ARP-D4 the owner's reports read the same source; any change to RPT's rules (ARP-Q7, ARP-Q8) is specified in RPT.

### Super-admin panel

This replaces [ADM-03](../admin-panel/03-view-restaurant-overview.md) (Overview → Sales Summary) and the Item History part of [ADM-04](../admin-panel/04-see-orders-and-items.md) (Item History → Item-wise Sales). Texts are in [ui-ux.md §6](./ui-ux.md#6-reports-tab).

### Integrations

Not touched.

## Configuration

None. The range options and the 50-row page are fixed.

## Out of scope

- Each report's full figures and layout: the Lite Reports Spec (ARP-Q1).
- Downloads: [04](./04-download-a-report.md).

## Open questions

- ARP-Q1, ARP-Q2, ARP-Q3, ARP-Q4, ARP-Q7, ARP-Q8 and ARP-Q12. See the [README](./README.md#cross-cutting-open-questions).
