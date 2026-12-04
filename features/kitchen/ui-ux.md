# Kitchen (chef) — UI / UX

Screen text exactly as in the code on 2026-11-11; re-checked in `POS_APP-kot` 2026-11-24 (unchanged). Only the parts testers check are listed.

## 1. Chef shell

| Part | Content |
|---|---|
| After sign-in | Opens **Kitchen Orders** (role `chef` in any case) |
| Footer | All buttons greyed out (half opacity); tapping does nothing |
| Drawer | Section `Kitchen`: `KOT`, `Dashboard` |

## 2. Kitchen Orders

| Part | Content |
|---|---|
| Title | `Kitchen Orders` · `Manage and track food preparation` · flame icon |
| Tabs | `New` · `Preparing` · `Completed` · `Ready` — no count badges (always 0) |
| Loading (tab change) | `Loading KOTs...` |
| Empty / failed list | `No Orders Here` · `No orders in this section. Pull down to refresh.` |
| Refresh | Pull down; also automatic every 15 s while open and in the foreground |

### KOT card (shown since 2026-12-04 — KITCH-D1 server part fixed)

| Part | Content |
|---|---|
| Title | `KOT #<kotNumber>` (the hex ID only if the number is missing — KITCH-D1, since 2026-12-04) · status pill (`Pending` blue, `Preparing` amber, `Rejected` red, `Completed` accent, `Ready` green) · `Just now` / `<n>m ago` / `<h>h <m>m ago` |
| Place | `Zone : <zone>  <table>`, or `Room: <room>`, or `N/A` (Takeaway / Delivery) |
| Items | quantity bubble + item name, one row per line |
| Note | `📝 <note>` when there is one |
| Pending | `Reject` (red) and `Accept` |
| Preparing / Completed | `Mark Completed` / `Mark Ready` with an arrow |
| Ready | no button |
| While sending | spinner on the tapped button; all buttons disabled, other cards dimmed |
| After success | the card leaves the tab |
| On failure | nothing shown; the card stays |

## 3. Chef dashboard

| Part | Content |
|---|---|
| Header | `Hello, <name>!` · `Here's your performance summary` · `Today's Overview` · `CHEF-<userId hex>` |
| Cards (role `chef` in any letter case — KITCH-D3, since 2026-12-04) | `Received` · `Accepted` · `Rejected` |
| Loading | `Loading your dashboard...` |
| Refresh | Pull down |
