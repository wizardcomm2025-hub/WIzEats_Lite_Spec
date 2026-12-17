# Documentation change log (frontend)

Every change to the frontend documents in `Frontend-Specifications/`, `Frontend-Test-Cases/` and `Frontend-Review/`, newest first. Following the folder's rule for spec edits, each entry states what changed and why, the layers affected, whether it's breaking or additive, and the test cases added, updated or removed.

When a feature's test cases change, the copies in `Frontend-Test-Cases/` must be updated in the same change and logged here ([README → Keeping the copies in step](../Frontend-Test-Cases/README.md#keeping-the-copies-in-step)).

---

## 2026-12-17 (latest) — Fixed in the app: `Download as` sheet (LRP-D27), four KPI cards (LRP-D28), version check (FE-Q2, FE-Q22)

**Why.** The POS app (branch `dev_spec`) now builds three items that the spec marked "To fix". Documents only; no app code is changed here. **Additive** (status changes; no new behaviour is added beyond what was already specified). Nothing else from the earlier entries is rewritten.

**1. LRP-D27 — `Download as` sheet: fixed in the app 2026-12-17.** The sheet uses the shared bottom sheet's own `✕` at the top; `Cancel` is removed; `PDF` and `CSV` sit side by side in one row, equal width, each with its file icon; the title `Download as` stays. A tap outside still closes it and nothing is downloaded; the buttons do what they did before. **LRP-Q18 resolved:** the shared sheet's `✕`, the existing button style, no loading state on the buttons. LRP-D18 no longer mentions `Cancel` as current. `features/lite-reports/`: README (decision row and body, LRP-D18, LRP-Q18), `09-download-a-report.md` (step 2, alternative flow, AC19), `ui-ux.md` (§3a sheets row, §4 Download sheet row, §14 Download sheet row), test-cases README.

**2. LRP-D28 — Sales Summary shows four KPI cards: fixed in the app 2026-12-17.** The cards are `TOTAL REVENUE`, `TOTAL ORDERS`, `AVG ORDER VALUE` and `TABLE TURNOVER`. `Items Sold` is the second line of the `TOTAL ORDERS` card (for example `3` with `9 items sold` under it). This is the pairing the spec proposed in LRP-Q19; it is built, and **still not confirmed by the product owner** (LRP-Q19 stays open). The second line is left out when the server sends no `kpi.items_sold`. Four cards fit one row on a tablet and make two rows of two on a phone. `features/lite-reports/`: README (decision row and body, LRP-Q19 note), `03-sales-summary.md` (step 1, step 7, AC11), `ui-ux.md` (§5 KPI-card row), test-cases README.

**3. FE-Q2 and FE-Q22 — version check (FE-01): built in the app 2026-12-17.** The app is outdated only when the installed version is older than `android_p1`; a same or newer build opens normally. Parts are compared as numbers (`1.0.10` is newer than `1.0.9`; `1.0` equals `1.0.0`). The `Update Required` screen reads `Installed v<installed> · Required v<server>` (the wording proposed on 2026-12-17). **FE-Q22 resolved as proposed:** a leading `v` is ignored; only the leading numbers are read (`1.0.0-beta` is read as `1.0.0`); an unreadable or empty `android_p1` opens the app. `Frontend-Specifications/01-App-Start-and-Version-Check/README.md` (steps 2 and 4, alternative flows, AC8, AC9), `Frontend-Review/Open-Questions.md` (FE-Q2 note, FE-Q22 resolved). FE-Q1, FE-Q3 and FE-Q4 are not changed.

