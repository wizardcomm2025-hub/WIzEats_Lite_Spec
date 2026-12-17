# Frontend open questions

Questions raised by the frontend review on 2026-12-02. **None has an answer yet.** A test case marked `Blocked: FE-Qn` waits for the answer. Following the folder's rule, a question is never deleted. When answered, add `_Resolved YYYY-MM-DD: <answer>._` under it, and update the use case and test cases it names in the same change.

Owner: the product owner (decision) and the app lead (code facts). Priority: **H** blocks testing or affects money or security · **M** affects behaviour users notice · **L** wording or housekeeping.

## Version check and session (FE-01)

### FE-Q1 — Should the app open offline? (H)
Since the force-update commit (2026-12-01), a failed **first** version check shows `Unable to connect` and blocks the app, including for a signed-in user with no network. [AUTH-06](../features/auth/06-resume-or-end-session.md) AC1 says the app reopens signed in "even offline". Which rule wins? Options: (a) block until the check succeeds (today); (b) let a signed-in user in and re-check later; (c) let them in if the last successful check was recent.
*Affects:* FE-01 AC4, FE-01-T04, E2E-11 step 6, AUTH-06 AC1, AUTH-06 tester cases.
_Resolved 2026-12-17: option (a). The app keeps blocking until the first version check succeeds, also for a signed-in user with no network (`Unable to connect` with `Retry`). The version check wins over "even offline" in AUTH-06 AC1, which is changed to match. Reason given: the app must be able to confirm the minimum required version before it opens._

### FE-Q2 — "Different" or "older"? (M)
The app treats any version other than the server's `android_p1` as outdated, so a **newer** build (e.g. a test build or staged roll-out) is told to update. Should the rule be "installed < latest"?
*Affects:* FE-01-D03, FE-01-T09.
_Resolved 2026-12-17: yes. The app is outdated only when the installed version is **older** than `android_p1`; the same or a newer installed version opens normally. Reported with a screenshot: installed v1.0.8, Play Store v1.0.7, and the app showed `Update Required` and asked for a downgrade. The rule is in [FE-01](../Frontend-Specifications/01-App-Start-and-Version-Check/README.md) (steps 2–4, AC8, AC9); the app change is built (2026-12-17); FE-01-D03, FE-01-T09 and the new FE-01-D14 assert it and now pass._

### FE-Q3 — Will the API reject old builds itself? (H)
The app sends `X-App-Version` / `X-App-Platform` and handles HTTP 426 / `APP_UPDATE_REQUIRED` and 401 `SESSION_OUTDATED` (comment in `axiosInstance.ts`: "The server rejects old versions and sessions from them"). The API in this checkout sends none of them. Is a server change planned? If so: which endpoints, which minimum version, and the exact body?
*Affects:* FE-01-D11, FE-01-D12, 04-App-Shell §8 (B10 / B13), 01-App-Start §7.

### FE-Q4 — iOS (L)
The iOS build compares `android_p1` and opens the Play Store link. CFG has `ios_p1`. Is iOS shipped? If so, should it use `ios_p1` and an App Store link?
*Affects:* FE-01-D13.

