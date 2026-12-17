# Frontend gap analysis

The gaps between the POS Lite specs, the POS app, and the frontend scope asked for in the 2026-12-02 brief, with what this change does about each. For the product owner, developers and QA.

> **Compared:** the specs at commit `71a27a7` (branch `backend`, 2026-12-02); the app `POS_APP` (branch `kot`, v1.0.7, commit `191faee`); the API `backend\laravel-pos-api-dev` (route and service checks only). The API and database were used only to understand the frontend's dependencies. No code was changed.

## 1. Verdict

The existing specs are **project-specific**, not generic. Each of the 19 features was written from the real code. The `ui-ux.md` files quote screen text verbatim, and the test cases use real fixtures, endpoints and messages. Known faults are tracked as numbered decisions with a status (*To fix* / *Accepted* / *Fixed*). Only `conventions.md` and the `features/template/` skeleton are generic.

The frontend was already well covered. The gaps are:

1. **Drift**: app changes made after the last re-sync (2026-11-24) that no spec describes. The biggest is the force-update screen (2026-12-01). See §2.
2. **Cross-cutting app behaviour** that no single feature owned: role navigation, the connection banner, error handling, How to Setup. Now specified as FE-01 … FE-05.
3. **Server faults** that leave whole frontend workflows empty: kitchen, waiter pick-up, delivery. Already specified as *To fix*; listed in §6 so frontend testers know.
4. **Areas in the brief that the app doesn't have**. Listed in §4, not specified (decided 2026-12-02).

## 2. Drift: app behaviour the specs didn't describe

| # | App change (date) | Spec before this change | Now |
|---|---|---|---|
| D1 | Force-update / version check on start and on return; `X-App-Version` headers; 426 and `SESSION_OUTDATED` handling (2026-12-01) | CFG says the app doesn't call the endpoint; no screen specified | **FE-01** with 10 tester and 13 developer cases. CFG text not changed (FE-Q5) |
| D2 | A failed first check blocks the app, even signed in and offline (2026-12-01) | AUTH-06 AC1: opens "even offline" | **Conflict** raised as FE-Q1; **resolved 2026-12-17 (option a): the block stays; AUTH-06 AC1 changed to match** |
| D3 | Connection banner on every screen (`NetworkSnackbar`) | Mentioned in AUTH and PRN only | **FE-02** |
| D4 | Role menus: owner drawer with collapsible `Setup` and `Analytics`, tablet rail per role, deny-by-default for unknown roles | Role table in `project-overview.md`; drawer paths scattered across features | **FE-03** with the exact menus |
| D5 | How to Setup screen | Not specified | **FE-04** |
| D6 | Shared error handling, no-reply texts, idempotency keys, failed-call log sheet | Spread over ORD, BILL, AUTH decisions; the log sheet nowhere | **FE-05** |
| D7 | API base URL `https://lite.whizeats.com/api` | `project-overview.md` says `https://pos.wizardcomm.org/api` | FE-Q10 |
| D8 | Zone and table info added to cart and orders (2026-12-01) | ORD-D2 marked fixed on 2026-11-24 | Consistent: no action |
| D9 | Folder paths in `CLAUDE.md` / `project-overview.md` | `D:\whizeats_Lite_Spec\…`, `C:\xampp82\…` | Different on this machine: FE-Q11 |

Checked and found **consistent** with the app: printer kinds (Wi-Fi, Sunmi, USB), customer display, the `channelCode` filters, KOT grouping and held items, the bill arithmetic, IMPEX card disabled, chef landing on KOT, validation messages in every `ui-ux.md`.

## 3. Brief checklist: coverage