**Also changed.** `project-overview.md`: bug-fix index row LRP (D27 and D28 move to the "fixed" column, app 2026-12-17). `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: copies of LRP-03-T08, T09 and LRP-09-T02, T14.

**Open points (recorded, not decided).** HIST-Q1: the History list row has no `taxPercent`; without it the app shows plain `Tax` and no percentage, so HIST-D6 needs a backend field. LRP-Q17: the format of the `requested` text in My Downloads is still unconfirmed. LRP-Q19: the pairing in LRP-D28 is not confirmed.

**Test cases.** Fixed in the app (the `Fails until …` tag removed): LRP-09-T14 (AC19), LRP-03-T09 (AC11), FE-01-D03, FE-01-D14, FE-01-T09 (AC8, AC9). Updated text: LRP-09-T02 (the sheet has `PDF` and `CSV` side by side and a `✕`, no `Cancel`), LRP-03-T08 (where `Items Sold` shows), FE-01-D14 (adds the FE-Q22 cases). Added or removed: none. The counts in the README indexes do not change.

## 2026-12-17 — FE-Q1 resolved: the app does not open offline (option a)

**Why.** The product owner chose on 2026-12-17: keep blocking until the first version check succeeds, also for a signed-in user. **Layers:** documents only; the app already does this. **Breaking** for AUTH-06 AC1 ("even offline" removed). **What changed.** `Frontend-Review/Open-Questions.md` (FE-Q1 resolved), `Frontend-Specifications/01-App-Start-and-Version-Check/README.md` (first-check alternative flow), `Frontend-Specifications/02-Login-and-Session/README.md` (FR-AUTH-06), `features/auth/06-resume-or-end-session.md` (summary, AC1; the old text kept as history), `Frontend-Test-Cases/01-App-Start-and-Version-Check/Tester-UI-Test-Cases.md` (T04 note), `Frontend-Test-Cases/End-to-End-Test-Cases.md` (step 6), `Frontend-Review/Frontend-Gap-Analysis.md` (D2). **Test cases.** Updated (text only): FE-01-T04, E2E step 6. Added or removed: none. The AUTH-06 copies in `Frontend-Test-Cases/02-Login-and-Session` were not searched for the old wording beyond the "even offline" phrase.

## 2026-12-17 — `android_p1` means "minimum required version" (CFG-Q1 for p1)

**Why.** The product owner confirmed on 2026-12-17: most apps stay usable without updating, and only a mandatory ("p1") release forces an update. So `android_p1` is the **minimum required version**, not the latest one. `p2` / `p3` are deferred. The value is changed by hand in the database (no admin-panel field). **Layers:** documents; POS app (screen text). **Additive**; the rule of the entry below (block only when older) is unchanged.

**What changed.** `Frontend-Specifications/01-App-Start-and-Version-Check/README.md` (FE-01 step 2, the screen line `Required v<server>` instead of `Latest v<server>`, configuration note). `features/app-configuration/README.md` (CFG-Q1: p1 resolved, p2/p3 deferred), `data-model.md`. `Frontend-Test-Cases/01-App-Start-and-Version-Check/`: FE-01-D02, D14, T02 (the screen text now `Required v…`). **Not decided:** FE-Q1 (open the app when the first check fails) was asked of the product owner on 2026-12-17 and is still open.

**Test cases.** Updated: FE-01-D02, D14, T02 (text only). Added: none. Removed: none.

## 2026-12-17 — Version check: block only when the installed version is older (FE-Q2 resolved, to build)

**Why.** A screenshot showed `Update Required` with `Installed v1.0.8 · Latest v1.0.7`: a production APK newer than the Play Store version was told to update, as if the user had to downgrade. The product owner decided the rule: the app is outdated only when the installed version is **older** than `android_p1`. **Layers:** POS app only; no API change. **Breaking** for FE-01-D03 and FE-01-T09, which asserted the old exact-match behaviour (they now assert the new rule); additive otherwise.

**What changed.** `Frontend-Specifications/01-App-Start-and-Version-Check/README.md` (FE-01 steps 2–4 with the original text kept as history, alternative flows, AC2, AC8, AC9). `Frontend-Review/Open-Questions.md`: FE-Q2 marked resolved with the answer and date; new FE-Q22 (versions that are not plain numbers). `Frontend-Test-Cases/01-App-Start-and-Version-Check/`: FE-01-D02 (title), D03, T09 (target; `Fails until FE-Q2 is built`), new D14 (numeric comparison; 21 developer cases in row 01). Counts in both README indexes.

**Not changed.** The 426 / `APP_UPDATE_REQUIRED` handling (FE-Q3), iOS (FE-Q4), the first-check failure (FE-Q1). The app code is not in this repository, so the app is not fixed here.

**Test cases.** Added: FE-01-D14. Updated: FE-01-D02, D03, T09. Removed: none.

## 2026-12-17 — Sales Summary: four KPI cards (LRP-D28, to fix)

**Why.** The product owner asked on 2026-12-17 for four KPI cards instead of five on the Sales Summary, because five look poor, with all five figures still shown. **Layers:** POS app only. **Additive** (a layout change; no figure or rule changes). Which two figures share a card was not said; the spec proposes `Items Sold` inside `Total Orders` (LRP-Q19, open).

**What changed.** `features/lite-reports/`: README (LRP-D28 *To fix*, LRP-Q19), `03-sales-summary.md` (step 1, step 7, AC11), `ui-ux.md` (§5), tester case LRP-03-T09, LRP-03-T08 (where `Items Sold` shows), test-cases README. `project-overview.md`: bug-fix index row LRP. `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: LRP-03 row (9 tester cases). `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: copy of LRP-03-T09, T08 text (70 tester cases); counts in both README indexes.

**Test cases.** Added: LRP-03-T09 (`Fails until LRP-D28 is fixed`). Updated: LRP-03-T08. Removed: none.

## 2026-12-17 — `Download as` sheet like the other sheets (LRP-D27, to fix)

**Why.** The product owner asked on 2026-12-17 that every `Download as` sheet (Sales Summary, Payment Mode, Order Channel, Tax) looks like the other bottom sheets: a `✕` at the top, no `Cancel` button, and `PDF` and `CSV` side by side. **Layers:** POS app only. **Additive** (a look change; what the buttons do is unchanged).

**What changed.** `features/lite-reports/`: README (LRP-D27 *To fix*, LRP-Q18; LRP-D18 note), `09-download-a-report.md` (step 2, alternative flow, AC19), `ui-ux.md` (§4, §3a, §14), tester case LRP-09-T14, LRP-09-T02 (the sheet without `Cancel`), test-cases README. `project-overview.md`: bug-fix index row LRP. `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: LRP-09 row (14 tester cases). `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: copy of LRP-09-T14, T02 text (69 tester cases); counts in both README indexes.

**Test cases.** Added: LRP-09-T14 (`Fails until LRP-D27 is fixed`). Updated: LRP-09-T02. Removed: none.

## 2026-12-16 — My Downloads grouped by day (LRP-D26, to fix)

**Why.** The product owner asked on 2026-12-16 that `My Downloads` is broken down by date: today's requests under `Today`, the other days each in their own group. **Layers:** POS app only. **Additive.**

**What changed.** `features/lite-reports/`: README (LRP-D26 *To fix*, LRP-Q17), `09-download-a-report.md` (step 8, AC18), `ui-ux.md` (§4a), tester case LRP-09-T13, test-cases README. `project-overview.md`: bug-fix index row LRP. `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: LRP-09 row (13 tester cases). `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: copy of LRP-09-T13 (68 tester cases); counts in both README indexes.

**Test cases.** Added: LRP-09-T13 (`Fails until LRP-D26 is fixed`). Updated: none. Removed: none.

## 2026-12-16 — KOT Report: channel filter (LRP-D25, to fix)

**Why.** The product owner asked on 2026-12-16 for a channel filter on the KOT Report. **Layers:** API (one optional request field, proposed) and POS app. **Additive:** without the field the report is as today.

**What changed.** `features/lite-reports/`: README (LRP-D25 *To fix*, LRP-Q16), `10-kot-report.md` (flow, alternative flows, AC6, AC7, open questions), `api-contract.md` (KOT extra field), `ui-ux.md` (§12a), tester case LRP-10-T06, developer cases LRP-10-D06 and D07, test-cases README. `project-overview.md`: bug-fix index row LRP. **Not changed:** the panel's KOT report (ARP, not asked). There are no `Frontend-` copies of the LRP-10 cases, so none were updated.

**Test cases.** Added: LRP-10-T06, LRP-10-D06, LRP-10-D07 (`Fails until LRP-D25 is fixed`). Updated: none. Removed: none.

## 2026-12-16 — Tax Report: no percentage in the CGST / SGST headings (LRP-D24, to fix)

**Why.** The product owner asked on 2026-12-16 to remove the percentage in brackets from the CGST and SGST headings of the Tax Report. **Layers:** POS app only. **Breaking** for the one case that asserted `2.5%` (LRP-06-T05, now asserts no percentage); no API change.

**What changed.** `features/lite-reports/`: README (LRP-D24 *To fix*, LRP-Q15), `06` (By tax rate columns, AC5, open questions), `data-model.md` (Tax rates, heading), `ui-ux.md` (§10), tester case LRP-06-T05, `project-overview.md` (bug-fix index). `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: copy of LRP-06-T05. **Not changed:** the Bill Payment receipt's `SGST 2.5%` and `CGST 2.5%` (not asked); the Tax Report's PDF and CSV headings (not reported, LRP-Q15).

**Test cases.** Updated: LRP-06-T05 (`Fails until LRP-D24 is fixed`). Added: none. Removed: none.

## 2026-12-16 — Order History: tax and discount show the percentage (HIST-D6, to fix)

**Why.** The product owner asked on 2026-12-16 that, in the History tab's expanded card, `Tax` and `Discount` show their percentage. **Layers:** POS app; the API too if the history row does not carry the tax rate (HIST-Q1). **Additive:** one new decision and one new case; no existing behaviour changed.

**What changed.**

- `features/order-history/`: README (HIST-D6 *To fix*; open question HIST-Q1, which replaces "None open"), `02` (step 3, AC5, AC6), `ui-ux.md` (§2 card table), tester case HIST-02-T06, test-cases README. `project-overview.md`: bug-fix index row HIST.
- `Frontend-Specifications/11-Order-History/README.md`: HIST-02 row (6 tester cases).
- `Frontend-Test-Cases/11-Order-History/Tester-UI-Test-Cases.md`: new copy HIST-02-T06 (19 tester cases); counts in both README indexes.

**Not decided (HIST-Q1).** Where the tax rate comes from, whether the card already shows the discount percentage for an amount discount, and whether the `Live` tab should do the same.

**Test cases.** Added: HIST-02-T06 (`Fails until HIST-D6 is fixed`). Updated: none. Removed: none.

## 2026-12-16 — Day-wise date also tappable on a tablet (LRP-D23, to fix)

