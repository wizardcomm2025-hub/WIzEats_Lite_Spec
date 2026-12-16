# Order history

**Order History** has two tabs. **Live** lists orders still running (in progress or billed, not paid), each with a `Bill Payment` button. **History** lists paid orders with their payments, page by page, and can reprint a saved bill. Both share a filter sheet (channel, payment mode, date range) and a search box.

The spec records today's behaviour plus targets (re-synced 2026-11-24 against API commit d54d6c8 and `POS_APP-kot`; updated 2026-12-07 for API commit `c3ad05f` and 2026-12-09 for `POS_APP` commit `a5a9a11`, branch `dev_spec`). Since 2026-11-18 the channel filter works by channel code (HIST-D1 fixed), History is sorted by time and shows `Paid` / `Partial` / `Unpaid`, and — with payment working in the app (BILL-D2) — History fills with paid orders. Since 2026-12-07 both lists are owner and waiter only, Live lists every running order with search and its time, History loads payments as rows and names the room and floor (HIST-D3, HIST-D4 fixed; HIST-D2 fixed on the server). Since 2026-12-09 the app's Live tab drops the date chips and payment mode and shows each order's date and time (HIST-D2, app). HIST has no *To fix* left.

**Feature code:** `HIST` (test IDs `HIST-01-T01`, `HIST-02-D04`, …)

## Use cases

| # | Use case | Actor | Tester file | Developer file |
|---|---|---|---|---|
| 01 | [See live orders](./01-see-live-orders.md) | Owner, waiter (enforced since 2026-12-07 — HIST-D3) | [tester](./test-cases/01-see-live-orders.tester.md) | [developer](./test-cases/01-see-live-orders.developer.md) |
| 02 | [See past orders](./02-see-past-orders.md) | same | [tester](./test-cases/02-see-past-orders.tester.md) | [developer](./test-cases/02-see-past-orders.developer.md) |
| 03 | [Filter and search](./03-filter-and-search.md) | same | [tester](./test-cases/03-filter-and-search.tester.md) | [developer](./test-cases/03-filter-and-search.developer.md) |

## Key concepts

- **Live order** — `orderStatus` 0 (in progress) or 1 (bill generated).
- **Past order** — `orderStatus` 2 (fulfilled / paid).
- **Filters** — date range (default `Today`; presets 7 / 15 / 30 days; custom), one order channel (sent as its `channelCode`, e.g. `TAKEAWAY`), one payment mode (`CASH` / `UPI`). All are sent on every request. Live takes the same parameters as History and applies all of them (since 2026-12-09, HIST-D5, server; it replaced the 2026-12-07 rule that Live ignored dates, payment mode and paging). Since 2026-12-09 the app sends them on Live too and shows the same date chips and filter sheet on both tabs (HIST-D5, app).
- **Search** — text with `#`, `₹` and `,` stripped; matched on the server.

## Documents

- [data-model.md](./data-model.md) · [api-contract.md](./api-contract.md) · [ui-ux.md](./ui-ux.md) · [test-cases/README.md](./test-cases/README.md) · [developer-guide.html](./developer-guide.html)
- Implementation: `laravel-pos-api/api/specs/order-history/` (created with the first plan)

## Depends on

- **ORD** — the orders and lines. **BILL** — bills and payments; the Live `Bill Payment` button opens Bill Payment (BILL-D2 fixed).
- **ORD 01** — the channel list used by the filter sheet.
- **PRN** — `Print Bill No. <n>` on a past order.

## Decisions

