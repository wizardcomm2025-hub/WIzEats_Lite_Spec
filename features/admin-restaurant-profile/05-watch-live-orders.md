# 05 — Watch live orders

## Summary

On Order History → Live Orders, a super admin sees the restaurant's running orders that are not paid yet, oldest first, however old they are. Orders forgotten in the app therefore stand out. A summary strip shows the count, the amount so far, the tables in use and the oldest open order. Orders open for more than 12 hours get a stale tag and a banner. The list refreshes every 30 seconds. Everything is view only: payment, edits, cancelling and printing happen in the WhizEats Lite app.

## Prerequisites

- **Backend:** `GET /admin/restaurants/{id}/orders/live` (HTML and JSON) and `GET …/orders/{orderId}` ([api-contract.md → Profile](./api-contract.md#profile)).
- **Data:** `orders` with `orderStatus` 0 or 1, `order_items`, `tables`, `zones`, `users` ([data-model.md](./data-model.md#counting-rules-arp-d4-arp-d5)).
- **Depends on:** [02](./02-open-restaurant-profile.md); [ORD](../orders/README.md) (running orders).

## Actors & preconditions

- **Actor:** a super admin.
- **Trigger:** opening the Order History tab (Live Orders is the default) or the `Live Orders` sub-tab.
- **Preconditions:** signed in.

## Main flow

1. The panel lists every order of the restaurant with `orderStatus` 0 or 1 (ARP-Q11), oldest first.
2. The summary strip shows:
   - `LIVE ORDERS`, the count, with the Dine In / Takeaway split;
   - `AMOUNT SO FAR`, the sum of their lines before tax;
   - `TABLES IN USE`, the distinct tables of live Dine In orders out of all tables, by zone;
   - `OLDEST OPEN`, its age and order number.
3. The channel chips (`All`, then each enabled channel or channel with a live order) show counts and filter the list.
4. Each row shows the order number and date, channel, table, item count, amount so far, the time it was opened, and how long it has been open.
5. An order open for more than 12 hours gets the amber tag `Open <n> days` (or `Open <n> h`), and the banner counts such orders.
6. The list refreshes every 30 seconds and on `Refresh`, and `Updated <time>` shows the last refresh. A paid order leaves the list, as does a cancelled one (ARP-Q11).
7. Clicking an order opens the live detail panel: the items, `Amount so far`, and the view-only note ([ui-ux.md §7](./ui-ux.md#7-order-history-tab)).

## Alternative flows

- **No live orders.** The empty state `No live orders right now`. The summary shows `0`, `₹0.00`, `0 of <tables>`, and `—` for Oldest open.
- **Dine In order without a table.** The Table column shows `Not saved`.
- **Order opened before today.** Opened shows `2 Dec, 11:23 AM` instead of only the time.
- **Refresh fails.** The list stays, and `Updated` keeps the last good time. The error text is the report error state (`Couldn't load this report` / `Retry`), not specified for Live in the design (ARP-Q12).
- **Order paid while its panel is open.** On the next refresh the order leaves the list and the panel closes.
- **No date filter, no Download.** Neither shows here (ARP-D7).
- **No action buttons.** There is no Collect Payment, edit, cancel, discount or print (ARP-D9).
- **Another restaurant's order ID in the panel URL.** Blocked: ARP-Q12 (proposed: 404, no data).

## Acceptance criteria

1. Given REST-A with ORDER-LIVE (today) and ORDER-STALE (opened 2 days ago, unpaid), then the list shows ORDER-STALE first, then ORDER-LIVE.
2. Given ORDER-STALE, then its row has `Open 2 days` in amber, and the banner reads `1 order has been open for more than 12 hours. They may need closing in the app.`
3. Given ORDER-PAID today, then it is not in Live Orders.
4. Given 2 live Dine In orders on 2 tables of 7 and 1 live Takeaway order, then the summary reads `3` / `2 Dine In · 1 Takeaway` and `2 of 7`.
5. Given `Takeaway` is clicked, then only Takeaway orders show, and the chip counts stay.
6. Given an open live detail panel, then it shows `Live · unpaid`, the items with `qty × price`, `Amount so far`, and `View only. Collect payment, edit items, cancel and print happen in the WhizEats Lite app, not here.` There are no action buttons.
7. Given an order is paid in the app, then within 30 seconds (or at once on `Refresh`) it leaves Live Orders, and the tab's live count drops.
8. Given Live Orders, then there is no date filter and no Download.
9. Given no live orders, then `No live orders right now` shows.

## Platform notes

### POS API

Not touched. The panel route returns HTML, or JSON for the refresh: `{ "updatedAt", "summary": { "count", "byChannel", "amountSoFar", "tablesInUse", "tablesTotal", "oldest" }, "orders": [ { "orderId", "orderNumber", "openedAt", "channel", "table", "items", "amountSoFar", "openForMinutes", "stale" } ] }`. These field names are proposed and are fixed in the plan.

### Data — MySQL

Reads `orders` (`orderStatus` in 0, 1; restaurant), `order_items` (Σ `total`, count), `tables` / `zones` (table and zone names, capacity), `users` (`createdByUserId` → Taken by). Writes nothing.

### POS app

Not touched. The orders are the app's running orders ([ORD](../orders/README.md), [BILL](../billing/README.md)).

### Super-admin panel

New page. Texts are in [ui-ux.md §7](./ui-ux.md#7-order-history-tab).

### Integrations

Not touched.

## Configuration

The 12-hour stale limit and the 30-second refresh are fixed in the design.

## Out of scope

- Acting on an order (ARP-D9).
- Cancelling (ARP-Q11).

## Open questions

- ARP-Q11 and ARP-Q12. See the [README](./README.md#cross-cutting-open-questions).
