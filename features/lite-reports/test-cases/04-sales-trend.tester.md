# 04 — View the Sales Trend Report — tester cases

Use case: [04-sales-trend.md](../04-sales-trend.md). Screen text: [ui-ux.md](../ui-ux.md). Fixtures: [README.md](./README.md#fixtures).

Signed in as OWN-A on REST-A unless stated.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| LRP-04-T01 | AC1 | DAY-A | Open Sales Trend, tap `7 days`. | `Daily` active; `Monthly` faded and not tappable. `Weekly` is also faded (it needs 8 days; LRP-Q7, decided 2026-12-09). |
| LRP-04-T02 | AC2 | DAY-A | Tap `15 days`. | `Monthly` faded; `Weekly` tappable. |
| LRP-04-T03 | AC3 | DAY-A | `Today`. | No toggle; both charts show one centred value (`₹1,928.00`, `3`) with `8 Dec 2026` under it, no axes. |
| LRP-04-T04 | AC4 | Paid orders on 31 Oct, 5 Nov and 12 Nov 2026 | Custom 31 Oct – 14 Nov, `Weekly`. | Periods `31 Oct–1 Nov`, `2–8 Nov`, `9–14 Nov`, one order each. |
| LRP-04-T05 | AC5, AC8 | DAY-A, `7 days`, `Daily` | Read the table. | 7 rows `Wed 2` … `Tue 8`; Orders sum to 3 and Revenue to ₹1,928.00, matching the totals above the charts; today's AOV ₹642.67. |
| LRP-04-T06 | AC6, AC7 | DAY-A, `7 days` | Tap today's dot, then today's bar, then outside. | Tooltip `Tue 8` `₹1,928.00` and the dot fills blue; then `Tue 8` `3` and the bar turns solid orange (the first tooltip closes); tapping outside closes it. |
