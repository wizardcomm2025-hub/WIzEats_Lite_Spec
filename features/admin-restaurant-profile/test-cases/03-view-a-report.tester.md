# 03 — View a report — tester cases

Use case: [03-view-a-report.md](../03-view-a-report.md). Screen text: [ui-ux.md §6, §12](../ui-ux.md#6-reports-tab). Fixtures: [README.md](./README.md#fixtures).

Signed in as ADM-1, on REST-A's profile. The figures of each report follow the Lite Reports Spec (ARP-Q1); these cases check the admin behaviour.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| ARP-03-T01 | AC1 | ORDER-PAID today | Open the Reports tab with no range in the URL. | `Sales Summary`; `Today` chip filled; the line `<Day D Mon YYYY> · 1 paid order`. |
| ARP-03-T02 | AC2 | Paid orders in the last 30 days | Click `30 days`; pick `Tax Report`; open `Users`; back to `Reports`. | `30 days` stays active on each step; the URL keeps `range=30d`. |
| ARP-03-T03 | AC3, alt single day | PAID-AT(2026-11-02 14:00 IST) | `Custom` → click 1 Nov, then 4 Nov → `Apply`; reload. Then `Custom` → click 2 Nov twice → `Apply`. | The picker reads `Custom range · 1 Nov – 4 Nov 2026` and `4 days selected. Click one date twice for a single day.` After the reload, the same range. Single day: line `Mon 2 Nov 2026 · 1 paid order`. |
| ARP-03-T04 | AC4, AC5 | ORDER-PAID and ORDER-LIVE today | Read Sales Summary on `Today`; sign in to the app as OWN-A and read the dashboard for `Today`. | `TOTAL ORDERS` `1`, `TOTAL REVENUE` `₹525.00`; the owner's dashboard shows the same two numbers. |
| ARP-03-T05 | AC6 | CH-ALL | Open `Order Channel Report` on `Today`. | Four rows with the colour dots (Dine In orange, Takeaway near-black, Delivery blue, Room Service purple); the legend is to the right of the donut, not over it; the centre shows the total and `orders`. |
| ARP-03-T06 | AC7 | CH-OFF | `Today`, then `Yesterday` (no orders yesterday). | `Today`: Delivery still listed. `Yesterday`: the empty state (no Delivery row). |
| ARP-03-T07 | AC8, AC12 | CH-ALL plus a paid order of ₹1,23,456 (by SQL) | Read Sales Summary and Order Channel. | `TABLE TURNOVER` with the sub-line `Dine In · <n> orders, <t> tables`; the Turnover column filled on the Dine In row only; revenue shows Indian grouping, e.g. `₹1,23,981.00`. |
| ARP-03-T08 | AC9 | ITEMS-60 | Open `Item-wise Sales Report`; go to page 2; search one item's name. | 50 rows on page 1, page numbers `1` `2`; 10 rows on page 2; the search leaves the matching row. |
| ARP-03-T09 | AC10 | No paid orders today | Open Sales Summary on `Today`. | `No paid orders in this period` with the date; `Download PDF` disabled (faded). |
| ARP-03-T10 | AC11 | REST-P | Open the Reports tab. | `No reports yet` / `Reports will appear once this restaurant is approved and takes its first order.` |
| ARP-03-T11 | Alt: loading, error | REST-A; ask a developer to make the report fail | Open a report; click `Retry` after the failure is removed. | Skeleton bars while loading, with the report list clickable. On failure: `Couldn't load this report` / `Check the connection and try again.` / `Retry`. Retry loads the report. |
| ARP-03-T12 | AC13 | KZC-DAY | Open `KOT Report` (above `Tax Report` in the list) on `Today`; click a row; download the CSV. | `4 KOTs`, the unpaid order's KOT tagged `Open`, no Status column; the ticket shows items and note and has no Print button; the CSV has no Status column. |
| ARP-03-T13 | AC14 | KZC-DAY | Open `Zone/Table Wise Report`, then `Cash Report`. | Main Hall (open) with 2 orders and ₹1,050.00, an idle table greyed; Cash shows ₹1,425.00 / ₹175.00 / ₹1,250.00 / 3, the green matching line, the Split tag on the split order. |
| ARP-03-T14 | AC15 | KZC-DAY | Open Sales Summary. | A `Cash box` card after Revenue Breakdown with the same three figures and `Cash Report ›`. |
