# 08 — View the Discount Report

## Summary

The Discount Report shows how much discount was given in the period and on which orders. It has four summary cards and a list of the discounted orders, newest first, with `Load More`. Tapping an order opens its detail in a bottom sheet: the Order History card of that order, expanded. It downloads as a CSV.

## Prerequisites

- **Backend:** `POST /api/reports/discount` (proposed, [api-contract.md](./api-contract.md#post-apireportsdiscount)).
- **Data:** counted orders with `discountAmount` > 0 ([data-model.md](./data-model.md#discount)).
- **Depends on:** [02](./02-pick-a-date-range.md). The order card and its data come from [HIST](../order-history/README.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** the `Discount Report` row, or `View report ›` on the Sales Summary's Tax and Discount card.
- **Preconditions:** signed in as the owner.

## Main flow

1. **Summary cards:**
   - `Total discount`.
   - `Discounted orders`, as `<d> of <n> orders`.
   - `Avg discount per discounted order`.
   - `Discount as % of gross sales`.
2. **Order list:** `Order no. | Date and time | Channel | Gross bill | Discount (₹) | Discount (%) | Bill after discount`, newest first, with `Load More`.
   - Gross bill = `subTotal`.
   - Bill after discount = `subTotal` − `discountAmount` (the order's taxable value).
3. Tapping an order opens its detail in a bottom sheet, the Order History card expanded. `✕` closes it and the report stays (on a phone the Android back button doesn't, LRP-D18).

## Alternative flows

- **Counted orders but no discounts.** The cards show ₹0.00, `0 of <n> orders` (`0 of 1 order` for one) and 0.00 %, and the list is empty. The document doesn't give the text for the empty list. *Proposed:* `No discounts in this period`.
- **No counted orders.** The page's empty state ([02](./02-pick-a-date-range.md)).
- **Order numbers repeat on different days.** The date and time column tells them apart.
- **The order can't be loaded.** The sheet shows `Couldn't load this order. Try again.`
- **Discount (%).** `discountAmount` ÷ `subTotal` × 100, to 2 dp (LRP-Q8, decided 2026-12-09).

## Acceptance criteria

Fixture DAY-A, range `Today`:

1. Cards: `Total discount ₹40.00`, `Discounted orders 1 of 3 orders`, `Avg discount per discounted order ₹40.00`, `Discount as % of gross sales 2.13%`.
2. List: one row for PAID-T1, with its order number, today's date and time, `Takeaway`, ₹400.00, ₹40.00, 10.00 %, ₹360.00.
3. Given 25 discounted orders, then 20 rows show newest first, with `Load More` for the rest (page size 20, LRP-Q8 decided 2026-12-09).
4. Given a tap on the row, then a bottom sheet shows the Order History card of that order, expanded.
5. Given a range with orders but no discounts, then the cards show zero and the list is empty.

## Platform notes

### POS API

One proposed endpoint ([api-contract.md](./api-contract.md#post-apireportsdiscount)). The order detail uses HIST's `orderHistory` endpoint (the order's number, on its day).

### Data — MySQL

Read only.

### POS app

Texts are in [ui-ux.md §12](./ui-ux.md#12-discount-report).

### Super-admin panel

The panel shows the same report, with PDF as well as CSV (an admin difference, ARP).

### Integrations

CSV: [09](./09-download-a-report.md). Summary rows, then one row per discounted order.

## Configuration

None.

## Out of scope

- Item-level discounts. Only the order-level discount exists.

## Open questions

- LRP-Q8. See the [README](./README.md#cross-cutting-open-questions).
