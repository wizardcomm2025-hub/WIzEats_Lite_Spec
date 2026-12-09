# Existing vs required specifications (frontend)

Module by module: what the existing specs already give the frontend, how they compare with the app, and what was added. Use it to judge the review at a glance. The reasons are in [Frontend-Gap-Analysis.md](./Frontend-Gap-Analysis.md).

> Specs at commit `71a27a7`; app `POS_APP` branch `kot`, v1.0.7; checked 2026-12-02.

**Columns:** *Matches app*: the existing spec agrees with the app code (✓ yes, ◐ mostly, ✗ no). *Generic?*: whether any part reads as generic POS text rather than this app (none found). *Server-dependent*: *To fix* decisions that block or change what the frontend shows.

| Module | Existing spec | Matches app | Generic? | Missing for the frontend | Needs correction | Server-dependent | Needs clarification | Added in this change |
|---|---|---|---|---|---|---|---|---|
| App start / version | CFG (developer only) | ✗: says the app doesn't call it | No | Screen, flows, tester cases | CFG README text (not changed; FE-Q5) | 426 / `SESSION_OUTDATED` not sent | FE-Q1 … Q4 | FE-01 (10 T, 13 D) |
| Authentication | AUTH-01 … 07 | ◐: AC1 of AUTH-06 conflicts with FE-01 offline | No | — | AUTH-06 AC1 vs FE-01 (FE-Q1) | X-D2 (403 states), X-D9 | FE-Q1 | Copied 66 T / 84 D (AUTH-07 left out) |
| Onboarding | ONB-01 … 04 | ✓ | No | — | — | ONB-D1 / D2 | — | Copied ONB-01, 02 |
| Restaurant settings | RST-01 … 03 | ✓ | No | Tax-rate check in the form | — | RST-D3 … D6 | FE-Q8 | Copied RST-01, 02 |
| Staff | STAFF-01 … 04 | ✓ | No | — | — | X-D1, STAFF-D2 / D3 | FE-Q12 | Copied STAFF-01 … 03 |
| Zones and tables | TBL-01 … 03 | ✓ | No | — | — | TBL-D2 … D5, X-D8 | — | Copied TBL-01, 02 |
| Floors and rooms | ROOM-01, 02 | ✓ | No | Capacity ≥ 1 in the form (target ROOM-D3) | — | ROOM-D2 … D6 | — | Copied |
| Menu | MENU-01 … 04 | ✓ | No | Price range check in the form | — | MENU-D3 … D6 | FE-Q8 | Copied MENU-01, 02 |
| Import / export | IMPEX-01 | ✓ (card disabled) | No | — (no UI) | — | IMPEX-D2 / D3 | — | Not copied (API only) |
| Ordering and KOT | ORD-01 … 04 | ✓ | No | — | — | ORD-D1, D3, D4, D5 | — | Copied |
| Kitchen | KITCH-01 … 03 | ✓ | No | — | — | **KITCH-D1 (still in the backend)**, D2, D3 | — | Copied |
| Waiter pick-up | WAIT-01 … 03 | ✓ | No | — | — | WAIT-D1 … D3 | — | Copied |
| Delivery | DLV-01, 02 | ✓ | No | — | — | DLV-D1 … D3 | — | Copied |
| Billing and payment | BILL-01 … 03 | ✓ | No | — | — | BILL-D1, D3 | — | Copied |
| Order history | HIST-01 … 03 | ✓ | No | — | — | HIST-D2 … D4 (fixed 2026-12-07; HIST-D2 app 2026-12-09); HIST-D5 (server and app 2026-12-09) | — | Copied |
| Reports | LRP-01 … 09 (replaced RPT-01 … 03 on 2026-12-09) | ✓ | No | — | — | LRP-D1 … D13 (fixed in code 2026-12-09); LRP-D14 … D18 accepted | — | Copied |
| Printing | PRN-01 … 03 | ✓ (Wi-Fi, Sunmi, USB) | No | — | — | none (device only) | — | Copied |
| Public QR order | PUB-01 … 03 | n/a: no app screen | No | — | — | X-D10 | — | Not copied |
| Super-admin panel | ADM + panel use cases | n/a: web panel | No | — | — | ADM-D2 | — | Not copied |
| **App shell / role navigation** | Role table in `project-overview.md` only | ◐: owner drawer layout not written down | No | Exact menus per role and device; tablet panel | — | X-D1 | FE-Q6, FE-Q12 | **FE-03** (12 T, 3 D) |
| **Connection banner** | Mentions only | — | — | Whole behaviour | — | — | FE-Q14, FE-Q17 | **FE-02** (7 T) |
| **How to Setup** | None | — | — | Whole screen | — | — | FE-Q7 | **FE-04** (5 T) |
| **Error handling** | Per feature (ORD, BILL, AUTH) | ✓ where written | No | One app-wide rule set, log sheet | — | X-D5, ORD-D4, BILL-D3 | FE-Q9, Q15, Q16 | **FE-05** (6 T, 11 D) |
| **Architecture, workflows, API map** | Spread over `project-overview.md`, `POS_APP/CLAUDE.md` | ✓ | No | One frontend view | Base URL (FE-Q10), paths (FE-Q11) | — | FE-Q10, Q11, Q19 | **00 architecture + one file per screen feature (01–19)** in Frontend-Specifications |
| **End-to-end flows** | None | — | — | Cross-module flows | — | Several (see each flow) | — | **13 E2E flows** |

## Totals

| | Before | After |
|---|---|---|
| Frontend use cases with a spec | 44 (in scope) | 49 (+ FE-01 … 05) |
| Tester cases in scope | 356 | 396 (+40 FE), plus 13 E2E flows |
| Developer cases in scope | 552 | 579 (+27 FE) |
| Open frontend questions | 0 | 20 (FE-Q1 … FE-Q20) |
| Existing feature files changed | — | **0**. Only `README.md` and `CLAUDE.md` got pointers to the new folders |
