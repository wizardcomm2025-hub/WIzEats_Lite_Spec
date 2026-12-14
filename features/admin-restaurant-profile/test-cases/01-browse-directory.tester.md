# 01 — Browse the restaurant directory — tester cases

Use case: [01-browse-directory.md](../01-browse-directory.md). Screen text: [ui-ux.md §3](../ui-ux.md#3-restaurant-directory). Fixtures: [README.md](./README.md#fixtures).

Signed in as ADM-1, desktop browser.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| ARP-01-T01 | AC1, AC10, AC11 | REST-30 | Open `/admin`; go to page 2. | Page 1: 25 rows, `01`–`25`, footer `Showing 1 to 25 of 30 results`. Page 2: 5 rows numbered `26`–`30`. REST-LEG absent. No chevron, no details row, no `View Analytics`. |
| ARP-01-T02 | AC2 | REST-A paid today 1:10 PM, REST-B paid 3 Dec 2:27 PM, REST-OFF no paid order | Open `/admin`. | `LAST ORDER ↓` header; REST-A `Today, 1:10 PM` above REST-B `3 Dec, 2:27 PM`; REST-OFF near the end with `No orders yet`. |
| ARP-01-T03 | AC3, AC4 | REST-MANY (REST-P pending, REST-OFF inactive) | Read the counts; click `Pending approval`; click it again. | Counts match the fixture. After the first click only REST-P is listed, with `Accept` / `Reject`. After the second, all rows. |
| ARP-01-T04 | AC5, AC6 | REST-30; a restaurant on page 2 | On page 1, search its owner's name; then search its full ID in upper case with dashes. | Both searches list that restaurant alone. |
| ARP-01-T05 | AC7, AC9 | REST-A | Hover the ID; click the owner cell of REST-A's row. | Hover shows the full ID; the short form is `<first 8>…<last 4>`. The click opens REST-A's profile on `Sales Summary`. |
| ARP-01-T06 | AC8, alt Accept | REST-A, REST-P | Click REST-A's copy icon and paste into a text field; on REST-P click `Accept`. | The pasted text is the full 32-character ID, and the page stays. `Accept` approves REST-P as in ONB-03, and the row does not open. |
| ARP-01-T07 | Alt: name sort, no match, long address | REST-MANY; one address of 4 lines | Click `RESTAURANT` twice; search `zzzz`; hover the long address. | A → Z, then Z → A. `No restaurants found`. The address shows 2 lines, and the full text on hover. |
| ARP-01-T08 | AC12, AC13, AC15, alt Cancel / filtered | REST-A active; note the counts | Click REST-A's switch and click `Cancel`; click it again and press `Esc`; click it a third time and click `Turn off`. Then open the `Inactive` count. | After `Cancel` and `Esc` REST-A stays `Active` and no row opens. After `Turn off`: `<REST-A name> is now Inactive.`, the switch is grey with `Inactive`, `Active` −1, `Inactive` +1, approval unchanged, and REST-A is listed under `Inactive`. |
| ARP-01-T09 | AC13, AC14, alt Turn on | T08 done; OWN-A has the app | As OWN-A use the app; then click REST-A's switch, click `Turn on`, and sign in to the app again. | While off the app shows `Your restaurant is inactive.` After `Turn on`: `<REST-A name> is now Active.`, and OWN-A can use the app. |
