# 06 — Browse order history

## Summary

On Order History → History, a super admin lists the restaurant's closed orders in the selected range: paid by default, with cancelled orders on their own filter. They can search by order number or order ID, narrow the list by order channel and by payment mode, open any order's full bill in a side panel, and download the filtered list as a CSV. The list counts the same orders as the reports, so it no longer disagrees with them, and the date beside each number tells repeated numbers apart.

## Prerequisites

- **Backend:** `GET /admin/restaurants/{id}/orders/history`, `…/history/download` and `…/orders/{orderId}` ([api-contract.md](./api-contract.md#profile)).
- **Data:** counted orders, lines and payments ([data-model.md](./data-model.md#counting-rules-arp-d4-arp-d5)).
- **Depends on:** [02](./02-open-restaurant-profile.md), [03](./03-view-a-report.md) (the shared range), [04](./04-download-a-report.md) (download rules).

## Actors & preconditions

- **Actor:** a super admin.
- **Trigger:** the `History` sub-tab; an order link in the Discount Report; an old `/admin/orders/{id}` link.
- **Preconditions:** signed in.

## Main flow

1. History shows the date filter with the current range, and the status control with `Paid` selected.
2. The list shows the counted orders of the range, newest payment first, 25 a page ([ui-ux.md §7](./ui-ux.md#7-order-history-tab)).
3. Each row shows `<number> · <D Mon>`, the channel, the item count, the payment mode, the total, the status chip, and the date and time.
4. A paid order with a total of `₹0.00` also shows the grey `₹0 bill` tag.
5. The search filters by order number or by order ID (hex, in any letter case, with or without dashes) within the range and status.
5a. Two dropdowns beside the search narrow the list (ARP-D25). `Channel`: All channels, Dine In, Takeaway, Delivery, Room Service. `Payment`: All payments, Cash, UPI, Split (the Payment column's own rule). There is no "No payment" choice; a ₹0 bill shows under All only. They work together with the status control and the search, an unknown value means All, and the paging and the download keep them.
6. Clicking an order opens the 440 px detail panel: the number and ID, channel, table, waiter, date and time, the item lines, then Gross sales, Discount, Taxable value, CGST, SGST, Rounding and Total, then the payment (mode, and the cash and UPI parts for Split). `×` or Esc closes it.
7. `Download CSV` downloads the filtered list, one row per order with all the detail-panel totals, under the [download rules](./api-contract.md#downloads) (file key `order_history`).
8. The sub-tab count `History <n>` is the number of counted orders in the range.

## Alternative flows

- **`Cancelled` or `All`.** Blocked: ARP-Q11. No order can be cancelled today, so `Cancelled 0`, and `All` equals `Paid`.
- **No counted orders in the range.** `No paid orders in this period`, and Download is disabled.
- **Repeated number.** `ALQGMO/2 · 2 Dec` and `ALQGMO/2 · 3 Dec` are two rows. Searching `ALQGMO/2` finds both.
- **Search finds nothing.** The empty state text shows. Download follows the filtered list, so an empty list disables it.
- **Split payment.** `Split` in the list. The panel shows the cash and UPI parts (ARP-Q2).
- **Order with no table.** The panel's Table shows `Not added`.
- **Order of another restaurant (ID in the URL).** Blocked: ARP-Q12 (proposed: 404).
- **Page past the last.** An empty table with the footer.

## Acceptance criteria

1. Given ORDER-PAID (paid today) and ORDER-LIVE (unpaid) today, when History opens on `Today`, then only ORDER-PAID is listed, and the tab reads `History 1`.
2. Given 30 paid orders in the range, then page 1 has 25 rows, newest first, and the footer reads `Showing 1 to 25 of 30 results`.
3. Given ORDER-ZERO (paid, ₹0.00), then its row shows `₹0.00`, the `₹0 bill` tag and `Paid`.
4. Given two orders numbered `<CODE>/2` on different days in the range, then both show with their dates, and searching `<CODE>/2` lists both.
5. Given an order's full hex ID typed in lower case, then that order is the only result.
6. Given ORDER-DISC (paid, with a discount), when it is clicked, then the panel shows its lines and the totals in the order Gross sales, Discount, Taxable value, CGST, SGST, Rounding, Total, and the totals match the order's saved values.
7. Given ORDER-SPLIT, then the list shows `Split`, and the panel shows the cash and UPI parts (Blocked: ARP-Q2 until the leg amounts are stored).
8. Given `Download CSV` with a search, channel or payment filter active, then the CSV has only the matching orders, one row each, with plain numbers.
8a. Given Dine In and Cash picked, then only Dine In orders paid fully in cash are listed, and the CSV has the same rows.
9. Given `?range=7d` from the Reports tab, then History opens on `7 days`.
10. Given the open panel, when Esc is pressed, then it closes.

## Platform notes

### POS API

Not touched. Web routes behind `auth:admin` ([api-contract.md](./api-contract.md#profile)). The list and its count use the shared source (ARP-D4).

### Data — MySQL

Read only, by the [counting rules](./data-model.md#counting-rules-arp-d4-arp-d5). The panel reads `orders` (saved totals), `order_items`, `payments`, `order_channels`, `tables`, `zones` and `users`. The download writes a log row ([04](./04-download-a-report.md)).

### POS app

Not touched. The app's own history is [HIST](../order-history/README.md).

### Super-admin panel

This replaces [ADM-04](../admin-panel/04-see-orders-and-items.md)'s Order History (all orders with `Paid` / `Unpaid`, Order ID column). Texts are in [ui-ux.md §7](./ui-ux.md#7-order-history-tab).

### Integrations

CSV writing.

## Configuration

None.

## Out of scope

- Changing an order (ARP-D9).
- Reprinting a bill.

## Open questions

- ARP-Q2, ARP-Q11 and ARP-Q12. See the [README](./README.md#cross-cutting-open-questions).
