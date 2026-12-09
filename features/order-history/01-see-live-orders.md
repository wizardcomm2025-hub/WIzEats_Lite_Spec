# 01 — See live orders

## Summary

The `Live` tab lists the restaurant's running orders (in progress or billed, not paid), with their items and running total, and a `Bill Payment` button on each that opens the bill (BILL-D2 fixed). Since 2026-12-09 Live works like History, for running orders: the same filters, rows and paging on the server, and the same date chips and filter sheet in the app (HIST-D5, server and app). Between 2026-12-07 and 2026-12-09 it listed every running order whatever dates were sent (HIST-D2). Each card shows the order's date and time (HIST-D2, app, kept).

## Prerequisites

- **Backend:** `POST /api/orders/orderHistoryLive` — [api-contract.md](./api-contract.md#post-apiordersorderhistorylive)
- **Data:** `orders`, `order_items`, `order_channels`

## Actors & preconditions

- **Actor:** owner or waiter; the API refuses chefs (since 2026-12-07, HIST-D3 / X-D1).
- **Preconditions:** signed in.

## Main flow

1. Staff open Order History (drawer `Order History`, tablet rail `Orders`). The `Live` tab is selected.
2. The app posts the filters: `page` 1, `perPage` 10, `search` (or null), `paymentType` (or null), today's `startDate` / `endDate` (device date), and `channelCode` if one is picked.
3. The server lists the restaurant's orders with status 0 or 1 created in the range (IST days, since 2026-12-09, HIST-D5), newest first, a page at a time (`pagination`), each with `orderDateTime`. Each order comes with its lines grouped by name and price.
4. Each card shows `Order No. <number>`, the status tag `Pending` (and `Bill generated` for status 1), `<channel> · <n> items · <dd/Mon/yyyy hh:mm AM/PM>` (the date and time from `orderDateTime` — HIST-D2), and the total labelled `Sub Total`. Tapping a card expands its lines and the note `Tax and round-off are added when the bill is generated.`
5. The tab header counts the orders. Scrolling to the end loads the next page (since 2026-12-09). Pull down refreshes. `Bill Payment` opens Bill Payment for that order (`Loading Bill…` while the order loads).

## Alternative flows

- **No running orders.** `No Live Orders` · `Orders still awaiting payment will show up here. Pull down to refresh.`
- **Search typed.** The Live list narrows like History (since 2026-12-07).
- **Payment mode picked.** Only running orders with a completed payment of that type are listed. That is usually none, since a running order has no completed payment yet (HIST-D5, the owner's choice).
- **Order created before today.** Not listed under `Today` (HIST-D5, the owner's choice). A wider range, for example `30 days`, lists it. An order created 00:00–05:29 IST today is listed (IST days).
- **Channel filter on.** Only that channel's running orders (HIST-D1 fixed).
- **Server error.** Toast with the server's message, or `Failed to fetch orders`.

## Acceptance criteria

1. Given WTR-A sent a Takeaway KOT (`Paneer Tikka` × 2) at 14:00 IST today, when Live opens, then the order is listed with `Pending`, `Takeaway · 2 items` and `₹500.00` `Sub Total`.
2. Given that order's bill was generated, then the card also shows `Bill generated`, still with `₹500.00` `Sub Total` (accepted).
3. Given the order was paid, then it leaves Live.
4. Given REST-B's running orders, then REST-A's Live list doesn't include them.
5. Given a running order from yesterday, when Live opens on its default `Today`, then it is not listed. On `30 days` it is listed with its date and time. Live shows the date chips and the full filter sheet (HIST-D5, fixed 2026-12-09).
6. Given `Bill Payment` is tapped on a card, then Bill Payment opens for that order (BILL-D2 fixed).

## Platform notes

### POS API

`OrderController::getOrderHistoryLive` (`orderHistoryRequest`) → `OrderService::getOrderHistoryLive`.

### Data — MySQL

Read only.

### POS app

`orderHistory/OrderHistory.tsx`, `useOrderHistory`, `fetchOrderHistory` (`orders/orderHistoryLive`; on Live it sends the same body as History, `toOrderHistoryPayload`, and reads `pagination` — since 2026-12-09, HIST-D5), `OrderHistoryCard` (`orderDateTime`); `openBillForOrder` opens Bill Payment.

### Super-admin panel

None.

### Integrations

None.

## Configuration

Server timezone UTC (`config/app.php`).

## Out of scope

- Taking the payment — BILL.

## Open questions

- None open. Related decisions: HIST-D1 (fixed), HIST-D2 (fixed; replaced by HIST-D5), HIST-D3 (fixed), HIST-D5 (fixed).
