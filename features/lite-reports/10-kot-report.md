# 10 — View the KOT Report

## Summary

The KOT Report lists every kitchen ticket sent in the range, paid order or not, newest first, with four summary cards. Each row carries its ticket (items, quantities, note). It has no status (removed 2026-12-11). *To fix (LRP-D25, asked 2026-12-16):* the owner can filter it by order channel.

## Prerequisites

- **Backend:** `POST /api/reports/kot` ([api-contract.md](./api-contract.md#post-apireportskot)). Built 2026-12-11 (LRP-D19).
- **Data:** see [data-model.md](./data-model.md).
- **Depends on:** [02](./02-pick-a-date-range.md).

## Actors & preconditions

- **Actor:** the owner (the super admin sees the same report in the panel, ARP-D17).
- **Preconditions:** signed in as the owner. App screen built 2026-12-14 (LRP-D19).

## Main flow

1. **Summary:** `KOTs sent`, `Orders with KOTs` (with `paid` and `open` counts), `Items sent` (total quantity), `Avg KOTs per order`.
2. **List:** KOT number, order number, sent time (IST), `For` (`Main Hall · Table 2` or the channel), items and quantity, an `order_paid` flag (the panel shows an `Open` tag when false), newest first, 20 a page (`page`, `all`).
3. The ticket (restaurant, KOT, order, time, for, items, note) is shown from the row's `items` and `note`; the panel opens it in a dialog without a Print button.
4. **App:** tapping a KOT opens a bottom sheet laid out like the printed KOT slip ([ui-ux.md §12a](./ui-ux.md#12a-kot-zonetable-and-cash-reports-lrp-d19)); `Print` reprints the KOT through the same print path as a fresh KOT. No new KOT is created.
5. **Channel filter (LRP-D25, fixed in code 2026-12-17).** A filter with `All channels` (default) and each channel narrows the list, and the summary cards, to the KOTs of orders of that channel. The request carries `channelCode` (proposed; [api-contract.md](./api-contract.md#post-apireportskot)). Look, place and the open points are in LRP-Q16.

## Alternative flows

- **No KOTs in the range:** zeros, `kots` empty.
- **Unpaid order:** its KOTs are listed (`order_paid` false); the other reports never count unpaid orders.
- **KOT number:** `<order number>/KO-<n>`, sorted by time, then length, then number.
- **A channel with no KOTs in the range (LRP-D25, fixed in code 2026-12-17).** Zeros in the cards, an empty list, and the empty state `No KOTs in this period`.
- **An unknown `channelCode` (LRP-D25, fixed in code 2026-12-17).** 422 `The selected channel code is invalid.`

## Acceptance criteria

1. Given 4 KOTs today (3 on paid orders, 1 on an unpaid order), then `kots_sent` 4, `paid_orders` 3, `open_orders` 1, and the unpaid order's KOT is first (newest).
2. Given KOTs of another restaurant, then none is counted.
3. Given 24 KOTs, then page 1 has 20 rows with `has_more` true and page 2 has 4.
4. Then no row has a `status`, and the panel's list has no Status column and no Print button.
5. Given the app and a saved printer, when the owner taps a KOT and then `Print`, then the KOT prints like a fresh KOT slip, and no new KOT is sent.
6. **(LRP-D25, fixed in code 2026-12-17)** Given KZC-DAY and the channel `Takeaway`, then `kots_sent` 2 (A/3 and A/4), `paid_orders` 1, `open_orders` 1, and only those two KOTs are listed; given `Dine In`, then `kots_sent` 2 (A/1 and A/2). Given `All channels`, then the result is as in AC1.
7. **(LRP-D25, fixed in code 2026-12-17)** Given a `channelCode` that does not exist, then 422 `The selected channel code is invalid.`

## Platform notes

- **POS API:** one endpoint; the panel reads the same service (`ProfileReports::kotReport`), ARP-D17.
- **Data — MySQL:** a KOT belongs to an order through `order_items.kotId`; the date is `kots.created_at`.
- **POS app:** `KotTicketSheet` (`ReportSheets.tsx`), printing with `useShareKot` (the cart's KOT print path). CSV `kot_report`: one row per item (`KOT No.`, `Order No.`, `Sent`, `For`, `Item`, `Qty`, `Note`, `Order paid`), all pages fetched first.
- **Super-admin panel:** `/admin/restaurants/<id>/reports/kot`, CSV `kot_report` (one row per item).

## Open questions

- LRP-Q16: the filter's look and place, whether the cards, the CSV and the panel follow it, and how long the choice is kept.

## Out of scope

PDF files, and any change to an order, a KOT or a payment (view only; `Print` only reprints).