| Area in the brief | In the app? | Covered by | Gap |
|---|---|---|---|
| Login / logout, session | Yes | AUTH-01 … 06, FE-01, FE-05 | FE-Q1 |
| Token expiration | No: tokens never expire (X-D3, accepted) | AUTH-06 | §4 |
| Unauthorized access | Yes: 401 handling, and the X-D2 403 states since 2026-12-02 (AUTH-D2 fixed) | AUTH-06, FE-05 | — |
| Role-based screens | Yes, menus only | FE-03 | Server X-D1 |
| User profile and settings | Restaurant profile yes; staff self-profile no | RST, STAFF, AUTH-04 | §4 |
| Restaurant profile, details, business settings | Yes | RST-01, RST-02 | — |
| Tax configuration | One rate | RST-02, BILL | FE-Q8 |
| Currency and language | ₹ and English, fixed | Platform decisions | — |
| Item / category listing, search | Yes | ORD-02, MENU | — |
| Item availability | Active / inactive only | ORD-02-T09 | No stock (§4) |
| Item customisation | One note per KOT only | ORD-02 | §4 |
| Quantity, cart, price calculation | Yes | ORD-02, BILL-01 | Server trusts prices (ORD-D1) |
| Discounts, taxes, round-off | Yes (bill-level) | BILL-01 | Per-item: §4 |
| Bill generation | Yes | BILL-01 | — |
| Dine-in, takeaway, room service | Yes | ORD | — |
| Delivery | Board only; no in-app delivery order (DLV-D4) | DLV | Board empty until DLV-D1 |
| Table selection, zone management | Yes | ORD-01, TBL | — |
| Order creation | Yes | ORD-02, ORD-03 | — |
| Order editing / cancellation | **No** | — | §4 |
| Order history, order status | Yes | HIST, ORD-04 | — |
| KOT creation, item selection, grouping, multiple KOTs | Yes | ORD-02, ORD-03 | — |
| KOT printing, reprint | Print and reprint while the card is open; no reprint from history | PRN-03 | §4 |
| KOT status | Yes (kitchen stages) | KITCH | Empty until KITCH-D1 |
| Bill preview, payment methods, confirmation, receipt | Yes | BILL, PRN | — |
| Printer selection, connection status, failure, reprint | Yes | PRN-01 … 03 | PRN-D1 / D2 / D4 |
| Reports (Lite reports; replaced the Dashboard 2026-12-09) | Yes (owner) | LRP | LRP-D1 … D13 fixed; D14 … D18 accepted |
| Inventory | **No** | — | §4 |
| Staff management | Yes | STAFF | — |
| Table management | Yes | TBL, ROOM | — |
| Settings | Yes | RST, PRN | — |
| Loading / empty / error / success states | Yes | each `ui-ux.md`, [03 §3](../Frontend-Specifications/04-App-Shell-Navigation-and-Errors/README.md#states-every-screen-must-handle), FE-05 | — |
| Offline behaviour | Banner only | FE-02 | FE-Q14 |
| Responsive UI | Phone and tablet layouts | FE-03, every `ui-ux.md` | — |

## 4. Requested areas that the app does not have

Recorded only, as decided on 2026-12-02. Nothing here is a requirement. Each needs a decision (FE-Q13) and its own feature spec.

| Area | What exists today | Notes |
|---|---|---|
| Item variants / modifiers / add-ons | `menu_item_variants` table, unused; one price per item | Would touch MENU, ORD, BILL, prints |
| Item-level notes | One note per KOT | — |
| Inventory / stock | None | — |
| Order editing (change or remove a sent line) | None; held items can be changed before sending | — |
| Order cancellation | None; a chef can reject a KOT (KITCH-02) | — |
| KOT reprint from history | Bills can be reprinted from History; KOTs can't | — |
| Per-item tax, CGST / SGST split | One rate per bill; the bill shows it as equal SGST and CGST rows at half the rate (FE-06, 2026-12-09) | Per-item tax; CGST and SGST are not stored (FE-Q21) |
| Card / wallet payments, refunds, voids | Cash and UPI only; void and refund out of scope | — |
| Multi-language POS app | English only (platform decision) | — |
| Token expiry | Never (X-D3, accepted) | — |
| Staff self-service profile | Own row in User Management; PIN change only when forced | — |
| Offline ordering | Banner only; branch `offline_dev` exists | FE-Q14 |
| Delivery orders started in the app | Not possible (DLV-D4, accepted) | — |
| Bluetooth printers, several printers | Out of scope (PRN) | — |

## 5. Security gaps that the frontend cannot close

The app hides screens, sends menu prices and computes totals, but anyone with a token can call the API directly. These hold only once the server is fixed. All are already *To fix* decisions. Their cases are in [Security-and-Negative-Test-Cases.md](../Frontend-Test-Cases/Security-and-Negative-Test-Cases.md).

| Gap | Decision | Frontend effect |
|---|---|---|
| No role checks: a waiter or chef token can call owner endpoints; role is editable on the device | X-D1 | Role menus are convenience only (FE-03-D02) |
| ~~Switched-off users and restaurants keep working~~ | X-D2 / AUTH-D2 | Closed 2026-12-02: fixed on the server and in the app, which signs them out (or shows Pending approval) |
| Server trusts item names, prices and order totals | ORD-D1, BILL-D1 | A modified client or direct call can set any price or total |
| Foreign keys of another restaurant accepted | X-D8 | Isolation cases fail |
| `Idempotency-Key` ignored: duplicate KOTs and payments on retry | ORD-D4, BILL-D3 | The app reuses keys correctly; the server must honour them |
| Exception text in 500 replies | X-D5 | The app hides it on screen but logs it to the sheet (FE-Q9) |
| Version gate is client-side only and fails open on a non-JSON reply | — (FE-Q3) | Old or patched builds can still call the API |
| Error-log secret compiled into the app | — (FE-Q9) | Anyone with the APK can write to the sheet |

## 6. Server faults that empty whole frontend workflows

Frontend testers will see these screens empty or not working, through no fault of the app:

| Workflow | Screen | Decision | Checked 2026-12-02 |
|---|---|---|---|
| Kitchen: see and move KOTs | Kitchen Orders | KITCH-D1 | Still present: `pending-kots` selects the raw `k.kotId`; `update-status` updates `where kotId = <hex>` |
| Waiter pick-up | Ready Orders | WAIT-D1 (with KITCH-D1) | Depends on KITCH-D1 |
| Delivery board | Delivery Orders | DLV-D1 / D2 / D3 | Not checked in code; spec says empty |
| Chef / waiter dashboards | Dashboards | KITCH-D3 / WAIT-D3 | Figures wrong |
| Reports | Reports (was the Owner Dashboard) | LRP-D1 … D13 (RPT-D1 … D3 before) | Fixed 2026-12-09 |

## 7. Test coverage gaps found

| Gap | Action in this change |
|---|---|
| No tester cases for the version check, banner, role menus, How to Setup, error handling | Added FE-01 … FE-05 (40 tester, 27 developer) |
| No developer cases for faked server replies (non-JSON, 426, `SESSION_OUTDATED`, dropped replies) | Added in FE-01 and FE-05 |
| No cross-module (end-to-end) flows | Added 13 E2E flows |
| CFG has no tester cases | FE-01 covers the screen (FE-Q5 to move it) |
| BILL-03 has no tester cases | Covered through HIST-02 and PRN-03 reprints; none added |
| IMPEX has no tester cases | Correct while the card is disabled (IMPEX-D1) |
| No priorities on any case | Added by rule ([README](../Frontend-Test-Cases/README.md#priority-rule)) |
| Duplicate ID `AUTH-04-T11`; two AUTH rows with an unescaped `\|` that breaks the table | Flagged and escaped in the copies; feature files not changed (FE-Q20) |