Statuses per [conventions.md → Decision status](../../conventions.md#decision-status), set 2026-11-24. Cross-cutting items: [project-overview.md → Known gaps and targets](../../project-overview.md#known-gaps-and-targets).

| ID | Status | Short | Tests |
|---|---|---|---|
| HIST-D1 | **Fixed in code 2026-11-18** (and in the app) | Channel filter always failed | 01-D05, 03-D04; 03-T03, 03-T04 |
| HIST-D2 | **Fixed in code 2026-12-07 (server) / 2026-12-09 (app); replaced by HIST-D5 on 2026-12-09, except search on Live and the card's date and time** | Live tab: date-bound (UTC), ignored search, no time | 01-D09, 01-D10; 03-T02 |
| HIST-D6 | **To fix** (new 2026-12-16, asked by the product owner) | In the History tab's expanded card, `Tax` and `Discount` show their percentage: `Tax (<n>%)`, `Discount (<n>%)` | 02-T06 |
| HIST-D5 | **Fixed in code 2026-12-09 (server and app)** | Live takes the same params and row shape as History | 01-D01, 01-D02, 01-D03; 01-T05 |
| HIST-D3 | **Fixed in code 2026-12-07** (sorting 2026-11-18; with X-D1) | Any role; payments rebuilt from joined text | 01-D07, 02-D06, 02-D07, 02-D11 |
| HIST-D4 | **Fixed in code 2026-12-07** (new 2026-12-02) | History rows name the table and zone but not the room and floor | 02-D13 |
| AUTH-D2 (inherited) | Fixed in code 2026-12-02 (X-D2) | Switched-off / unapproved callers are refused (403) | 01-D08, 02-D08 |

- **HIST-D1 — Fixed in code 2026-11-18 and in the app.** The request field is now `channelCode` (`nullable|string|exists:order_channels,channelCode`); both lists filter on `order_channels.channelCode` (upper-cased); the app sends the channel's code (`DINE_IN`, `TAKEAWAY`, `ROOM_SERVICE`, `DELIVERY`). An unknown code → 422 `The selected channel code is invalid.`
- **Also changed 2026-11-18 (History):** sorted newest first by `created_at` (it was the random `orderId`); the total counts distinct orders; `paymentStatus` is worked out from the completed payments — `Paid` when Σ(received − change) ≥ grand total − 0.01, `Partial` when something was paid, else `Unpaid`; IDs are produced as hex in SQL.
- **HIST-D6 — To fix (new 2026-12-16, asked by the product owner).** *Today:* the expanded History card shows `Discount (<n>%)` (per [02](./02-see-past-orders.md)) and a plain `Tax` line with only the amount. *Target:* **the expanded card of a paid order shows the percentage on both lines.**
  - **`Tax (<n>%)`:** `<n>` is the rate the order was billed at (`orders.taxPercent`; for example `Tax (5%)` for ₹25.00 on ₹500.00). *Proposed format:* up to 2 decimals with trailing zeros trimmed (`5%`, `2.5%`, `12%`); a 0 % order shows `Tax (0%)`.
  - **`Discount (<n>%)`:** the same label as Bill Payment since 2026-12-14 ([billing ui-ux](../billing/ui-ux.md)): always a percentage; a % discount as typed (`Discount (10%)`); an amount (₹) discount as its share of the subtotal (₹52 off ₹500 → `Discount (10.4%)`). Whether the History card already does this for amount discounts was not reported (HIST-Q1).
  - **Amounts stay.** Each line keeps its amount (`Tax ₹25.00`, `Discount −₹50.00`); the percentage is added to the label.
  - **Not asked, so not changed:** the `Live` tab's expanded card (it shows the discount and the note that tax is added when the bill is generated), Bill Payment, and the printed bill.
  - **Layers:** POS app; and the API too if the History row does not carry the rate (HIST-Q1).
  - **Tests:** HIST-02-T06 asserts it and carries `Fails until HIST-D6 is fixed`.
- **HIST-D5 — Fixed in code 2026-12-09 (server, not committed yet; app, `POS_APP` commit `25d6a1e`, branch `dev_spec`).** The owner asked that Live work like History. `POST /api/orders/orderHistoryLive` now takes the same body as `/orderHistory` (`startDate` + `endDate`, `channelCode`, `search`, `paymentType`, `page`, `perPage`; same validation) and runs the same code with one difference: it lists running orders (`orderStatus` 0 or 1) instead of paid ones. It applies the IST-day date filter, the payment-mode filter and paging, and replies with `pagination` and History's row shape (`payments`, `tableName`, `zoneName`, `roomName`, `floorName`, `bill`, `kots`, `orderDateTime`). `paymentStatus` is `Unpaid` for a running order with no completed payment (an order not billed yet has a grand total of 0 and would otherwise read `Paid`), `Partial` when something was paid, `Paid` when covered. Only message strings differ (`Live order history retrieved successfully`). *Consequence:* a running order from an earlier day no longer shows under `Today` — the HIST-D2 (2026-11-24) complaint returns by design, since the owner chose this; the app may send a wider range. *Now (app):* the Live tab works like History. It shows the date chips (default `Today`), the full filter sheet (`Order Channel`, `Payment Mode`, `Date Range`; subtitle `Narrow the list by channel and date range.`) and, when a filter is on, the applied-filter row with the range pill. `Reset` returns to `Today` with no channel and no payment mode. The Live request sends the same body as History: `page`, `perPage`, `search`, `paymentType`, `startDate` / `endDate`, and `channelCode` when one is chosen. Live reads `pagination` and loads more on scroll. Removed: the `All running orders` label, the channel-only sheet (`Narrow the running orders by channel.`) and the channel-only `Reset` (HIST-D2's app part). Kept: the Live card subtitle with the date and time from `orderDateTime`. *Consequences (the owner's choice):* a running order from an earlier day doesn't show under `Today` on Live; picking a payment mode on Live usually shows no orders, because a running order has no completed payment yet. Tests: 01-D01, 01-D02, 01-D03; 01-T05.
- **HIST-D2 — Fixed in code 2026-12-07 (server, API commit `c3ad05f`) / 2026-12-09 (app, `POS_APP` commit `a5a9a11`, branch `dev_spec`). Replaced by HIST-D5 on 2026-12-09 (server and app), except search on Live and the card's date and time, which stay.** Live always lists **every** running order of the restaurant (status 0 / 1), whatever `startDate` / `endDate` say; the channel filter and `search` apply (the same matching as History, through a shared helper); `paymentType` and paging don't apply; each row adds `orderDateTime` (IST, `YYYY-MM-DD HH:MM:SS`, as in History). *App (2026-12-09, `a5a9a11`; replaced the same day by HIST-D5, `25d6a1e`):* the Live tab hid the date chips and shows `All running orders` in their place, without the date-range summary; its filter sheet has only `Order Channel` (subtitle `Narrow the running orders by channel.`); the filter count and `Reset` cover the channel only, and `Reset` keeps History's dates and payment mode. The Live request sends `page`, `perPage`, `search`, `paymentType: null` and `channelCode` (only when one is chosen), and no `startDate` / `endDate`. The Live card subtitle shows the date and time from `orderDateTime` (e.g. `Dine In · 1 item · 02/Dec/2026 11:23 AM`) — the app already read it; it shows since the server sends it. History is unchanged ([ui-ux](./ui-ux.md)). Tests: 01-T05 (rewritten for HIST-D5 on 2026-12-09). Still accepted: a billed order's Live card shows the subtotal labelled `Sub Total`.
- **HIST-D3 — Fixed in code 2026-12-07 (API commit `c3ad05f`); sorting fixed 2026-11-18.** Both lists are owner and waiter only (`role:owner,waiter`, X-D1: a chef gets 403 `You do not have permission to perform this action`); History loads the page's COMPLETED payments as rows in one query, grouped per order (no `type:received:change` text joining, so no garbling and no 1024-character cut-off). The controllers' catches answer the fixed bodies (`Failed to retrieve order history` / `Failed to retrieve live order history`, no exception text — X-D5). Still accepted: search is `LIKE %text%` on the order number (wildcards not escaped) or an exact grand total; each History row runs its own bill and KOT queries (≤ 100 rows a page).
- **Inherited:** BILL-D2 fixed (the Live `Bill Payment` button opens the bill); ORD-D3 (fixed in code 2026-12-04, server and app — customer fields); AUTH-D2 (fixed in code 2026-12-02, X-D2); AUTH-D5 / X-D5.
- **HIST-D4 — Fixed in code 2026-12-07 (API commit `c3ad05f`; new 2026-12-02).** History rows carry `tableName` and `zoneName` (since 2026-12-01) and `roomName` and `floorName` (`null` without a room). Live is unchanged. The app doesn't show these fields (not required). Tests: 02-D13.

Original decision texts (history):

- **HIST-D5 (2026-12-09, server):** *Fixed on the server; app to follow.* The app still hid the date chips and payment mode on Live and did not read `pagination` for Live. It sent no `startDate` / `endDate` on Live, so Live still listed every running order.
- **HIST-D2 (2026-12-07 text, fixed part replaced 2026-12-09 by HIST-D5):** *Partly fixed: server fixed; app part to fix.* The Live tab should hide the date chips and the payment-mode filter, and the Live card subtitle should add the date and time.
- **HIST-D2 (2026-11-24):** *To fix.* Live ignores `search`, `paymentType`, `page` and `perPage`, filters on UTC days, so a running order from an earlier day (or created 00:00–05:29 IST) doesn't show under `Today`, and its rows have no time.
- **HIST-D3 (2026-11-24):** *To fix.* Any role reads both lists; History rebuilds payments from joined `type:received:change` text.
- **HIST-D4 (2026-12-02):** *To fix.* History rows have `tableName` and `zoneName` but nothing about the room; a Room Service order gets `null`.

- **HIST-D1 (2026-11-11):** The channel filter always fails.
  - The app sends a channel code: `Dine In` 0, `Takeaway` 1, `Room Service` 2, `Delivery` 3, or the channel's own ID for any other name.
  - The server's rule for `orderChannelId` is `integer` + `exists` against the binary channel IDs:
    - codes 1, 2 and 3 → 422 `The selected order channel id is invalid.`;
    - code 0 passes, because MySQL compares the binary IDs as numbers and most read as 0. The service then runs `hex2bin("0")`, which fails: 500 `Failed to retrieve order history` (History) or `Failed to retrieve live order history` (Live);
    - a real hex channel ID → 422 `The order channel id field must be an integer.`
  - The app shows the error as a toast and keeps an empty list until the filter is reset.

  Accepted.
- **HIST-D2 (2026-11-11):** The two tabs behave differently.
  - **Live:**
    - ignores `search`, `paymentType`, `page` and `perPage`, and returns every matching running order in one reply;
    - its date filter uses UTC days on the creation time, so `Today` covers orders created 05:30 IST today to 05:29 IST tomorrow;
    - an unpaid order from an earlier day doesn't appear under `Today`;
    - rows carry no time and no bill, so the card shows `Sub Total` even for a billed order (with the `Bill generated` tag).
  - **History:**
    - lists only paid orders, which the app can't create today (BILL-D2), so it is empty in practice;
    - its date filter treats the dates as IST.

  Accepted.
- **HIST-D3 (2026-11-11):**
  - Both lists are sorted by `orderId`, a random GUID, not by time, so the order of rows and pages is arbitrary.
  - Search matches any part of the order number (`LIKE %text%`), or an exact grand total when the text is numeric.
  - Payment details are rebuilt from `type:received:change` text joined with `|`, so a `paymentType` containing `:` or `|` (possible — BILL-D1) garbles them. MySQL's default `GROUP_CONCAT` length of 1024 can cut off long lists.
  - Any role, chef included, can read both lists through the API.
  - Each History row runs its own bill and KOT queries (up to 100 rows a page).

  Accepted risk.
- **Inherited (2026-11-11):** BILL-D2 (the Live `Bill Payment` button never opens the bill), ORD-D3 (no customer fields), AUTH-D2, AUTH-D5.

## Cross-cutting open questions

- **HIST-Q1: Where the History card gets the tax rate, and the discount label (new 2026-12-16, HIST-D6; needs backend and app confirmation).** The API contract does not list the fields of a history row, so it is not known whether the row returns the order's `taxPercent`. *If not,* an additive field `taxPercent` (the order's saved rate) is needed on `orderHistory`; the app must not use today's restaurant setting, because an order keeps the rate it was billed at (LRP-D12). Also not reported: whether the History card already shows `Discount (<n>%)` for an amount discount, as Bill Payment does. Also open: should the `Live` tab's expanded card show the percentages too? *Proposal:* not asked, so no. **Open.**

## Feature-wide out of scope

- Billing and payment — BILL. Printing — PRN. Sales reports — RPT.
