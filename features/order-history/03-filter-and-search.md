# 03 — Filter and search

## Summary

Staff narrow either tab by date range, channel and payment mode (filter sheet and quick date chips) and search by order number or amount. Since 2026-11-18 the channel filter works (HIST-D1 fixed). Since 2026-12-09 both the History and Live APIs apply all four (HIST-D5, server; Live ignored dates and payment mode from 2026-12-07 to 2026-12-09). Since 2026-12-09 the app shows only the channel filter on Live (HIST-D2, app).

## Prerequisites

- **Backend:** both history endpoints — [api-contract.md](./api-contract.md#request-fields-both-endpoints)

## Actors & preconditions

- **Actor:** owner or waiter.
- **Preconditions:** Order History open.

## Main flow

1. **Date chips** under the search box: `Today`, `7 days`, `15 days`, `30 days`. The filter sheet adds `Custom` with a calendar; a custom range needs both ends (`Pick both a start and an end date.` otherwise). History only: on Live the label `All running orders` takes their place, and the date-range summary under the bar is hidden (HIST-D2, since 2026-12-09).
2. **Filter sheet:** `Order Channel` (`All Channels` + each active channel), payment mode (`All`, `Cash`, `UPI`, one at a time), date range, a `Showing …` summary, `Reset`, `Apply`. The `Filters` button shows how many are on. `Reset` returns to Today / all channels / all modes. On Live (since 2026-12-09, HIST-D2) the sheet has only `Order Channel`, its subtitle is `Narrow the running orders by channel.`, the count covers the channel only, and `Reset` clears the channel and keeps History's dates and payment mode.
3. **Search:** `Search by order number or amount`; `#`, `₹` and `,` are removed and spaces collapsed before sending.
4. Any change empties both tabs and reloads the visible one from page 1.
5. The server applies:
   - **dates** — whole IST days, both tabs (Live since 2026-12-09, HIST-D5);
   - **channel** — the channel's code, both tabs;
   - **payment mode** — History only: orders with a completed payment of that type;
   - **search** — both tabs (Live since 2026-12-07): `orderNumber LIKE %text%`, or `grandTotal = text` when numeric.

## Alternative flows

- **Channel picked.** Only that channel's orders, on both tabs.
- **Unknown channel code** (API). 422 `The selected channel code is invalid.`
- **`endDate` before `startDate`** (API). 422 `The end date field must be a date after or equal to start date.`
- **Only one date sent** (API). The date filter is skipped.
- **`paymentType` other than CASH / UPI** (API). 422 `The selected payment type is invalid.`

## Acceptance criteria

1. Given ORDER-PAID (number `CODE-A/7`, grand total 525.00), when History is searched for `#7` or `₹525`, then it is found; searching `CODE-B` finds nothing.
2. Given Live with a running order numbered `CODE-A/8`, when `#8` is searched, then it stays listed; when `zzz` is searched, then the Live list is empty (since 2026-12-07, HIST-D2).
3. Given the channel `Takeaway` is applied, then only Takeaway orders show, on both tabs (HIST-D1 fixed); `Reset` brings back all.
4. Given `UPI` is picked on History and ORDER-PAID was paid in CASH, then it is hidden.

## Platform notes

### POS API

`orderHistoryRequest` rules; filters in `OrderService::getOrderHistory` / `getOrderHistoryLive`.

### Data — MySQL

Read only.

### POS app

`OrderHistoryFilterBar`, `OrderHistoryFilterSheet` (both take `isLive` — HIST-D2, since 2026-12-09), `orderHistory.filters.ts` (`channelFilterCode` — the channel's `channelCode`, `toOrderHistoryPayload`, `normalizeOrderSearch`), `DateRangeCalendar`.

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- Report-style totals — RPT.

## Open questions

- None open. Related decisions: HIST-D1 (fixed), HIST-D2 (fixed).
