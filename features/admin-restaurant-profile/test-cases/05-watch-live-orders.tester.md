# 05 — Watch live orders — tester cases

Use case: [05-watch-live-orders.md](../05-watch-live-orders.md). Screen text: [ui-ux.md §7](../ui-ux.md#7-order-history-tab). Fixtures: [README.md](./README.md#fixtures).

Signed in as ADM-1, REST-A's profile → `Order History`.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| ARP-05-T01 | AC1 | ORDER-LIVE (today), ORDER-STALE (2 days ago) | Open the tab. | `Live Orders` is selected; ORDER-STALE is the first row, ORDER-LIVE the second; each number shows its date (`<number> · <D Mon>`). |
| ARP-05-T02 | AC2 | As T01 | Read the stale row and the banner. | `Open 2 days` in amber; banner `1 order has been open for more than 12 hours. They may need closing in the app.`; `OLDEST OPEN` `2 days` with ORDER-STALE's number. |
| ARP-05-T03 | AC3 | ORDER-PAID today too | Look for ORDER-PAID. | Not in Live Orders; it is in `History`. |
| ARP-05-T04 | AC4 | ORDER-STALE on table T1, a second live Dine In order on T2, ORDER-LIVE Takeaway; 7 tables | Read the summary. | `LIVE ORDERS` `3` / `2 Dine In · 1 Takeaway`; `AMOUNT SO FAR` the sum, `Before tax`; `TABLES IN USE` `2 of 7` with the zone split. |
| ARP-05-T05 | AC5 | As T04 | Click `Takeaway`, then `All`. | Only ORDER-LIVE, then all three; chip counts `All 3`, `Dine In 2`, `Takeaway 1` unchanged. |
| ARP-05-T06 | AC6 | As T04 | Click ORDER-STALE. | Panel `RUNNING ORDER`, `Live · unpaid`, `Dine In`; Table with seats; `Taken by`; `Opened`; `Open for`; items `qty × price`; `Amount so far`; `Before discount and tax. The bill is worked out when payment is collected in the app.`; lock note `View only. Collect payment, edit items, cancel and print happen in the WhizEats Lite app, not here.`; no buttons besides `×`. |
| ARP-05-T07 | AC7 | ORDER-LIVE listed | In the app, pay ORDER-LIVE; wait up to 30 s (or click `Refresh`). | ORDER-LIVE leaves the list; the tab's live count drops by one; `Updated <time>` changes. |
| ARP-05-T08 | AC8 | — | Look at the page. | No date chips and no Download on Live Orders. |
| ARP-05-T09 | AC9 | No live orders | Open the tab. | `No live orders right now`. |