**Why.** The product owner asked on 2026-12-16 that the same tappable date works in the tablet view. **Layers:** POS app only. **Additive.** In `features/lite-reports/`: README (LRP-D23 now covers the tablet; LRP-Q14 (c) resolved, new open point on the tablet's panes), `06` (main flow, alternative flow, AC10), `07`, `ui-ux.md` (§3a, §9), tester case LRP-06-T07, test-cases README. `Frontend-*`: LRP-06 row (7 tester cases), copy of LRP-06-T07 (67 tester cases), counts in both README indexes. **Test cases.** Added: LRP-06-T07 (`Fails until LRP-D23 is fixed`).

## 2026-12-16 — Day-wise date opens Item-wise on that day (LRP-D23, to fix)

**Why.** The product owner asked on 2026-12-16 that, on the Day-wise Sales Report, the date inside an expanded day card is tappable and opens the Item-wise Sales Report for the tapped day. **Layers:** POS app only; the API already takes `from` and `to`. **Additive** (new decision, one new case); no existing behaviour changed.

**What changed.**

- `features/lite-reports/`: README (LRP-D23 *To fix*; open question LRP-Q14; status line), `06` (main flow, alternative flow, AC9, open questions), `07` (trigger, alternative flow, AC8), `ui-ux.md` (§3a row, §9 row), tester case LRP-06-T06, test-cases README. `project-overview.md`: bug-fix index row LRP.
- `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: LRP-06 row (6 tester cases), open questions.
- `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: new copy LRP-06-T06 (66 tester cases); counts in both README indexes.

**Not decided (LRP-Q14).** Whether the one-day view replaces the shared range of LRP-D21, the chips shown on Item-wise, the tablet, days with no orders, and the collapsed card's date.

**Test cases.** Added: LRP-06-T06 (`Fails until LRP-D23 is fixed`). Updated: none. Removed: none.

## 2026-12-15 — App work of 2026-12-15, part 2: LRP-D21, ARP-D23 app part, LRP-D22 (partly), restored download text

**Why.** The app developer reported on 2026-12-15 that LRP-D21 (shared date range) and the Sales Summary's Items Sold and Cash box cards (ARP-D23) are fixed in the app, that LRP-D22 is partly built with a different look from the spec's proposal, and asked to restore the download text that commit `aaf48ff` removed from `features/lite-reports/api-contract.md`. **Layers:** POS app. **Breaking** for the cue proposed in LRP-D22 (blue dotted-underlined label instead of a chevron and pressed fill); otherwise status changes and additive cards.

**What changed.**

- `features/lite-reports/`: README (LRP-D21 *Fixed in code 2026-12-15* with the built behaviour; LRP-D22 *Partly fixed*; LRP-Q12 still open, LRP-Q13 records the chosen look, the resolved Zone/Table and Cash rows, and the open chart-hint question), `01`, `02`, `03` (Items Sold, Cash box, AC9, AC10, alternative flow), `ui-ux.md` (§3a cues, §5 cards), tester and developer cases, test-cases README. `project-overview.md`: bug-fix index row LRP.
- `features/lite-reports/api-contract.md`, `09-download-a-report.md`, README, 09 test cases: checked; the "CSV requests (LRP-D20)" section, Sales Summary `PDF, CSV`, the CSV and `Where` rows and the fallback text are in place (restored in commit `5438718`). Nothing to restore.
- `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: LRP-02 and LRP-03 rows, FR-RPT-01, open questions.
- `Frontend-Test-Cases/12-Owner-Dashboard-Reports/`: tags removed from LRP-02-T08 … T11 and LRP-01-T08; LRP-02-T12 partly passing; new LRP-03-T08 and LRP-03-D05. 65 tester, 47 developer cases; counts in both README indexes.

**Test cases.** Added: LRP-03-T08, LRP-03-D05. Updated: LRP-01-T08, LRP-02-T08 … T12 (tags removed or changed). Removed: none.

## 2026-12-15 — Tappable items in reports show a cue (LRP-D22, to fix)

**Why.** The product owner asked on 2026-12-15 that the user can see which report items are clickable. **Layers:** POS app only. **Additive** (new decision and cases); no existing behaviour changed.

**What changed.**

- `features/lite-reports/`: README (LRP-D22 *To fix*, open question LRP-Q13), `ui-ux.md` (new §3a Tappable items, list row note), `02` (AC14, AC15, open questions), tester cases T12 and T13, test-cases README. `project-overview.md`: bug-fix index row LRP.
- `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: LRP-02 row (13 tester cases).
- `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: new copies LRP-02-T12, T13 (64 tester cases); counts in both README indexes.

**Test cases.** Added: LRP-02-T12, T13 (`Fails until LRP-D22 is fixed`). Updated: none. Removed: none.

**Left as it was.** The Cash report's payment rows open the order sheet in the app; this is now listed but flagged for confirmation (LRP-Q13).

## 2026-12-15 — Shared date range across reports (LRP-D21, to fix)

**Why.** The product owner asked on 2026-12-15 that the date filter (`7 days`, `15 days`, `30 days`, `Custom`) is kept when the owner opens another report; today each report returns to `Today`. **Layers:** POS app only. **Breaking** for the old rule "each report opens on `Today`" (LRP-01-T08 and LRP-01 AC7 changed).

**What changed.**

- `features/lite-reports/`: README (LRP-D21 *To fix*, LRP-D2 opening-range note, new open question LRP-Q12), `01` (step 6, AC7), `02` (step 1, alternative flow, AC1, AC10–AC13, POS app note), `ui-ux.md` (tablet note, opening range), tester cases, test-cases README. `project-overview.md`: bug-fix index row LRP.
- `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: FR-RPT-01 text.
- `Frontend-Test-Cases/12-Owner-Dashboard-Reports/Tester-UI-Test-Cases.md`: LRP-01-T08 re-synced; new LRP-02-T08 … T11 (62 tester cases); counts in both README indexes.

**Test cases.** Added: LRP-02-T08, T09, T10, T11 (all `Fails until LRP-D21 is fixed`). Updated: LRP-01-T08 (now expects the kept range). Removed: none.

## 2026-12-15 — App work of 2026-12-15: background report downloads (LRP-D20, ARP-D21)

**Why.** The app developer reported the `My Downloads` work in `POS_APP` branch `dev_spec` on 2026-12-15 (no commit given). The feature specs were updated first (`features/lite-reports/`, `features/admin-restaurant-profile/README.md`); this entry covers the frontend documents. **Additive** for the new screen and the CSV request; **breaking** for the old Sales Summary rule (PDF only) and for LRP-09-T01, T04, T05, T07, which no longer describe how a CSV is made.

**What changed.**

- `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: new `My Downloads` row, LRP-09 row (12 tester, 8 developer), FR-RPT-02, workflow W11, three API calls, "Waiting on the server" (LRP-Q10 needs backend confirmation) and open questions (LRP-Q10, LRP-Q11).
- `Frontend-Test-Cases/12-Owner-Dashboard-Reports/`: LRP-09-T01, T02, T04, T05, T07 and D01, D02 re-synced; new copies LRP-09-T08 … T12 and D03 … D08. Counts: 58 tester, 46 developer. `Frontend-Test-Cases/README.md` and `Frontend-Specifications/README.md`: row 12 and totals.

**Test cases.** Added: LRP-09-T08, T09, T10, T11, T12; LRP-09-D03, D04, D05, D06, D07, D08. Updated: LRP-09-T01, T02, T04, T05, T07; LRP-09-D01, D02 (the phone CSV is now the fallback). Removed: none.

**Left as it was.** The LRP-09 cases for the three newest reports (KOT, Zone/Table, Cash) have no Frontend copies, as before (LRP-10 … 12).

## 2026-12-14 — App work of 2026-12-14: BILL-D4, BILL-D5, LRP-D19, discount label

**Why.** Frontend work in `POS_APP` branch `dev_spec` on 2026-12-14 (BILL-D4 in commit `e67b138`; the rest not committed yet). The feature specs were updated first (`features/billing/`, `features/lite-reports/`); this entry covers the frontend documents. **Additive**; app only.

**What changed.**

- `Frontend-Specifications/07-Bill-and-Payment/README.md`: BILL-D4 shown as fixed (FR-BILL-03, use-case rows, "Waiting on the server", FE-08 alternative flow); BILL-02 count 8.
- `Frontend-Test-Cases/07-Bill-and-Payment/Tester-UI-Test-Cases.md`: BILL-02-T05–T07 re-synced (tags removed); new copy BILL-02-T08 (discount label); FE-08-T02 untagged. 19 cases. `Frontend-Test-Cases/README.md` and `Frontend-Specifications/README.md`: row 07 and the totals (453 tester).

**Test cases.** Added: BILL-02-T08. Updated: BILL-02-T05, T06, T07, FE-08-T02. Removed: none.

## 2026-12-10 — Paying a bill generated earlier (BILL-D4)

**Why.** Reported 2026-12-10: after `Print Bill` → `Generate` on Bill Payment, the order can't be paid from Order History → `Live` (or from the cart after leaving the page, or on another device): `Bill already generated for this order`; and the discount is offered again. Cause, checked in `POS_APP` commit `5d7d260` and the local API: for a billed order `POST /api/orders/{id}` returns the bill's fields at the top level, the app looks only for `data.bill`, so it sees no saved bill and calls `generateBill` again before paying. Decided with the product owner: the app reads the saved bill (`POST /api/payments/bill/{orderId}`) and pays it as saved; once generated, the discount is fixed everywhere; cancelling or regenerating a bill is out of scope.

**Layers.** POS app (target). API, data: none. **Additive** (new decision and cases); spec text for today's behaviour unchanged.

**What changed.**

- `features/billing/`: README (BILL-D4 *To fix* 2026-12-10, table and entry; ORD dependency note), `01` step 2, `02` (step 2, alternative flow, AC6, AC7, POS app note), `03` (summary, AC4, POS app note), `ui-ux.md` §3 row, `developer-guide.html`, `test-cases/README.md` (status, fixture ORDER-BILLED-10, coverage), new BILL-02-T05–T07 (tagged `Fails until BILL-D4 is fixed`) and BILL-03-D07 (passes today).
- `features/orders/api-contract.md`: note on the billed-order reply (flat bill fields, no discount, tax or round-off).
- `project-overview.md`: bug-fix index row BILL (D4 to fix).
- `Frontend-Specifications/07-Bill-and-Payment/README.md`: FR-BILL-03 text and status, use-case counts, "Waiting on the server" row (nothing needed), FE-08 alternative flow. `Frontend-Specifications/README.md`: row 07.
- `Frontend-Test-Cases/07-Bill-and-Payment/`: copies of BILL-02-T05–T07 and BILL-03-D07 (18 tester, 41 developer); FE-08-T02 part (2) marked as failing until BILL-D4 is fixed. `Frontend-Test-Cases/README.md`: row 07 and totals (590 developer, 452 tester).

**Test cases.** Added: BILL-02-T05, T06, T07; BILL-03-D07. Updated: FE-08-T02 (scenario note). Removed: none.

## 2026-12-10 — Forced logout from the app configuration (CFG-D3, FE-09)

**Why.** The product owner defined `force_logout_timestamp` (`GET /api/app-configuration`) on 2026-12-10: it is epoch milliseconds; the app stores its sign-in time on every successful sign-in, and each time it reads the configuration while signed in, it signs out if the server's value is later; otherwise it does nothing. The app doesn't do this yet (`POS_APP` commit `fb3e6d2`: the field is typed but unused), so it is a *To fix* decision, CFG-D3. This answers part of CFG-Q1; the remaining details are CFG-Q2.

**Layers.** POS app (target). API: none (the field is already returned). Data: meaning and unit of an existing column. **Additive.**

**What changed.**

- `features/app-configuration/README.md`: CFG-D3 (*To fix* 2026-12-10) with *Today* / *Target*; key concept (epoch ms); Depends on; CFG-Q1 partly resolved; new CFG-Q2. `data-model.md`: meaning of the column. `01-get-app-configuration.md`: POS app note.
- `features/auth/06-resume-or-end-session.md`: alternative flow for the forced logout.
- `project-overview.md`: bug-fix index row CFG (D3 to fix).
- `Frontend-Specifications/01-App-Start-and-Version-Check/README.md`: FE-09 specified in full; FR-AUTH-11 (**Target CFG-D3**); API call row; out of scope; open questions. `Frontend-Specifications/README.md`: row 01.
- `Frontend-Test-Cases/01-App-Start-and-Version-Check/Tester-UI-Test-Cases.md`: FE-09-T01 … T03, each `Fails until CFG-D3 is fixed`. 10 → 13 cases. `Frontend-Test-Cases/README.md`: row 01, totals (449 tester, 50 FE), FE note.

**Test cases.** Added: FE-09-T01, T02, T03. Updated or removed: none.

## 2026-12-09 — Discount on Bill Payment opened from Order History on a phone (FE-08)

**Why.** On a phone, Order History → `Live` → the bill button opened Bill Payment without the discount row, even with the discount switch on; this path has no Bill Breakdown step, so no discount could be given. On 2026-12-09 the frontend developer fixed it (`useOrderBilling.ts` passes `showDiscount: true`; `POS_APP` branch `dev_spec`, not committed yet). No spec covered the discount on this path, so this is a new frontend use case, FE-08.

**Layers.** POS app only. The API and the discount rules (BILL-01) don't change. **Additive.**

**What changed.**

- `Frontend-Specifications/07-Bill-and-Payment/README.md`: FE-08 specified in full (AC1–AC6, *Was* / *Now*); FR-BILL-01 text and status; FE-08 in the use-case table.
- `Frontend-Specifications/11-Order-History/README.md`: HIST-01 row links FE-08.
- `Frontend-Test-Cases/07-Bill-and-Payment/Tester-UI-Test-Cases.md`: new FE-08-T01 (10 % discount from `Live` on a phone) and FE-08-T02 (switch off; saved bill). 13 → 15 cases.
- `Frontend-Test-Cases/README.md`: row 07 (15), totals (446 tester, 47 FE), FE note. `Frontend-Specifications/README.md`: row 07.

**Test cases.** Added: FE-08-T01, T02. Updated or removed: none.

## 2026-12-09 — Cash button shows the cash received (FE-07)

**Why.** On 2026-12-09 the frontend developer changed the cash button on Bill Payment (`PaymentSplitSection.tsx`, `POS_APP` branch `dev_spec`, not committed yet): `Take ₹<amount> by Cash` now shows the cash the customer gives (₹600.00 on a ₹525 bill), not the settled amount (₹525.00). No spec described the cash panel, so this is a new frontend use case, FE-07.

**Layers.** POS app only (label). The recorded leg, the change and the API call don't change. **Additive.**

**What changed.**

- `Frontend-Specifications/07-Bill-and-Payment/README.md`: FE-07 specified in full (AC1–AC6, *Was* / *Now*); FR-BILL-04 text and status; FE-07 in the use-case table.
- `Frontend-Test-Cases/07-Bill-and-Payment/Tester-UI-Test-Cases.md`: new FE-07-T01 (₹600 for ₹525) and FE-07-T02 (₹300 split, cleared field, UPI). 11 → 13 cases.
- `Frontend-Test-Cases/README.md`: row 07 (13), totals (444 tester, 45 FE), FE note. `Frontend-Specifications/README.md`: row 07.

**Test cases.** Added: FE-07-T01, T02. Updated or removed: none.

## 2026-12-09 — GST shown as equal SGST and CGST on the bill (FE-06)

**Why.** On 2026-12-09 the frontend developer changed `splitGst` (`POS_APP` branch `dev_spec`, not committed yet) so the bill's SGST and CGST rows always show the same amount: half the tax, with an odd paisa rounded up in both (tax 24.51 → 12.26 and 12.26). Before, CGST took the odd paisa (12.26 and 12.25). No feature spec described the two rows, so this is a new frontend use case, FE-06. Checked against the working-tree diff of `billFormat.ts`, `BillReceipt.tsx` and `usePrintBill.ts`.

**Layers.** POS app only (receipt on Bill Payment, printed and shared bill). API and database not touched. **Additive** (new use case and cases); the shown CGST changes by 1 paisa on odd-paisa bills.

**What changed.**

- `Frontend-Specifications/07-Bill-and-Payment/README.md`: FE-06 specified in full (rule, examples, acceptance criteria AC1–AC7, *Was* / *Now*); new FR-BILL-10 (**New (FE-06)**); FE-06 in the use-case table; FE-Q21 under open questions.
- `Frontend-Test-Cases/07-Bill-and-Payment/Tester-UI-Test-Cases.md`: new FE-06-T01 (odd paisa, 12.26 and 12.26), FE-06-T02 (even tax, and tax 0.00), FE-06-T03 (printed or shared bill). 8 → 11 cases.
- `Frontend-Test-Cases/README.md`: row 07 (11 tester cases), totals (442 tester, 43 FE), note on FE-06. `Frontend-Specifications/README.md`: row 07.
- `Frontend-Specifications/13-Profile-Restaurant-Settings/README.md` (FR-RST-04) and `Frontend-Review/Frontend-Gap-Analysis.md` (per-item tax row): no longer say there is no CGST / SGST split on the bill.
- `Frontend-Review/Open-Questions.md`: new FE-Q21 (the 1-paisa excess, the Tax Report's different split, and the line in `project-overview.md`).

**Test cases.** Added: FE-06-T01, T02, T03. Updated or removed: none.

## 2026-12-09 (middle) — Lite reports and HIST-D5 built in the app

**Why.** On 2026-12-09 the frontend developer built the Lite reports (LRP) and HIST-D5's app part, in `POS_APP` commit `25d6a1e` (branch `dev_spec`). Checked against the commit diff. The feature specs were updated first (`features/lite-reports/`, `features/order-history/`, and the RPT CSV path); this entry covers the frontend documents.

- LRP: the Dashboard is replaced by a Reports list with 9 reports (drawer `Analytics` → `Reports` | `Order History`; tablet rail `Reports`). LRP-D1 to D13 are *Fixed in code 2026-12-09*; five differences from the design are *Accepted* (LRP-D14 to D18). The app no longer calls the six old `/api/reports/*` endpoints.
- HIST-D5 (app part): the Live tab works like History (date chips, full filter sheet, same request body, paging). It replaced HIST-D2's app part (`All running orders`, channel-only sheet).

**What changed.**

- `Frontend-Specifications/12-Owner-Dashboard-Reports/README.md`: rewritten for Reports (LRP-01 to LRP-09, FR-RPT-01, W11, the `POST /api/reports/{report}` call). The folder keeps its name so links stay valid; a note says it described the Owner Dashboard until 2026-12-09.
- `Frontend-Specifications/11-Order-History/README.md`: FR-ORD-05 status and the Live call (HIST-D5).
- `Frontend-Specifications/00-Frontend-Architecture/README.md` (chart library, the `reports` module, the screens kept mounted on a tablet), `04-App-Shell-Navigation-and-Errors/README.md` (owner drawer and rail: `Reports`), `README.md` (row 12).
- `Frontend-Review/Existing-vs-Required-Specifications.md` (Order history and Reports rows) and `Frontend-Gap-Analysis.md` (the two Reports rows).
- `Frontend-Test-Cases/12-Owner-Dashboard-Reports/`: the RPT copies were replaced by copies of LRP's cases (40 developer, 53 tester), built with the copy generator. `README.md`: row 12 and the totals (589 developer, 439 tester).
- `Frontend-Test-Cases/11-Order-History/`: re-synced from base `b4cd614`: HIST-01-D01 to D03 (HIST-D5 server, spec commit `2c834ed`) and HIST-01-T05 (rewritten for HIST-D5).
- `Frontend-Test-Cases/Security-and-Negative-Test-Cases.md`: rebuilt by the generator. The RPT rows became LRP rows, and HIST-01-D03 left the index (its category is now *Business rule*). The category counts changed with them.
- `Frontend-Test-Cases/End-to-End-Test-Cases.md`: E2E-09 steps 1–3 now use Reports (Sales Summary, `7 days`, PDF download).
- Header markers in the changed copies now say spec commit `2c834ed`.
- Also: RPT marked replaced (`features/reports/`), `project-overview.md` (feature list, bug-fix index), `GETTING-STARTED.md` item 26.

**Breaking / additive.** Breaking for folder 12 and E2E-09: the Dashboard cases are gone from the copies (they remain in `features/reports/` as history). Additive elsewhere.

**Test cases.** Folder 12 now holds LRP's cases, with the new regression case LRP-01-T08. HIST-01-T05 rewritten. No FE case changed.

**Still to do.** Run the LRP tester cases and HIST-01-T05 on a phone and a tablet; export a PDF and a CSV on a device.

---

## 2026-12-09 (earlier) — HIST-D2 and RPT-D3 fixed in the app

**Why.** The frontend developer fixed the two app parts left open by GETTING-STARTED item 22, in `POS_APP` commit `a5a9a11` (branch `dev_spec`). Checked against the commit diff. `__tests__/historyReportSpecFixes.test.tsx` passes (7 tests); the full jest suite has 195 passing tests and 8 failures in 4 suites that were already failing (apiLogContext, freshTakeaway, kotBillLabel, orderHistoryFilters), not caused by these fixes. HIST-01-T05 was checked on the emulator (owner, phone). A real CSV export on a device was not checked (no paid orders that day).

- HIST-D2 (app part): Live shows `All running orders` instead of the date chips and hides the date-range summary. Its filter sheet has only `Order Channel` (subtitle `Narrow the running orders by channel.`); the count and `Reset` cover the channel only. The Live request sends no dates. The card shows the date and time from `orderDateTime` (the app already read it). History is unchanged.
- RPT-D3 (app part): both CSV files are fully quoted (RFC 4180) and a cell starting with `=`, `+`, `-` or `@` gets a leading apostrophe. The converters moved to `analytics/csv.ts`.

**What changed.**

- `features/order-history/`: `README.md` (intro, filters bullet, HIST-D2 row and entry now *Fixed in code 2026-12-07 (server) / 2026-12-09 (app)* with *Now (app)*; a 2026-12-07 history line), `01-see-live-orders.md`, `03-filter-and-search.md`, `ui-ux.md` (date chips, card subtitle, filter sheet on Live), `developer-guide.html` (work list *None*, "Fixed in code" card), `test-cases/README.md`, `test-cases/01-see-live-orders.tester.md`.
- `features/reports/`: `README.md` (intro, RPT-D3 row and entry; a 2026-12-07 history line), `03-export-report.md` (quoted headers and rows, the comma / formula case, AC1 and AC4), `01-view-dashboard.md` (open questions), `ui-ux.md` (files), `developer-guide.html`, `test-cases/README.md`, `test-cases/03-export-report.tester.md`.
- Inherited RPT-D3 mentions in `features/admin-restaurant-profile/README.md` and `features/lite-reports/README.md`.
- `project-overview.md`: the "Updated" line and the HIST and RPT rows of the bug-fix index (no *To fix* left). `GETTING-STARTED.md`: item 22 points to item 25; item 25 added.
- `Frontend-Specifications/11-Order-History/README.md` (FR-ORD-05) and `12-Owner-Dashboard-Reports/README.md` (FR-RPT-01): *In app*. `Frontend-Review/Existing-vs-Required-Specifications.md`: the Order history and Reports rows.
- Copies in `Frontend-Test-Cases/` were re-synced from base `4b64028`. That covers today's change and the server re-sync `250f21a` (HIST, RPT), which the copies had not picked up: 28 developer / tester copy rows (11, 12) and 20 rows of the security index. PUB, ADM, ARP and LRP have no copies. Header markers now say spec commit `9b23b64`.

**Breaking / additive.** Additive: status and wording only. Exact UI and API texts are unchanged.

**Test cases.** No case added or removed. Tags and "(Today: …)" notes removed from HIST-01-T05, RPT-03-T01 and RPT-03-T03. The re-sync carried over to the copies the tags the server re-sync had already removed (HIST-D2, HIST-D3, HIST-D4, RPT-D1, RPT-D2, RPT-D3), including RPT-03-T01's RPT-D1 tag and RPT-03-T04's RPT-D3 tag.

**Still to do.** Export a CSV on a device on a day with paid orders (RPT-03-T01, T03, T04).

---

## 2026-12-04 (later) — DLV, KITCH and WAIT fixed in the app

**Why.** The frontend developer fixed the app parts left open by GETTING-STARTED item 20, in `POS_APP` commit `ff458df` (branch `dev_spec`; the same commit holds the ORD-D3 app fix). Checked against the commit diff. The unit and screen tests `__tests__/kitchenWaiterSpecFixes.test.ts` and `__tests__/kitchenWaiterScreens.test.tsx` pass. The fixes have not been run on a device with chef / waiter logins yet.

- DLV-D3 (app part): `Complete Payment` opens Bill Payment for the order (`origin: 'delivery'`) instead of posting status 3. After a full payment the server completes the KOT. Closing the success dialog goes back to the board, which reloads on every visit. The cart is not touched.
- KITCH-D1 and WAIT-D1 (app parts): the kitchen, Pickup and Delivered cards are titled `KOT #<kotNumber>` (the hex ID only if the number is missing).
- KITCH-D3 (app part): the dashboard shows the chef cards for role `chef` in any letter case.
- WAIT-D2 (app part): the `Delivered` tab loads `ready-kots` with `{ "pickedUp": true }` with every Pickup load. Pull-to-refresh works on both tabs. A refused pick-up (409) still shows no message.

**What changed.**

- `features/delivery/`: `README.md` (intro, key relation to BILL, DLV-D3 row and entry now *Fixed in code 2026-12-04 (server and app)* with *Was (app)* / *Now (app)*; the 2026-11-24 target moved to "Original decision texts (history)"), `02-move-delivery-order.md`, `ui-ux.md` (actions; the `payment completed` toast is gone), `developer-guide.html` (work list *None*, "Fixed in code" card), `test-cases/README.md`, `test-cases/02-move-delivery-order.tester.md`.
- `features/kitchen/`: `README.md` (KITCH-D1 and KITCH-D3 rows and entries), `01-see-kots-by-stage.md`, `03-chef-dashboard.md`, `ui-ux.md` (card title; one dashboard row merged), `data-model.md` (`kotNumber` row), `developer-guide.html`, `test-cases/README.md`, `test-cases/01-see-kots-by-stage.tester.md`, `test-cases/02-move-kot-through-stages.tester.md` (header line), `test-cases/03-chef-dashboard.tester.md`.
- `features/waiter/`: `README.md` (Delivered-tab key concept, WAIT-D1 and WAIT-D2 rows and entries, inherited KITCH-D1 / D3), `01-see-ready-orders.md`, `02-mark-kot-delivered.md`, `03-waiter-dashboard.md` (actor line), `ui-ux.md` (Delivered tab, refresh, card title), `developer-guide.html`, `test-cases/README.md`, `test-cases/01-see-ready-orders.tester.md`, `test-cases/02-mark-kot-delivered.tester.md` (header line no longer says all cases fail).
- `features/billing/`: `README.md` (DLV relation) and `ui-ux.md` (the Delivery board is an entry point; `Next Order` only for a takeaway paid from the cart).
- `features/orders/README.md`: ORD-D3 now cites the app commit `ff458df` (was "not yet committed").
- `project-overview.md`: the "Updated" line and the KITCH, WAIT and DLV rows of the bug-fix index (no *To fix* left). `GETTING-STARTED.md`: item 21.
- `Frontend-Specifications/`: 08 Kitchen (FR-KOT-05, FR-KOT-09, the "tabs stay empty" note, the waiting-on-server row), 09 Waiter (FR-KOT-06, FR-KOT-09, the `ready-kots` call, the WAIT-D1 rows), 10 Delivery Board (FR-ORD-08, the workflow line, the update-status call, the DLV rows).
- `Frontend-Test-Cases/End-to-End-Test-Cases.md`: the tags on E2E-03 steps 4–5 (KITCH-D1, WAIT-D1) and E2E-07 steps 2–4 (DLV-D1, D2, D3) and their "(today: …)" notes were removed.
- Copies in `Frontend-Test-Cases/` were re-synced from base `25bc7f8`. That covers today's change and the server re-sync `404f820` (BILL, DLV, KITCH, WAIT), which the copies had not picked up: 113 developer / tester copy rows (07, 08, 09, 10), 77 rows of the security index, and 16 table notes in 14 files. Two links to renamed ui-ux headings were fixed by hand (08 Kitchen → KITCH ui-ux §KOT card, 10 Delivery Board → DLV ui-ux §2). Header markers now say spec commit `404f820`.

**Breaking / additive.** Additive: status and wording only. Exact UI and API texts are unchanged.

**Test cases.** No case added or removed. Tags and "(Today: …)" notes removed from DLV-02-T03, KITCH-01-T03, KITCH-03-T06, WAIT-01-T03, WAIT-02-T02 and WAIT-02-T03. The header lines of KITCH-02 and WAIT-02 tester cases no longer say every case fails. The re-sync carried over to the copies the tags the server re-sync had already removed (BILL-D1, BILL-D3, DLV-D1, DLV-D2, KITCH-D2, WAIT-D3, and the server parts of DLV-D3, KITCH-D1, KITCH-D3, WAIT-D1, WAIT-D2). Six BILL-D1 tags stay, as in their sources (the `payments.amount` column). Copy tags now equal their sources' for all copied rows.

**Not run yet.** The fixes have not been run on a device with chef / waiter logins.

---

## 2026-12-04 — ORD-D3 fixed in the app

**Why.** The frontend developer fixed the app part of ORD-D3 and two related channel checks in `POS_APP` (branch `dev_spec`, not yet committed; checked against the working-tree diff and `__tests__/billContract.test.ts`). The app compared channel IDs with `'0'`, `'1'` and `'2'`; the IDs are hex GUIDs, so those checks never matched. It now uses the channel code.

- ORD-D3 (app part): the cart's customer block follows the channel code. `TAKEAWAY`: optional, `Customer Information (Optional)`. `DELIVERY`: required, `Customer name is required` / `Customer phone is required`. `DINE_IN` and `ROOM_SERVICE`: not shown. First KOT only; values trimmed, empty sent as `null`.
- Ordering menu: `Please select a table first` (Dine In, no table) and `Please select a room first` (Room Service, no room) now show.
- Cart, running order: Takeaway shows `New Order` and `View Bill`, no `Continue Order`. `findTakeawayChannel` matches `TAKEAWAY` first.
- IMPEX: no app change. IMPEX-D1 stays *Accepted*.

**What changed.**

- `features/orders/`: `README.md` (intro, ORD-D3 row and entry now *Fixed in code 2026-12-04 (server and app)* with *Was (app)* / *Now (app)*; the 2026-11-24 target moved to "Original decision texts (history)"), `02-send-first-kot.md` (summary, Takeaway / Delivery / no-block flows, AC5 marker, POS-app notes, open questions), `ui-ux.md` (customer fields row; new rows for the menu's table / room check and the running-order buttons), `01-choose-channel-and-table.md` (new alternative flow: no table or room chosen), `04-view-running-order.md` (new alternative flow: the buttons under the order), `developer-guide.html` (work list *None*, a "Fixed in code" card), `test-cases/README.md` and `test-cases/02-send-first-kot.tester.md`.
- Inherited ORD-D3 status in `features/billing/README.md`, `features/billing/data-model.md`, `features/delivery/README.md` and `features/order-history/README.md`.
- `project-overview.md`: the "Updated" line and the ORD row of the bug-fix index (no *To fix* left). `GETTING-STARTED.md`: item 19.
- `Frontend-Specifications/06-Menu-Cart-and-KOT/README.md`: FR-POS-09 and the customer-block row are *In app*; FR-ORD-01 and FR-KOT-02 say numbering is fixed.
- Copies in `Frontend-Test-Cases/` were re-synced from base `428bfd6`. That covers today's change and the server re-sync `869db09` (ORD, IMPEX), which the copies had not picked up: 28 developer / tester copy rows (05, 06), 29 rows of the security index, and 3 table notes. IMPEX cases have no copies. Header markers now say spec commit `869db09`.

**Breaking / additive.** Additive: status and wording only. Exact UI and API texts are unchanged.

**Test cases.** No case added or removed. ORD-02-T05 lost its `Fails until ORD-D3 is fixed` tag and its "(today: …)" notes; its expected result now names `Customer Information (Optional)`. The re-sync carried over to the copies the tags the server re-sync had already removed: ORD-D1, ORD-D3 (server part), ORD-D4 and ORD-D5, including ORD-02-T07 and T08. Copy tags now equal their sources' for all 907 copied rows and 527 security rows.

---

## 2026-12-03 — App fixes for STAFF, TBL, MENU, ROOM and RST

**Why.** The frontend developer fixed six decisions in `POS_APP` (branch `dev_spec`, not yet committed; checked against the working-tree diff and the new `__tests__/settingsSpecFixes.test.ts`). The user asked for RST-D2 to be re-checked: the 2026-12-02 spec update had recorded its app part as fixed without reading the app, and the app still sent `serviceChargePercent` and `companyAddress` as `null` until this change.

- STAFF-D5 (app part): the Active switch shows the toast `You can have 1 active chef and 1 active waiter.` instead of the Activate dialog when the role is full.
- TBL-D5 and ROOM-D6: the Zone, Floor and Room sheets stay open while saving (`Saving...`), close only when the server accepts, and on failure show the server message or `Something went wrong. Please try again.` under the name field.
- ROOM-D3 (app part): the room form refuses capacity `0` with `Capacity must be at least 1`.
- ROOM-D5 (app part): Room Management sends `includeInactive: true` and shows inactive rooms faded; the Room Service grid stays active-only.
- MENU-D6: Edit Category is filled with the stored description and keeps it.
- RST-D2 (app part): the Profile save leaves out `serviceChargePercent` and `companyAddress`.

**What changed.**

- Feature specs (STAFF, TBL, MENU, ROOM, RST): decision rows and entries now read *Fixed in code* with *Was (app)* / *Now (app)*. *(Target, …)* markers and *Today / Target* wording were removed from the use cases and `ui-ux.md`. The POS-app platform notes describe the code. Each developer guide's work list is now *None*, with the items moved to a "Fixed" card. RST-D2's app-side dates moved from 2026-12-02 to 2026-12-03, and the earlier claim is kept as history. The staff "Staff limit" key concept was updated.
- AUTH-D2: the app fix is now committed as `ebfecf2` (`POS_APP`, branch `dev_spec`); the AUTH README cites it.
- `project-overview.md`: bug-fix index (STAFF, TBL, ROOM and MENU have no *To fix* left), the "Updated" line, and the RST service-charge row. `GETTING-STARTED.md`: item 17, struck through as done.
- Frontend specs: FR-RST-05 and FR-ROOM-01 are now *In app*; the room field-validation row was updated; gap C2 in 04 App shell is closed.
- Copies in `Frontend-Test-Cases/` were re-synced from base `f283046`. That covers today's change and the server-side re-syncs `0fc8d33`…`9dd0122` (RST, STAFF, TBL, MENU, ROOM), which the copies had not picked up: 86 developer / tester copy rows, 69 rows of the security index, and 9 table notes. The derived Test Data cell of RST-02-T22 was recomputed. Header markers now say spec commit `9dd0122`.

**Breaking / additive.** Additive: status and wording only. Exact UI and API texts are unchanged.

**Test cases.** No case added or removed. `Fails until` tags (with their "(Today: …)" notes) were removed from STAFF-03-T06, TBL-01-T07, T09, T10, MENU-01-T09, ROOM-01-T08, T09 and ROOM-02-T01, T04, T07, T08, and from their copies. MENU-01-D16's "(today's app edit body)" note was reworded. Coverage-matrix labels were updated. The re-sync also carried over to the copies the tags that the server re-syncs had already removed from the feature files (MENU-D4, D5; ROOM-D2, D3, D4; RST-D3, D4, D6; STAFF-D2, D3; TBL-D2, D3, D4; X-D1 on the staff list). The copies' tags now equal their sources' for all 907 copied rows and 527 security rows.

**Tooling note.** The first re-sync run duplicated "(accepted)" in RST-02-D28 and RST-02-T22, because a replacement whose old text is part of its new text was applied again on each run. The copies were restored and re-synced with a fixed, idempotent script; an exact-match check (titles, tags, Test Data) now passes.

---

## 2026-12-02 (later still) — AUTH-D2 fixed in the app

**Why.** The frontend developer fixed the app part of AUTH-D2 / X-D2 in `POS_APP` (branch `dev_spec`, not yet committed; checked against the working-tree diff of `axiosInstance.ts`, `auth.thunks.ts`, `auth.slice.ts`, `store/index.ts` and the new `__tests__/authAccessRevoked.test.ts`). The axios interceptor now matches the three X-D2 403 messages by text. On `Your account is inactive.` and `Your restaurant is inactive.` it signs out and Login shows the message in red. On `Your restaurant is not approved.` it keeps the session and shows Pending-approval. Other 403s are still the screen's error. The server part was already fixed (spec commit `4188505`).

**What changed.**

- Feature specs: AUTH-D2 is *Fixed in code 2026-12-02 (server and app)* in the AUTH, ONB and STAFF READMEs, with *Was (app)* / *Now (app)* in the entries. *(Target, AUTH-D2)* markers and *Today / Target* flows were removed from AUTH 04 and 06, ONB 02 and STAFF 03, and from the AUTH / ONB `ui-ux.md`. The work item moved to the "Fixed" card in the AUTH, ONB and STAFF `developer-guide.html`. The "POS app" platform notes describe the interceptor, `expireSession(message)` and `withdrawApproval`.
- `project-overview.md`: the X-D2 row, the bug-fix index (AUTH has no *To fix* left), the cross-cutting *To fix* sentence and the "Updated" line. `GETTING-STARTED.md`: item 12, struck through as done.
- Frontend specs: FR-AUTH-08 is *In app since 2026-12-02*; FR-AUTH-12 and the AUTH-06 row were updated; "Waiting on the server" says *Fixed*; 04 App shell B12 describes the behaviour, and C6 is closed. [Gap analysis](./Frontend-Gap-Analysis.md) §3 and §5 rows are closed.
- Copies in `Frontend-Test-Cases/` were re-synced with their source rows. This covers today's change and the server-side re-sync of spec commit `4188505`, which the copies (taken at `71a27a7`) had not picked up. The re-sync updated 71 developer / tester copy rows and 100 rows of the security index, plus the five table notes above the copied tables (AUTH-D10 `status` key, ONB-02 approval gate). The header markers now say spec commit `4188505`. E2E-10 step 4 lost its tag.

**Breaking / additive.** Additive: status and wording only. Exact UI and API texts are unchanged.

**Test cases.** No case added or removed. Tag `Fails until AUTH-D2 is fixed` removed, with its "(Today: …)" note, from AUTH-06-T04, T06, T07, ONB-02-T13, STAFF-03-T05 and their copies. Coverage-matrix labels now read "AUTH-D2, fixed". The re-sync also carried over to the copies the tags that `4188505` had already removed from the feature files (AUTH-D2 server part, AUTH-D5, D7, D10; the AUTH-D11, ONB-D1 and ONB-D2 cases are not copied). Tags of other decisions (ORD-D4, TBL-D3) are unchanged.

---

## 2026-12-02 (later) — Specifications made folder-based

**Why.** Requested: Frontend-Specifications to be folder-based, like Frontend-Test-Cases.

**What changed.** Each `Frontend-Specifications/NN-<Feature>.md` moved to `Frontend-Specifications/NN-<Feature>/README.md`, with the same folder names as `Frontend-Test-Cases/NN-<Feature>/`; `00-Frontend-Architecture` too. All links into and out of the moved files were updated (1010 links checked, 0 broken). Content unchanged.

**Breaking / additive.** Breaking for links to the old file paths only. **Test cases.** None changed.

---

## 2026-12-02 (earlier) — Split by screen feature

**Why.** Requested: organise the frontend documents per app screen, not as all-in-one files.

**What changed.**

- `Frontend-Specifications/02` … `06` (requirements, workflows, validation, API map, use cases) were split into **19 screen-feature files** `01-App-Start-and-Version-Check.md` … `19-How-to-Setup.md`. Each has the same sections: screens, use cases, functional requirements, workflow, field validation, API calls, server dependencies, open questions, plus the full text of any FE use case it owns. App-wide rules (error handling, states, client rules) moved to `04-App-Shell-Navigation-and-Errors.md`. `01-Frontend-Architecture.md` was renamed `00-Frontend-Architecture.md`. `README.md` is now the feature index.
- `Frontend-Test-Cases/Developer-Test-Cases.md` and `Tester-UI-Test-Cases.md` were split into **19 folders**, one per screen feature, each with its own `Developer-Test-Cases.md` and `Tester-UI-Test-Cases.md`. The column guide moved to `Frontend-Test-Cases/README.md`. End-to-end and security files stay shared.
- Links across the review documents were updated to the new files.

**Breaking / additive.** Breaking for links to the removed files only. No content was added, dropped or reworded. Totals unchanged: 579 developer and 396 tester cases (checked per feature), and 73 requirements. FR-INV-01 is listed in the README because it belongs to no screen.

**Test cases.** None added, updated or removed.

---

## 2026-12-02 — Frontend specifications and test cases created

**Why.** A frontend review was requested: are the specs generic or project-specific, what is missing, what needs correcting. The brief asked for frontend specifications plus separate developer and tester test cases, organised by use case. The review was presented and approved on 2026-12-02, with these decisions:

- build on the newest spec work (branch `backend`, commit `71a27a7`);
- use the requested folder layout, with full copies of the test cases;
- keep test results out of the spec (no Actual Result / Status columns);
- list areas the app doesn't have as gaps only.

**Baseline change (git, no commit).** The `spec/` folder was on `main` (`5f6bceb`), 3 commits behind GitHub branch `backend`. A local branch `backend` tracking `origin/backend` was checked out. No commit, no push.

**Layers.** Documentation only. No code, API, database or payload changed. No existing feature file under `features/` was changed.

**Breaking / additive.** Additive.

**Added:**

| File | Content |
|---|---|
| `Frontend-Specifications/README.md` | Index and how to use the folder |
| `Frontend-Specifications/00-Frontend-Architecture/README.md` | Stack, layout, start-up switch, phone and tablet shells, API client rules, storage, shared behaviour |
| `Frontend-Specifications/README.md` | 73 requirements (`FR-…`), each with a status and a source spec |
| `Frontend-Specifications/README.md` | Screen map by role, 13 workflows, app-wide states |
| `Frontend-Specifications/04-App-Shell-Navigation-and-Errors/README.md#8-app-wide-rules-all-screens` | Field rules per form, 18 error rules, 6 gaps |
| `Frontend-Specifications/README.md#screen-features` | Every API call by screen, client rules, server dependencies |
| `Frontend-Specifications/README.md` | Catalogue of 44 in-scope use cases; new use cases FE-01 … FE-05 in the full template |
| `Frontend-Test-Cases/README.md` | Scope, IDs, statuses, priority rule, how to record results |
| `Frontend-Test-Cases/Developer-Test-Cases.md` | 552 copied developer cases in the requested columns + 27 new (`FE-01-D01` … `FE-05-D11`) |
| `Frontend-Test-Cases/Tester-UI-Test-Cases.md` | 356 copied tester cases + 40 new (`FE-01-T01` … `FE-05-T06`) |
| `Frontend-Test-Cases/End-to-End-Test-Cases.md` | 13 new flows `E2E-01` … `E2E-13` |
| `Frontend-Test-Cases/Security-and-Negative-Test-Cases.md` | Developer cases grouped by 12 security categories + FE summary |
| `Frontend-Review/Frontend-Gap-Analysis.md` | Verdict, drift, brief checklist, gaps |
| `Frontend-Review/Existing-vs-Required-Specifications.md` | Module-by-module comparison |
| `Frontend-Review/Open-Questions.md` | FE-Q1 … FE-Q20 (all open) |
| `Frontend-Review/Documentation-Change-Log.md` | This file |

**Updated:** `README.md` and `CLAUDE.md` (repo structure only: pointers to the three new folders).

**Test cases:** added FE-01-T01 … T10, FE-01-D01 … D13, FE-02-T01 … T07, FE-03-T01 … T12, FE-03-D01 … D03, FE-04-T01 … T05, FE-05-T01 … T06, FE-05-D01 … D11, E2E-01 … E2E-13. None updated or removed in `features/`.

**Corrections made while checking against the code (before publishing):**

- The owner's phone drawer groups set-up screens under a collapsible `Setup`, and Dashboard and Order History under a collapsible `Analytics`. FE-03, FE-04, 03 and the E2E paths were written to match.
- E2E-07 no longer creates a delivery order in the app: the app can't (DLV-D4). The order comes from online ordering.
- Two source defects were found while copying (duplicate `AUTH-04-T11`; unescaped `|` in AUTH-02-D17 and AUTH-04-D02). The copies flag and escape them. The feature files are unchanged (FE-Q20).
- FE-05-D01 / D02 / D04 / D09 were limited to what the code does (only cart and table check `status: false`; the logout behaviour of other screens is FE-Q16).

**Source:** app `POS_APP` branch `kot` commit `191faee` (v1.0.7); specs `71a27a7`; backend `backend\laravel-pos-api-dev` (routes and services read only).
