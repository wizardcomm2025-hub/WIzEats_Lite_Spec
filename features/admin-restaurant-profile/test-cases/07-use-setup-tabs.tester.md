# 07 — Use the Menu, Tables & Zones and Users tabs — tester cases

Use case: [07-use-setup-tabs.md](../07-use-setup-tabs.md). Screen text: [ui-ux.md §8–10](../ui-ux.md#8-menu-tab). Fixtures: [README.md](./README.md#fixtures). The dialogs' own cases are in MENU-03, TBL-03 and STAFF-04.

Signed in as ADM-1, REST-A's profile.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| ARP-07-T01 | AC1 | MENU-A | Open `Menu`. | `Categories` selected; `3 categories · 6 items`; rows show `4 items`, `2 items`, `0 items` with Visible switches. |
| ARP-07-T02 | AC2 | MENU-A | `Items` → `Category: C1` → search part of one C1 item's name. | 4 items, then only the match. |
| ARP-07-T03 | AC3 | ZONES-A | `Tables & Zones` → `Tables`. | A `Main Hall` card `2 tables · 8 seats` with tiles `T1` / `4 seats`, `T2` / `4 seats`; `Balcony` `0 tables · 0 seats` · `No tables in this zone`. |
| ARP-07-T04 | AC4 | ZONES-A | Read the zone cards. | The second `Main Hall` shows as `Main Hall (2)`. |
| ARP-07-T05 | AC5 | REST-A users | Open `Users`. | The owner is row 1, its switch on and greyed out, with `Owner, always active`; role chips `Owner`, `Waiter`, `Chef`. |
| ARP-07-T06 | AC6 | WTR-A active | Turn WTR-A's switch off and confirm as STAFF-04 does. | Saved as in STAFF-04; WTR-A can't use the app (AUTH). |
| ARP-07-T07 | AC7 | MENU-A | `Items`, `Category: C1`; edit an item's price; save. | Back on `Items` with `C1` still selected; the new price shows. |
| ARP-07-T08 | AC8 | `?range=30d` from Reports | Open each of the three tabs; return to `Reports`. | No date chips and no Download on the three tabs; Reports reopens on `30 days`. |
