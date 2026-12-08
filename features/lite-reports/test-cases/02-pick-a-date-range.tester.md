# 02 — Pick a date range — tester cases

Use case: [02-pick-a-date-range.md](../02-pick-a-date-range.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-02-T01 | AC1, AC2 | DAY-A | Open Sales Summary. | Chips `Today` (active), `7 days`, `15 days`, `30 days`, `Custom`; no `Yesterday`. Range line `8 Dec 2026 · 3 orders`. |
| LRP-02-T02 | AC3 | DAY-A | Tap `7 days`. | `Updating…` shows; range line `2 Dec – 8 Dec 2026 · 3 orders`. |
| LRP-02-T03 | AC4 | DAY-A and two paid orders on 7 Dec | `Custom`, pick 7 Dec as start and end, confirm. | Range line `7 Dec 2026 · 2 orders`; DAY-A's orders are not counted. |
| LRP-02-T04 | AC5 | DAY-A (has ORDER-LIVE) | Read the range line on `Today`. | `3 orders`; the live order is not counted. |
| LRP-02-T05 | AC6 | No paid orders today | Open the Tax Report. | `No paid orders in this period` with today's date; the download button is faded and does nothing. |
| LRP-02-T06 | AC7 | DAY-A | Turn on airplane mode, tap `7 days`; turn it off, tap `Retry`. | `Couldn't load this report` with `Retry`; then the report loads. |
| LRP-02-T07 | AC8 | Paid orders totalling ₹1,23,456 today (by SQL) | Open Sales Summary. | `₹1,23,456.00`. |
