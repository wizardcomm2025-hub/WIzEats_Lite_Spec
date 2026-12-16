# Order history — UI / UX

Screen text exactly as in the code on 2026-11-11; re-checked in `POS_APP-kot` 2026-11-24. Only the parts testers check are listed.

## 1. Screen

| Part | Content |
|---|---|
| Entry | Phone drawer `Order History`; tablet rail `Orders` (owner, waiter) |
| Tabs | `Live` · `History`, each with the server's count |
| Search | `Search by order number or amount` |
| Date chips | Both tabs: `Today` · `7 days` · `15 days` · `30 days`. When a filter is on, a row under the bar shows `<n> order(s) ·`, the range pill (and channel and payment pills when set) and `Reset`, which returns to `Today` with no channel and no payment mode (Live since 2026-12-09, HIST-D5; it replaced HIST-D2's `All running orders` label) |
| Filters button | badge with the number of active filters |
| Errors | Toast with the server's message, or `Failed to fetch orders` |
| Empty Live | `No Live Orders` · `Orders still awaiting payment will show up here. Pull down to refresh.` |
| Empty History | `No Past Orders` · `Settled and closed orders will appear here. Pull down to refresh.` |
| Paging | `Load More` / automatic at the end of the list (both tabs; Live since 2026-12-09) |
| Tablet | List on the left, the selected order's details beside it |

## 2. Order card

| Part | Live | History |
|---|---|---|
| Title | `Order No. <number>` · `Pending` (amber) · `Bill generated` for a billed order | `Order No. <number>` · `Paid` (green) (or the server's `Partial` / `Unpaid`) |
| Subtitle | `<channel> · <n> item(s) · <dd/Mon/yyyy hh:mm AM/PM>`, from `orderDateTime` (e.g. `Dine In · 1 item · 02/Dec/2026 11:23 AM`; HIST-D2) | `<channel> · <n> item(s) · <dd/Mon/yyyy hh:mm AM/PM>` |
| Total | `₹<subTotal>` `Sub Total` (accepted, also for a billed order) | `₹<grandTotal>` `Grand Total` |
| Expanded | lines (`ITEM` / `AMOUNT`, price × quantity), `Discount`, `Tax and round-off are added when the bill is generated.` | payment chips (`CASH`, `UPI`; amounts when split), lines, `Sub Total`, `Discount (<n>%)`, `Tax (<n>%)` *(HIST-D6, to fix)*, `Round Off` (signed), `Change Returned`, `Grand Total`, `Print Bill No. <n>` (PRN) |
| Button | `Bill Payment` → `Loading Bill…`, then Bill Payment (BILL-D2 fixed) | — |

## 3. Filter sheet

| Part | Content |
|---|---|
| Channel | `Order Channel`: `All Channels`, then each active channel |
| Payment | `Payment Mode`: `All`, `Cash`, `UPI` (one at a time); both tabs (Live since 2026-12-09) |
| Dates | `Today`, `Last 7 days`, `Last 15 days`, `Last 30 days`, `Custom` (calendar); both tabs (Live since 2026-12-09) |
| On Live | The same sheet as History, subtitle `Narrow the list by channel and date range.` (since 2026-12-09, HIST-D5). HIST-D2's channel-only sheet (`Narrow the running orders by channel.`) was removed |
| Footer | `Showing <summary>` · `Reset` · `Apply` |
| Half-picked custom range | Toast `Pick both a start and an end date.` |
