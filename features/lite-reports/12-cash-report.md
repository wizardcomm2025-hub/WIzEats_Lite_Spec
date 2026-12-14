# 12 — View the Cash Report

## Summary

The Cash Report shows how much cash was handed over, how much change went back and the net cash that should be in the cash box.

## Prerequisites

- **Backend:** `POST /api/reports/cash` ([api-contract.md](./api-contract.md#post-apireportscash)). Built 2026-12-11 (LRP-D19).
- **Data:** see [data-model.md](./data-model.md).
- **Depends on:** [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner (the super admin sees the same report in the panel, ARP-D17).
- **Preconditions:** signed in as the owner. App screen built 2026-12-14 (LRP-D19).

## Main flow

1. **Summary:** `Cash received`, `Change given`, `Net cash`, `Cash payments` (count).
2. **Check line:** `check.matches` is true when Net cash equals Cash in the Payment mode report; `payment_mode_cash` is returned for the message.
3. **By day** (`by_day`): date, payments, received, change, net, newest first; the panel hides it for a one-day range.
4. **Payments:** one row per COMPLETED cash payment that moved money: order number, time, channel, bill total, cash part, cash received, change given, `split` flag; newest first, 20 a page.
5. For each payment, received − change = cash part; Net cash = total of the cash parts.

## Alternative flows

- **Split payment:** only the cash part is counted; `split` true and `cash_part` is less than `bill_total`.
- **₹0 bills:** counted as cash orders in the Payment mode report but not as cash payments here (no money moved).
- **No cash payments:** zeros, empty lists, `matches` true.
- **Dates:** by the order's IST day, like the other reports (not the payment time).

## Acceptance criteria

1. Given cash payments (525, 0), (600, 75) and a split order's cash leg (300, 100), then `cash_payments` 3, `cash_received` `1425.00`, `change_given` `175.00`, `net_cash` `1250.00`.
2. Then `check.matches` is true and `payment_mode_cash` equals the Payment mode report's Cash (`1250.00`).
3. The split order's row has `split` true and `cash_part` `200.00` against `bill_total` `525.00`.
4. The Sales Summary's Cash box card shows the same three figures (ARP-D17).

## Platform notes

- **POS API:** `ProfileReports::cash`, shared with the panel and the Sales Summary's Cash box card.
- **Data — MySQL:** `payments` (`paymentType` CASH, `receivedAmount`, `changeAmount`, `COMPLETED`) of paid orders.
- **POS app:** CSV `cash_report`: one row per payment, with a `Split` column; all pages fetched first ([ui-ux.md §12a](./ui-ux.md#12a-kot-zonetable-and-cash-reports-lrp-d19)).
- **Super-admin panel:** `/admin/restaurants/<id>/reports/cash`, CSV `cash_report` (one row per payment).

## Out of scope

PDF files, and any change to an order, a KOT or a payment (view only).
