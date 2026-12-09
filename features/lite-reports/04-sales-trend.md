# 04 — View the Sales Trend Report

## Summary

Two charts, revenue and orders, cover the selected range grouped `Daily`, `Weekly` or `Monthly`, with a table of the same periods below. Today's trends use fixed windows (this week, this month, this year). This report follows the date filter instead (LRP-D11). It downloads as a CSV of the table rows.

## Prerequisites

- **Backend:** `POST /api/reports/sales-trend` (proposed, [api-contract.md](./api-contract.md#post-apireportssales-trend)).
- **Data:** counted orders ([data-model.md → Trend grouping](./data-model.md#trend-grouping)).
- **Depends on:** [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** the `Sales Trend Report` row, or `View report ›` on the Sales Summary's trend cards.
- **Preconditions:** signed in as the owner.

## Main flow

1. **Grouping toggle:** `Daily | Weekly | Monthly`. An option is selectable only if it gives at least two points for the range. An unavailable option is at 40 % opacity and can't be tapped. The default is Decided 2026-12-09 (LRP-Q7): Daily.
2. **Revenue Trend:** a line chart, with the period's total above it in KPI value style. Tapping a dot shows a tooltip with the period label and the exact amount (`₹8,079.00`), and the dot fills blue.
3. **Order Trend:** a bar chart, with the total orders above it. Tapping a bar shows the period label and count, and the bar turns solid `primary`.
4. **Table:** `Period | Orders | Revenue | Avg Order Value`, one row per period of the selected grouping.
5. **Weeks** run Monday to Sunday. Partial weeks and months at the edges of the range carry their actual dates (`1–2 Nov`).
6. **X labels:**
   - Daily: day and date (`Sat 1`).
   - Weekly: the date span (`27 Oct–2 Nov`).
   - Monthly: the month (`Oct`).
   - Labels thin out automatically for 30 points.

## Alternative flows

- **One-day range** (`Today`, or a one-day Custom range). The toggle is hidden. Each chart shows a centred value in KPI value style, with the date under it and no axes.
- **Days with no orders.** In the Daily view they appear as zero points and table rows. The document doesn't say this. *Assumed:* yes, matching the Day-wise rule.
- **Only one tooltip at a time.** Tapping outside the chart closes it.
- **Empty range.** The empty state of [02](./02-pick-a-date-range.md).
- **When Weekly and Monthly are available.** The rule (LRP-Q7, decided 2026-12-09): Daily from 2 days, Weekly from 8 days and two Monday–Sunday weeks, Monthly from 16 days and two calendar months.

## Acceptance criteria

1. Given `7 days`, then `Monthly` is unavailable and the toggle shows `Daily` active. Whether `Weekly` is available is Decided 2026-12-09 (LRP-Q7): off.
2. Given `15 days`, then `Monthly` is unavailable and `Weekly` is available.
3. Given `Today`, then there is no toggle, and both charts show one value with today's date.
4. Given Custom 31 Oct (Sat) – 14 Nov 2026 and `Weekly`, then the periods are `31 Oct–1 Nov`, `2–8 Nov` and `9–14 Nov`.
5. Given `Daily` for a 7-day range, then the table has 7 rows, and their Orders and Revenue add up to the totals above the charts.
6. Given a tap on a revenue dot, then the tooltip shows the period label and the amount with two decimals.
7. Given a tap on an order bar, then the tooltip shows the period label and the count.
8. Given the revenue figures, then each period's Revenue is the bill total of that period's counted orders (LRP-D4), and Avg Order Value = Revenue ÷ Orders.

## Platform notes

### POS API

Grouping is done on the server with IST dates ([api-contract.md](./api-contract.md#post-apireportssales-trend)). This replaces `revenue-and-order-trend` (fixed windows, `Week 1`–`Week 5`).

### Data — MySQL

Read only. Revenue is Σ `grandTotal` of the counted orders, as today's trend sums it (LRP-D4).

### POS app

Chart styles are in [ui-ux.md §15](./ui-ux.md#15-charts) and the texts in [ui-ux.md §6](./ui-ux.md#6-sales-trend-report).

### Super-admin panel

The panel shows the same report.

### Integrations

None.

## Configuration

None.

## Out of scope

- Comparing with a previous period.

## Open questions

- LRP-Q7. See the [README](./README.md#cross-cutting-open-questions).
