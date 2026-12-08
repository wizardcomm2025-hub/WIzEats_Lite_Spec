# 02 — Open a restaurant's profile — tester cases

Use case: [02-open-restaurant-profile.md](../02-open-restaurant-profile.md). Screen text: [ui-ux.md §4–5](../ui-ux.md#4-profile-header-every-tab). Fixtures: [README.md](./README.md#fixtures).

Signed in as ADM-1.

| ID | Covers | Precondition | Steps | Expected |
|---|---|---|---|---|
| ARP-02-T01 | AC1 | REST-A | Click REST-A's row in the directory. | The URL ends `/reports/sales-summary`; the `Reports` tab is underlined; `Sales Summary` is selected in the list; the browser tab title is REST-A's name. |
| ARP-02-T02 | AC2 | REST-A with GST and FSSAI; Takeaway and Delivery on, Room Service off, KOT on | Read the header. | `WhizEats Lite` label, `Active`, `Approved`; owner · phone · address; `GST <n>` `FSSAI <n>` `ID <short>`; chips `Dine In`, `Takeaway`, `Delivery`, `KOT on`; no `Room Service` chip. |
| ARP-02-T03 | AC3 | REST-A with FSSAI cleared (Settings) | Read the header. | `FSSAI` `Not added` in grey with an amber warning icon. |
| ARP-02-T04 | AC4, AC5 | REST-A: 2 orders paid this month, ₹1,050.00 in total, the last 5 days ago at 2:27 PM | Read *At a glance*; then pick `7 days` on the report. | `5 days ago` with the date and `2:27 PM`; hover shows the exact time; `2`; `₹1,050.00`; `USERS` with `1 owner · <n> staff`. Changing the range doesn't change these. |
| ARP-02-T05 | AC6 | REST-A with ORDER-LIVE and ORDER-STALE; 4 users | Read the tab bar. | `Order History` `2 live`; `Users` `4`. |
| ARP-02-T06 | AC7, alt pending | REST-P | Open its profile; click `Accept`. | Chip `Pending approval`; `GST not added` and `FSSAI not added` with warning icons; banner `Awaiting approval. Check GST and FSSAI before approving.`; Reports shows `No reports yet` / `Reports will appear once this restaurant is approved and takes its first order.` After `Accept`: chip `Approved`, no banner. |
| ARP-02-T07 | AC8 | REST-A | Open an old bookmark `/admin/analytics/<REST-A>?filter=30days`. | The profile opens on Sales Summary with `30 days` active. |
| ARP-02-T08 | AC9, AC10, back link | REST-A; directory filtered to `Active` on page 1 | Visit each tab; scroll a long report; click `← All restaurants`. | The header and tab bar are identical on every tab, and the tab bar stays at the top while scrolling. The back link returns to the directory with `Active` still filtered. |
