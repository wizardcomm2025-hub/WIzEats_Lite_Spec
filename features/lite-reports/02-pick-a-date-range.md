# 02 — Pick a date range (common report page)

## Summary

Every report page works the same way. It has a header with the report name and a download button, the date chips taken from Order History, a line stating the active range and the number of counted orders, and the same loading, empty and error states. This use case covers that shared behaviour. Each report's body is in 03–08.

## Prerequisites

- **Backend:** each report endpoint takes `from` and `to` ([api-contract.md → Common parameters](./api-contract.md#common-parameters)).
- **Data:** counted orders ([data-model.md → Counting rules](./data-model.md#counting-rules)).
- **Depends on:** [01](./01-open-reports-list.md). The date-range picker and the `Updating…` banner come from [HIST](../order-history/README.md).

## Actors & preconditions

- **Actor:** the owner.
- **Trigger:** opening any report, or tapping a chip.
- **Preconditions:** signed in as the owner.

## Main flow

1. The first report of a session opens on `Today`; a later report opens on the range already chosen (LRP-D21, fixed in the app 2026-12-15). The header shows a back arrow, the report name and the download button.
2. Under the chips, the range line reads `<from> – <to> · <n> orders`. For a single day it reads `<d Mon yyyy> · <n> orders` (for example `4 Nov 2026 · 8 orders`). One order reads `1 order`.
3. The owner taps `7 days`, `15 days` or `30 days`. The range becomes today and the 6, 14 or 29 days before it (IST), and the page reloads with the `Updating…` banner.
4. The owner taps `Custom`. The date-range picker opens. A single day is picked as the same start and end date. The chosen range applies on confirm.
5. The app sends `from` and `to` (IST dates) to the report's endpoint and shows the result.
6. Pulling down reloads the same range.
7. Money shows as `₹1,23,456.00` and counts have no decimals (LRP-D9).

## Alternative flows

- **No counted orders.** The body shows the empty state `No paid orders in this period` with the range repeated, and the download button is disabled (40 % opacity). The empty state is centred in the space below the chips.
- **Offline or server error.** The body shows `Couldn't load this report` with `Retry`. Pull to refresh still works.
- **Only live orders in the range.** These are not counted, so the empty state shows.
- **A half-picked Custom range.** As in Order History: the toast `Pick both a start and an end date.`
- **Dates after today, `from` after `to`, a range longer than 366 days.** Decided 2026-12-09 (LRP-Q7): the picker doesn't allow them, and the API returns 422.
- **Switching reports (phone or tablet).** *Built (LRP-D21, fixed in the app 2026-12-15):* the chosen range (chip or `Custom` dates) is shared by all reports. The next report opens on it with one request, and a change on any report applies to all; `View report ›` links and tablet row taps carry no range of their own. It is kept in memory while the app is open: a restart or sign-out goes back to `Today`, a kept preset follows the current day, and `Custom` stays as its dates. This is the spec's own proposal and is not yet confirmed (LRP-Q12).
  - *Original text (history):* "The document doesn't say whether the chosen range is kept across reports. *Assumed:* each report opens on `Today`, the stated default. *Built (2026-12-09):* each report opens on `Today`, with one request. A `View report ›` link keeps the current range." This is what the app did until 2026-12-14.
- **Waiter, chef, no token.** The API refuses with 403 or 401 ([api-contract.md](./api-contract.md#common-parameters)).

## Acceptance criteria

1. Given the first report opened in a session, when it opens, then `Today` is active and the range line shows today's date and the number of counted orders.
2. Given chips, then they read `Today`, `7 days`, `15 days`, `30 days`, `Custom`, and there is no `Yesterday`.
3. Given `7 days` on 8 Dec 2026, then the range line starts `2 Dec – 8 Dec 2026`.
4. Given Custom with 7 Dec as both start and end date, then the range line reads `7 Dec 2026 · <n> orders`, and the report covers 7 Dec only.
5. Given a range with paid orders and a live order, then `<n>` counts the paid orders only.
6. Given a range with no paid orders, then `No paid orders in this period` shows with the range, and the download button is disabled.
7. Given the network is off, when a chip is tapped, then `Couldn't load this report` with `Retry` shows. With the network back, `Retry` loads the report.
8. Given ₹123456 of revenue, then it shows `₹1,23,456.00`.
9. Given a waiter's token, when a report endpoint is called, then 403 `You do not have permission to perform this action`.
10. **(LRP-D21)** Given the owner picks `7 days` on the Tax Report, when they open the Discount Report, then `7 days` is active there and its range line shows the same dates.
11. **(LRP-D21)** Given a `Custom` range of 1–4 Nov on one report, when another report is opened, then it shows 1–4 Nov, and the chip `Custom` is active.
12. **(LRP-D21)** Given a range kept from another report, when a report opens, then exactly one request is sent for it, with the kept `from` and `to`; none with `Today` first.
13. **(LRP-D21)** Given any report, when the range is changed there and the owner goes back and opens a different report, then the new range shows there too.
14. **(LRP-D22)** Given any report, then every tappable item of it is in [ui-ux.md §3a](./ui-ux.md#3a-tappable-items) and shows its cue (the Discount order row, the Cash payment row and the KOT title: a blue dotted-underlined label, LRP-Q13; no pressed state is built); a KPI card, a plain table row and the range line show no cue and do nothing when tapped.
15. **(LRP-D22, not built)** Given a chart, then a one-line hint under it says what a tap does. *(Waiting for the product owner, LRP-Q13: the app has no hints.)*

## Platform notes

### POS API

Every report endpoint validates `from` / `to` the same way and is owner only ([api-contract.md](./api-contract.md#common-parameters)).

### Data — MySQL

IST days are converted to UTC bounds on `orders.created_at` (LRP-D3).

### POS app

**LRP-D21 (to fix):** the selected range is held once for all reports, not per report page. One shared page template: the header, chips, range line and states ([ui-ux.md §3–§4](./ui-ux.md#3-report-page-template)), built in `reports/components/ReportView.tsx`. The first load shows skeleton bars. Number formatting in one helper (LRP-D9).

### Super-admin panel

Not affected. ARP's range also has `Yesterday` (ARP-D2), which is an admin difference.

### Integrations

None.

## Configuration

None.

## Out of scope

- Any filter other than the date.

## Open questions

- LRP-Q1 (which time counts), LRP-Q4 (business day), LRP-Q7 (range limits), LRP-Q8 (first load), **LRP-Q12** (how long the shared range is kept) and **LRP-Q13** (the look of the tappable cue). See the [README](./README.md#cross-cutting-open-questions).
