# 05 — View the Payment Mode and Order Channel reports

## Summary

The **Payment Mode Report** shows how the period's money came in. It has the cash and UPI totals, then a table by order type (Cash only, UPI only, Split) whose order counts add up to Total Orders. The **Order Channel Report** compares the channels with a donut and a table of orders, revenue and average order value. Table Turnover appears on the Dine In row only. Both download as PDF or CSV.

## Prerequisites

- **Backend:** `POST /api/reports/payment-mode` and `POST /api/reports/order-channel` (proposed, [api-contract.md](./api-contract.md#post-apireportspayment-mode)).
- **Data:** counted orders, payment legs, channels and the table count ([data-model.md](./data-model.md)).
- **Depends on:** [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** the report's row, or `View report ›` on the Sales Summary.
- **Preconditions:** signed in as the owner.

## Main flow

**Payment Mode Report:**

1. **Collected by method:** a `Cash` tile and a `UPI` tile (split parts included), with the total under a divider. These match the Sales Summary's Revenue Breakdown.
2. **By order type:** a table, `Mode | Orders | Amount | % of revenue`.
   - The rows are `Cash only`, `UPI only` and `Split`. The Split row shows its cash part and its UPI part.
   - A `Total` row follows.
3. **Check:** the Total row's Orders = Total Orders, and its Amount = Total Revenue (LRP-D6).

**Order Channel Report:**

4. **Chart:** a donut of orders by channel, with distinct colours per channel (LRP-D5) and `Most popular <channel>` named.
5. **Table:** `Channel | Orders | % of orders | Revenue | % of revenue | Avg Order Value | Table Turnover`, plus a `Total` row.
   - One row per channel that is enabled or has counted orders (LRP-D5).
   - Table Turnover shows on the Dine In row only. The other channels' cells are blank (LRP-D7).

## Alternative flows

- **A leg type other than CASH / UPI.** The API stores only CASH and UPI since 2026-12-04 (BILL-D1), so none is expected.
- **A channel enabled but with no orders.** Its row shows 0 orders, ₹0.00 and 0.00 %.
- **A channel switched off but with orders in the range (CH-OFF).** Its row still shows.
- **Ties for Most Popular.** The first channel in the order Dine In, Takeaway, Delivery, Room Service (LRP-Q8, decided 2026-12-09).
- **Empty range.** The empty state.
- **Split parts.** Each part is the leg's received amount − change, until BILL's `payments.amount` exists (LRP-D6).

## Acceptance criteria

Fixture DAY-A, range `Today`:

1. Payment Mode, Collected by method: `Cash ₹1,350.00`, `UPI ₹578.00`, total `₹1,928.00`.
2. Payment Mode, By order type:
   - `Cash only` 1 order, ₹1,050.00, 54.46 %;
   - `UPI only` 1 order, ₹378.00, 19.61 %;
   - `Split` 1 order, ₹500.00 (cash ₹300.00, UPI ₹200.00), 25.93 %;
   - `Total` 3 orders, ₹1,928.00, 100.00 %.
3. Given any range, then the Total row's Orders equals the Sales Summary's Total Orders, and its Amount equals Total Revenue.
4. Order Channel table:
   - Dine In: 2 orders, 66.67 %, ₹1,550.00, 80.39 %, AOV ₹775.00, turnover `0.5x`;
   - Takeaway: 1 order, 33.33 %, ₹378.00, 19.61 %, AOV ₹378.00, blank turnover;
   - Total: 3 orders, ₹1,928.00.
5. Given CH-ALL, then the table has rows for Dine In, Takeaway, Delivery and Room Service, and only Dine In has a turnover value.
6. Given CH-OFF, then Delivery still has a row with its orders.
7. Given the donut, then each channel has its own colour (Dine In `#F8A94C`, Takeaway `#0F172A`, Delivery `#2563EB`, Room Service `#A855F7`). Tapping a slice or a legend item highlights it.

## Platform notes

### POS API

Two endpoints, built 2026-12-08 ([api-contract.md](./api-contract.md#post-apireportspayment-mode)). `order-count-by-channel` is replaced.

### Data — MySQL

Read only. A split order is one with completed CASH and UPI legs ([data-model.md](./data-model.md#payment-mode)).

### POS app

Texts are in [ui-ux.md §7–§8](./ui-ux.md#7-payment-mode-report).

### Super-admin panel

The panel shows the same reports.

### Integrations

PDF and CSV: [09](./09-download-a-report.md).

## Configuration

Whether a channel is active (`order_channels.isActive`) decides which rows show (LRP-D5).

## Out of scope

- Payment methods other than cash and UPI.

## Open questions

- LRP-Q2 and LRP-Q8. See the [README](./README.md#cross-cutting-open-questions).