### FE-Q5 — Update the CFG feature spec? (M)
[features/app-configuration/README.md](../features/app-configuration/README.md) says "The POS app doesn't call it yet" and has no tester cases. The app calls it on every launch since 2026-12-01. May FE-01 be moved into CFG as `CFG-02` (with its tester and developer cases), and the CFG text corrected? (This review didn't change existing feature files.)

### FE-Q6 — Role changed while signed in (M)
The role is read from device storage at sign-in. If the owner or super admin changes it, the app keeps the old menus until the user signs out. Should the app re-read the role (for example with the approval refresh on start and return), or is sign-out acceptable?
*Affects:* FE-03-D03.

## Navigation and screens (FE-03, FE-04)

### FE-Q7 — How to Setup wording (L)
The guide says `Set-up → Hospitality`, `Dine-in → Zone Management` and `Menu → …`; the drawer labels are `Setup` → `Hospitality` / `Dine-in` / `Menu`. Fix the text to match the labels?
*Affects:* FE-04-T02.

### FE-Q12 — Unknown role (M)
`staff/create` accepts any role string (X-D1 / STAFF-D3). A user with such a role can sign in and lands on Home with no menus. Should the app refuse the sign-in with a message instead? With what text?
*Affects:* FE-03-D01.

### FE-Q17 — Connection banner position (L)
The banner floats 72 pt above the bottom safe area, over the content. May it cover the cart's or Bill Payment's action buttons? If not, where should it sit?
*Affects:* FE-02-T05.

## Validation and errors (FE-05)

### FE-Q8 — Price and tax checks in the app (M)
Item Management checks only that a price is entered; Profile doesn't check Tax Rate at all. The server rejects price ≤ 0 (`The price field must be greater than 0.`) but has no tax check yet (target 0–100, RST). Should the forms check price > 0 (≤ 99 999 999.99) and tax 0–100 before sending? With what messages?
*Affects:* 04-App-Shell §8 (gap C1), 13-Profile, 17-Category-and-Item.

### FE-Q9 — Failed-call log (H, privacy)
Failed calls are sent to a Google Apps Script sheet with the restaurant ID, role, device, path, message and the server's `detail` (which today can hold SQL or exception text, X-D5). The shared secret is compiled into the app, so anyone with the APK can post rows. The row's app version is read from `package.json` (`1.0.5`), not the installed build (`1.0.7`). Is this logging approved as it is? Should the version come from the native build?
*Affects:* FE-05-D08.

### FE-Q15 — `status: false` inside HTTP 200 (L)
Only the cart and table modules treat `{ status: false }` with HTTP 200 as a failure. The others would show it as a success. The API sends 4xx for failures today, so nothing breaks now. Should every module follow one rule?
*Affects:* FE-05-D11, 04-App-Shell §8 (B4).

### FE-Q16 — Screens during logout (L)
Requests made while logging out are cancelled. Home ignores them; other screens may show their fallback error for a moment. Should all screens ignore cancelled requests?
*Affects:* FE-05-D09.

## Bill (FE-06)

### FE-Q22 — Versions that are not plain numbers (L)
With the new rule (FE-Q2, installed older than latest), the app must read both versions as numbers. Not said: what happens when `android_p1` or the installed `versionName` has letters or a suffix (`1.0.0-beta`, `1.0.7 (build 3)`), or a leading `v`. *Proposal:* the numbers before the first non-numeric part are used; if nothing can be read, the app opens (fails open, as for an empty `android_p1`). The version check must never lock out a working app because of a text it cannot read.
*Affects:* FE-01 alternative flows, FE-01-D14.
_Resolved 2026-12-17: as proposed. A leading `v` is ignored; only the leading numbers are read (`1.0.0-beta` is read as `1.0.0`); an unreadable or empty `android_p1` opens the app. Built in the app 2026-12-17._

### FE-Q21 — SGST + CGST can be 1 paisa more than the tax (M)
Since 2026-12-09 (`POS_APP` branch `dev_spec`, commit `fb3e6d2`) the bill shows SGST and CGST as the same amount, half the tax rounded up, so a tax of 24.51 prints 12.26 + 12.26 = 24.52. The grand total still uses 24.51. Two points to confirm: (a) is a 1-paisa excess acceptable on a GST bill, or should the rows be split differently (e.g. 12.26 + 12.25, as before)? (b) The Tax Report ([LRP data-model](../features/lite-reports/data-model.md)) takes SGST = total GST − CGST, so for the same order it can show 12.25 where the bill shows 12.26. Should the report follow the bill? Also, [project-overview.md](../project-overview.md#ordering-and-billing-rules-from-the-code-and-the-feature-specs-2026-11-13) says "there is no … CGST / SGST split"; the bill has printed the two rows since 2026-10-05. May that line be corrected?
*Affects:* FE-06 AC1, AC3, FE-06-T01, FE-06-T03, LRP-06.

## Scope and housekeeping

### FE-Q10 — API base URL (M)
`project-overview.md` gives `https://pos.wizardcomm.org/api`; the app (v1.0.7) uses `https://lite.whizeats.com/api`. Which is stage and which is production? Should the spec list both?

### FE-Q11 — Folder paths and duplicate checkout (M)
`CLAUDE.md` and `project-overview.md` name `D:\whizeats_Lite_Spec\…` and `C:\xampp82\htdocs\laravel-pos-api\api`. This machine has `Desktop\office\POS_APP`, `Desktop\office\whizeats lite spac\backend\laravel-pos-api-dev` and `…\db\s.sql`. Also, the folder `whizeats lite spac\` is itself a checkout of the spec repo (branch `backend`) with its spec files deleted in the working tree, next to the `spec\` checkout. Which paths should the spec name, and should the parent checkout be cleaned up?

### FE-Q13 — Areas in the brief that the app doesn't have (M)
Item variants and modifiers, inventory, order edit and cancel, KOT reprint from history, per-item tax / CGST-SGST split, card and wallet payments, refunds and voids, other languages, staff self-service profile, token expiry. They're recorded as gaps only (decided 2026-12-02). Are any of them planned? Each would need its own feature spec.

### FE-Q14 — Offline ordering (M)
The app repo has a branch `offline_dev`. Is offline ordering planned for POS Lite? If so, it needs a feature spec before FE-02 changes.

### FE-Q18 — Where the frontend documents live (L)
The FE use cases and the copied test cases sit in `Frontend-Specifications/` and `Frontend-Test-Cases/` (decided 2026-12-02). That duplicates the feature files, against the CLAUDE.md rule "never duplicate — link". Should (a) the copies stay and be regenerated on every change, with the generator script kept in the API or app repo, or (b) FE-01 … FE-05 move into feature folders (`CFG`, a new `APP` shell feature) and the copies become link-only indexes?

### FE-Q20 — Defects found in the feature test files (L)
While copying, two defects showed up in `features/auth/test-cases/` (not changed by this review):
- `04-change-pin.tester.md` uses **`AUTH-04-T11` twice** (`AC9` and `Button state`). `AUTH-04-T12` is taken, so the second would become `AUTH-04-T13`. The copy flags it.
- `02-sign-in-with-pin.developer.md` (`AUTH-02-D17`) and `04-change-pin.developer.md` (`AUTH-04-D02`) have an unescaped `|` inside code in a table cell (`<id>|<secret>`). GitHub splits the cell there, so the row shows shifted columns. The copy escapes it (`\|`).

May these be fixed in the feature files?

### FE-Q19 — Which backend is the reference? (M)
The specs cite the API repo on branch `dev` (commit `815855e`, 2026-12-02). The backend here (`backend\laravel-pos-api-dev`) isn't its own git repository, so its commit can't be checked. It still has the KITCH-D1 fault and serves `/app-configuration`. Is it the same code as `dev`?
