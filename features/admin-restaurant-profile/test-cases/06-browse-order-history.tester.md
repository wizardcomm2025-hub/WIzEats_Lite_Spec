# 06 — Browse order history — tester cases

Use case: [06-browse-order-history.md](../06-browse-order-history.md). Screen text: [ui-ux.md §7](../ui-ux.md#7-order-history-tab). Fixtures: [README.md](./README.md#fixtures).

Signed in as ADM-1, REST-A's profile → `Order History` → `History`.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| ARP-06-T01 | AC1 | ORDER-PAID and ORDER-LIVE today | Open History on `Today`. | Intro `Closed orders in the period: paid and cancelled`; `Paid` selected; only ORDER-PAID listed; sub-tab `History 1`. |
| ARP-06-T02 | AC2 | ORDERS-30P | Open History on `Today`. | 25 rows, newest first; `Showing 1 to 25 of 30 results`; page `2` has 5. |
| ARP-06-T03 | AC3 | ORDER-ZERO | Find it. | `₹0.00`, a grey `₹0 bill` tag, `Paid`. |
| ARP-06-T04 | AC4 | ORDER-DUP within `30 days` | Pick `30 days`; search the shared number. | Two rows, each `<number> · <D Mon>` with different dates; the search lists both. |
| ARP-06-T05 | AC5 | ORDER-PAID | Search its full order ID in lower case. | ORDER-PAID alone. |
| ARP-06-T06 | AC6, AC10 | ORDER-DISC | Click it; press Esc. | Panel `ORDER DETAIL`, number and date, `Paid` and channel chips, `Order ID`, `Date and time`, `Table`, `Waiter`, items, then `Gross sales`, `Discount`, `Taxable value`, `CGST (…)`, `SGST (…)`, `Rounding`, `Total`, then `Paid by …`. Esc closes it. |
| ARP-06-T07 | AC7 | ORDER-SPLIT | Find it; click it. | The Payment column reads `Split`. Panel cash and UPI parts: Blocked: ARP-Q2. |
| ARP-06-T08 | AC8 | ORDERS-30P; search one number | `Download CSV`. | The file has a header and one row (the match); money as plain numbers. |
| ARP-06-T09 | AC9 | Paid orders this week | On Reports pick `7 days`; open Order History → `History`. | `7 days` is active. |
| ARP-06-T10 | Alt: Cancelled / All | — | Click `Cancelled`, then `All`. | Blocked: ARP-Q11. |
