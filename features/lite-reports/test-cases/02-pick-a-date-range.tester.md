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
| LRP-02-T08 | AC10 | DAY-A | Phone. Open Tax Report, tap `7 days`, go back, open Discount Report. | `7 days` is active on the Discount Report; the range line is `2 Dec – 8 Dec 2026 · …`, the same as on the Tax Report. |
| LRP-02-T09 | AC11 | DAY-A and two paid orders on 7 Dec | Open Day-wise, `Custom` 1–4 Nov, confirm. Go back, open Item-wise. | `Custom` is active; the range line reads `1 Nov – 4 Nov 2026 · …`. |
| LRP-02-T10 | AC12 | Tablet; the app's requests visible (API log or a proxy) | Tap `15 days` on one report; tap another report in the list. | One request for the new report with the 15-day `from` and `to`; none with `Today` first. |
| LRP-02-T11 | AC13 | DAY-A | Open Tax Report (kept `7 days`), tap `30 days`; open Sales Summary, then Payment Mode. | Both show `30 days` active, with the same range line. The open question LRP-Q12 (how long it is kept) is not tested. |
| LRP-02-T12 | AC14; **partly passing** (the three blue labelled rows pass; chart cues are T13) | DAY-A with a discount, a KOT and a cash payment | Open every report in turn. For each item in [ui-ux.md §3a](../ui-ux.md#3a-tappable-items), look at it without tapping, then tap it. Then look at a KPI card and a plain table row. | Every listed item shows its cue and does what the table says: the Discount order row, the Cash payment row and the KOT title as a blue dotted-underlined label; the others as a chevron, turning chevron, link or button (charts excepted: T13). No pressed state is built (not tested). KPI cards, Zone/Table rows and plain rows show no cue and do nothing. KPI cards and plain rows show no cue and do nothing. |
| LRP-02-T13 | AC15; **Fails until LRP-D22 is fixed** | DAY-A | Open Sales Trend and the Order Channel Report; read under each chart. Tap a bar, a dot and a slice. | A one-line hint under each chart (texts per LRP-Q13); the tap gives the tooltip or highlight described. |
