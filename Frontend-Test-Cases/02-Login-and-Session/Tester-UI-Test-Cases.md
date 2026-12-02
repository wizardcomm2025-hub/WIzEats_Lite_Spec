# 02 — Login, PIN & session: tester UI test cases

**Screens:** Login (phone step, PIN step, Forgot PIN), Change PIN, Logout dialog. · **Spec:** [02-Login-and-Session](../../Frontend-Specifications/02-Login-and-Session/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **66 cases**

> Copied from `features/*/test-cases/` at spec commit `71a27a7` (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## AUTH-01 — Check a phone number

Use case: [01-check-phone.md](../../features/auth/01-check-phone.md) · Source of these rows: [01-check-phone.tester.md](../../features/auth/test-cases/01-check-phone.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-check-phone.md](../../features/auth/01-check-phone.md). Screen text: [ui-ux.md](../../features/auth/ui-ux.md). Fixtures: [README.md](../../features/auth/test-cases/README.md#fixtures).
> Run in the POS app on a phone and on a tablet, signed out. No endpoints, request bodies, HTTP codes or SQL.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| AUTH-01-T01 | AUTH-01 | Login, PIN & session | AC1 | Login screen shows `Welcome` | `Welcome`, `Continue` | 1. Enter OWN-A's 10-digit number. 2. Tap `Continue`. | Title changes to `Enter your PIN`; subtitle `Enter the 6-digit PIN for +91 <number>`; 6 empty PIN boxes; keyboard open. | High |
| AUTH-01-T02 | AUTH-01 | Login, PIN & session | AC2 | Login screen | `Continue` | 1. Enter PH-NEW. 2. Tap `Continue`. | The restaurant onboarding screen opens with PH-NEW filled in. | High |
| AUTH-01-T03 | AUTH-01 | Login, PIN & session | AC3 | Login screen, field empty | `Continue` | Tap `Continue`. | `Mobile number is required` in red under the field; the screen does not change. | High |
| AUTH-01-T04 | AUTH-01 | Login, PIN & session | AC4 | Login screen | `Continue` | 1. Enter 9 digits. 2. Tap `Continue`. | `Enter a valid 10-digit number`; `Continue` is disabled until the number is edited. | High |
| AUTH-01-T05 | AUTH-01 | Login, PIN & session | AC5 | Login screen | `5123456789`, `Continue` | 1. Enter `5123456789`. 2. Tap `Continue`. | `Please enter a valid mobile number`; stays on the phone step. | High |
| AUTH-01-T06 | AUTH-01 | Login, PIN & session | AC6 | WTR-A-OFF exists | `Continue` | 1. Enter WTR-A-OFF's number. 2. Tap `Continue`. | PIN step opens (the refusal comes at sign-in — see AUTH-02-T08). | High |
| AUTH-01-T07 | AUTH-01 | Login, PIN & session | AC9 | T05 just failed | Fixtures in the shared setup | Change one digit. | The red message disappears. | High |
| AUTH-01-T08 | AUTH-01 | Login, PIN & session | Alt: double tap | Slow network (throttle the device's connection) | `Continue` | Enter OWN-A's number and tap `Continue` several times quickly. | Button shows a spinner and ignores extra taps; the PIN step opens once. | High |
| AUTH-01-T09 | AUTH-01 | Login, PIN & session | Alt: no network | Airplane mode on | `Continue` | Enter OWN-A's number, tap `Continue`. | Red message under the field (`Could not check this number` or a network message); stays on the phone step. Turn airplane mode off and tap again → PIN step. | High |
| AUTH-01-T10 | AUTH-01 | Login, PIN & session | Field rules | Login screen | Fixtures in the shared setup | Try to type letters, spaces or an 11th digit. | Only digits can be entered (number pad), at most 10; `+91` cannot be edited. | Medium |
| AUTH-01-T11 | AUTH-01 | Login, PIN & session | Legal links | Login screen | `Terms and Conditions`, `Privacy Policy` | Tap `Terms and Conditions`, then `Privacy Policy`. | Each opens the matching page in the browser; returning shows the login screen unchanged. | Medium |
| AUTH-01-T12 | AUTH-01 | Login, PIN & session | Sizes | Tablet, landscape and portrait | Fixtures in the shared setup | Open the login screen. | Card is centred and phone-width; nothing is cut off; keyboard does not hide `Continue`. | Low |

## AUTH-02 — Sign in with PIN

Use case: [02-sign-in-with-pin.md](../../features/auth/02-sign-in-with-pin.md) · Source of these rows: [02-sign-in-with-pin.tester.md](../../features/auth/test-cases/02-sign-in-with-pin.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-sign-in-with-pin.md](../../features/auth/02-sign-in-with-pin.md). Screen text: [ui-ux.md](../../features/auth/ui-ux.md). Fixtures: [README.md](../../features/auth/test-cases/README.md#fixtures).
> Each case starts on the PIN step for the named user (enter their number, tap `Continue`). Run on a phone and a tablet.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| AUTH-02-T01 | AUTH-02 | Login, PIN & session | AC1 | OWN-A | `Login` | Enter the correct PIN, tap `Login`. | Home opens with the owner's menu. | Critical |
| AUTH-02-T02 | AUTH-02 | Login, PIN & session | AC1 | WTR-A | `Login` | Enter the correct PIN, tap `Login`. | Home opens with the waiter's view. | Critical |
| AUTH-02-T03 | AUTH-02 | Login, PIN & session | AC2 | CHF-A | `Login` | Enter the correct PIN, tap `Login`. | The KOT screen opens. | Critical |
| AUTH-02-T04 | AUTH-02 | Login, PIN & session | AC3 | MCP-A | `Login` | Enter the correct PIN, tap `Login`. | Only `Set a new PIN` is shown — no drawer, header or other screens. | Critical |
| AUTH-02-T05 | AUTH-02 | Login, PIN & session | AC4 | OWN-P | `Login` | Enter the correct PIN, tap `Login`. | The Pending-approval screen is shown (wording per ONB). | Critical |
| AUTH-02-T06 | AUTH-02 | Login, PIN & session | AC4, AC11 — OWN-OFF part fails until AUTH-D2 is fixed | OWN-R; then OWN-OFF | `Login` | Enter the correct PIN, tap `Login`. | OWN-R: the Rejected screen (ONB). OWN-OFF: `Your restaurant is inactive.` in red; stays on the PIN step (today: Home opens). | Critical |
| AUTH-02-T07 | AUTH-02 | Login, PIN & session | AC5 | OWN-A | `Login` | Enter a wrong PIN, tap `Login`. | `Invalid PIN` in red; stays on the PIN step; typing a new digit clears the message. | Critical |
| AUTH-02-T08 | AUTH-02 | Login, PIN & session | AC6 | WTR-A-OFF | `Login` | Enter the correct PIN, tap `Login`. | `Your account is inactive.`; stays on the PIN step. | Critical |
| AUTH-02-T09 | AUTH-02 | Login, PIN & session | AC7 | CHF-A | Fixtures in the shared setup | Within one minute: 5 wrong PINs, then the correct PIN. | 1–5: `Invalid PIN`. 6th: `Too Many Attempts.` After waiting a minute, the correct PIN signs in. | Critical |
| AUTH-02-T10 | AUTH-02 | Login, PIN & session | AC8 | OWN-A | Fixtures in the shared setup | Type 5 digits; then try letters. | `Login` stays disabled at 5 digits; letters don't appear; becomes active at 6 digits. | Critical |
| AUTH-02-T11 | AUTH-02 | Login, PIN & session | AC9 | OWN-A | Fixtures in the shared setup | Type the PIN and watch the boxes. | Each box shows `•`, never the digit. | Critical |
| AUTH-02-T12 | AUTH-02 | Login, PIN & session | AC10 | OWN-A on DEV-1 and DEV-2 | Fixtures in the shared setup | Sign in on DEV-1, then on DEV-2. Use both. | Both work at the same time; DEV-1 is not signed out. | Critical |
| AUTH-02-T13 | AUTH-02 | Login, PIN & session | Alt: change number | OWN-A | `Change Phone Number` | On the PIN step, tap `Change Phone Number`. | Back to `Welcome` with an empty number field; any error is gone. | Medium |
| AUTH-02-T14 | AUTH-02 | Login, PIN & session | Alt: no network | OWN-A | `Login` | Airplane mode on; enter the correct PIN, tap `Login`. | Red message (`Login failed` or a network message); stays on the PIN step. Airplane off, tap `Login` → signs in. | High |
| AUTH-02-T15 | AUTH-02 | Login, PIN & session | Alt: double tap | OWN-A, slow network | `Login` | Enter the PIN; tap `Login` several times quickly. | Spinner; signs in once; no duplicate screens. | High |
| AUTH-02-T16 | AUTH-02 | Login, PIN & session | Sizes | OWN-A on tablet | Fixtures in the shared setup | Sign in in portrait, then rotate. | PIN boxes and buttons fully visible; keyboard does not cover `Login`. | Low |

## AUTH-03 — Reset a forgotten PIN

Use case: [03-reset-forgotten-pin.md](../../features/auth/03-reset-forgotten-pin.md) · Source of these rows: [03-reset-forgotten-pin.tester.md](../../features/auth/test-cases/03-reset-forgotten-pin.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-reset-forgotten-pin.md](../../features/auth/03-reset-forgotten-pin.md). Screen text: [ui-ux.md](../../features/auth/ui-ux.md). Fixtures: [README.md](../../features/auth/test-cases/README.md#fixtures).
> Testers need access to the restaurant e-mail inbox (MAIL-OK). Each case starts on the PIN step for the named user.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| AUTH-03-T01 | AUTH-03 | Login, PIN & session | AC1, AC7, AC8 | WTR-A | `Forgot PIN?` | Tap `Forgot PIN?`. | Green text `A new PIN has been sent to <masked e-mail>` — first 2 letters of REST-A's e-mail, stars, then `@` and the full domain. The PIN boxes are cleared. REST-A's inbox gets one e-mail with a 6-digit PIN. The PIN is shown nowhere in the app. | High |
| AUTH-03-T02 | AUTH-03 | Login, PIN & session | AC2, AC3 | WTR-A after T01 | `Login` | 1. Enter the **old** PIN, tap `Login`. 2. Enter the e-mailed PIN, tap `Login`. | 1: `Invalid PIN`. 2: `Set a new PIN` screen opens. | High |
| AUTH-03-T03 | AUTH-03 | Login, PIN & session | AC4 | OWN-NM | `Forgot PIN?` | Tap `Forgot PIN?`. Then sign in with the old PIN. | `No email is registered for this account. Please contact support.`; the old PIN still signs in. | High |
| AUTH-03-T04 | AUTH-03 | Login, PIN & session | AC5 | OWN-A, mail transport MAIL-DOWN (ask a developer) | `Forgot PIN?` | Tap `Forgot PIN?`. Then sign in with the old PIN. | `Could not send the PIN email. Please try again later.`; the old PIN still signs in. | High |
| AUTH-03-T05 | AUTH-03 | Login, PIN & session | AC6 | CHF-A | `Forgot PIN?` | Tap `Forgot PIN?` 4 times within 10 minutes. | Taps 1–3: the green message each time and 3 e-mails. Tap 4: `Too Many Attempts.` The PIN from the **3rd** e-mail signs in. | High |
| AUTH-03-T06 | AUTH-03 | Login, PIN & session | Alt: switched-off user | WTR-A-OFF | `Forgot PIN?` | Tap `Forgot PIN?`, then sign in with the e-mailed PIN. | Green message and an e-mail; sign-in then shows `Your account is inactive.` | Medium |
| AUTH-03-T07 | AUTH-03 | Login, PIN & session | Alt: other sessions | OWN-A signed in on DEV-1; PIN step on DEV-2 | `Forgot PIN?` | On DEV-2 tap `Forgot PIN?`. Keep using DEV-1. | DEV-1 stays signed in and keeps working (AUTH-D4). | Medium |
| AUTH-03-T08 | AUTH-03 | Login, PIN & session | Alt: no network | OWN-A, airplane mode | `Forgot PIN?` | Tap `Forgot PIN?`. | Red message (`Could not send a new PIN` or a network message); no e-mail; old PIN still works once online. | High |
| AUTH-03-T09 | AUTH-03 | Login, PIN & session | Alt: double tap | OWN-A, slow network | `Forgot PIN?` | Tap `Forgot PIN?` several times quickly. | Link is disabled while sending; one e-mail. | High |

## AUTH-04 — Change PIN

Use case: [04-change-pin.md](../../features/auth/04-change-pin.md) · Source of these rows: [04-change-pin.tester.md](../../features/auth/test-cases/04-change-pin.tester.md)

**Shared setup (copied from the source file):**

> Use case: [04-change-pin.md](../../features/auth/04-change-pin.md). Screen text: [ui-ux.md](../../features/auth/ui-ux.md). Fixtures: [README.md](../../features/auth/test-cases/README.md#fixtures).
> Each case starts by signing in as MCP-A (or a user just reset in AUTH-03-T01), which opens `Set a new PIN`. Reset the fixture between cases.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| AUTH-04-T01 | AUTH-04 | Login, PIN & session | AC1 | As in the shared setup above | Fixtures in the shared setup | Sign in as MCP-A. Look for a menu, back button or header; press the Android back button. | Only the Change PIN card is shown; no way into the app. Back either does nothing or closes the app — it never shows another app screen. | High |
| AUTH-04-T02 | AUTH-04 | Login, PIN & session | AC2 | As in the shared setup above | `Change PIN` | Enter the current PIN, a new PIN, the new PIN again. Tap `Change PIN`. | Home opens (KOT for a chef user). | High |
| AUTH-04-T03 | AUTH-04 | Login, PIN & session | AC3 | As in the shared setup above | Fixtures in the shared setup | After T02: log out, sign in with the old PIN, then with the new PIN. | Old: `Invalid PIN`. New: Home opens directly, no Change PIN screen. | High |
| AUTH-04-T04 | AUTH-04 | Login, PIN & session | AC4 | As in the shared setup above | `Change PIN` | Enter a wrong current PIN, a valid new PIN twice. Tap `Change PIN`. | `Current PIN is incorrect`; still on the screen and still signed in (not sent back to login). | High |
| AUTH-04-T05 | AUTH-04 | Login, PIN & session | AC5 | As in the shared setup above | `111111`, `222222` | Enter current; new `111111`; confirm `222222`. | `New PIN and confirmation do not match` as soon as confirm has 6 digits; `Change PIN` disabled. | High |
| AUTH-04-T06 | AUTH-04 | Login, PIN & session | AC6 | As in the shared setup above | Fixtures in the shared setup | Enter current PIN; new = the same PIN. | `New PIN must be different from the current PIN`; `Change PIN` disabled. | High |
| AUTH-04-T07 | AUTH-04 | Login, PIN & session | AC7 | As in the shared setup above | `Logout` | Tap `Logout` on this screen. Then sign in again as MCP-A. | Login screen right away (no confirmation dialog). Sign-in shows Change PIN again. | High |
| AUTH-04-T08 | AUTH-04 | Login, PIN & session | AC8 | As in the shared setup above | Fixtures in the shared setup | Close the app fully from the recent-apps list; reopen. | `Set a new PIN` shows again. | High |
| AUTH-04-T09 | AUTH-04 | Login, PIN & session | Alt: other sessions | As in the shared setup above | Fixtures in the shared setup | MCP-A also signed in on DEV-2 (still on Change PIN). Change the PIN on DEV-1. | DEV-2 is not signed out (accepted AUTH-D4); it still shows Change PIN until changed or logged out there. | Medium |
| AUTH-04-T10 | AUTH-04 | Login, PIN & session | Alt: no network | As in the shared setup above | `Change PIN` | Fill a valid form; airplane mode on; tap `Change PIN`. | Red message (`Could not change PIN` or a network message); stays on the screen. Airplane off, tap again → app opens. | High |
| AUTH-04-T11 | AUTH-04 | Login, PIN & session | AC9 | As in the shared setup above<br>**Fails until AUTH-D7 is fixed** — expected result is the target | `Change PIN` | Enter a wrong current PIN and a valid new PIN twice; tap `Change PIN` 5 times (re-entering as needed) within a minute; then enter the **right** current PIN and tap once more. | Tries 1–5: `Current PIN is incorrect`. 6th: `Too Many Attempts.`; still on the screen, still signed in. After a minute, the right PIN works and the app opens. (Today: the 6th try succeeds.) | High |
| AUTH-04-T11 | AUTH-04 | Login, PIN & session | Button state **(ID used twice in the source file — see FE-Q20)** | As in the shared setup above | Fixtures in the shared setup | Fill fields one by one. | `Change PIN` stays disabled until all three have 6 digits, confirm matches, and new differs from current. | Medium |
| AUTH-04-T12 | AUTH-04 | Login, PIN & session | Sizes | As in the shared setup above | Fixtures in the shared setup | Tablet portrait and landscape. | All three PIN rows and both buttons reachable; the card scrolls when the keyboard is open. | Low |

## AUTH-05 — Log out

Use case: [05-log-out.md](../../features/auth/05-log-out.md) · Source of these rows: [05-log-out.tester.md](../../features/auth/test-cases/05-log-out.tester.md)

**Shared setup (copied from the source file):**

> Use case: [05-log-out.md](../../features/auth/05-log-out.md). Screen text: [ui-ux.md](../../features/auth/ui-ux.md). Fixtures: [README.md](../../features/auth/test-cases/README.md#fixtures).
> Logout lives in the side drawer on a phone and in the nav rail on a tablet. Run each case on both.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| AUTH-05-T01 | AUTH-05 | Login, PIN & session | AC1 | Signed in as OWN-A | `Logout` | Open the drawer / nav rail, tap Logout, then `Logout` in the dialog. | Dialog `Logout Confirmation` / `Are you sure you want to logout from your account?`; then `Logging out...`; then `Welcome` with an empty number field. | High |
| AUTH-05-T02 | AUTH-05 | Login, PIN & session | AC2 | Signed in as OWN-A | `Cancel` | Tap Logout, then `Cancel`. | Dialog closes; same screen, still signed in. | High |
| AUTH-05-T03 | AUTH-05 | Login, PIN & session | AC3 | T01 done | Fixtures in the shared setup | Close and reopen the app. | Login screen; nothing from OWN-A's session. | High |
| AUTH-05-T04 | AUTH-05 | Login, PIN & session | AC5 | OWN-A signed in on DEV-1 and DEV-2 | Fixtures in the shared setup | Log out on DEV-1. Use DEV-2. | DEV-2 keeps working. | High |
| AUTH-05-T05 | AUTH-05 | Login, PIN & session | AC6 | Signed in as WTR-A | Fixtures in the shared setup | Airplane mode on; log out. | Still reaches the Login screen. | High |
| AUTH-05-T06 | AUTH-05 | Login, PIN & session | AC7 | OWN-A signed in, with a cart or open order in progress | Fixtures in the shared setup | Log out; sign in as OWN-B on the same device. | Nothing of REST-A (menu, tables, cart, orders, restaurant name) is visible to OWN-B. | High |
| AUTH-05-T07 | AUTH-05 | Login, PIN & session | Roles | Signed in as CHF-A, then as WTR-A | Fixtures in the shared setup | Find and use Logout. | Available for every role; same dialog and result. | High |
| AUTH-05-T08 | AUTH-05 | Login, PIN & session | Double tap | Signed in, slow network | `Logout` | Tap `Logout` in the dialog twice quickly. | One spinner; ends on the Login screen once; no error. | High |
| AUTH-05-T09 | AUTH-05 | Login, PIN & session | Alt: blocked user logs out | WTR-A signed in on DEV-1; owner switches WTR-A off | Fixtures in the shared setup | Before doing anything else on DEV-1, open the drawer and log out. | Logout works; Login screen shows (no error). | Medium |

## AUTH-06 — Resume or end a session

Use case: [06-resume-or-end-session.md](../../features/auth/06-resume-or-end-session.md) · Source of these rows: [06-resume-or-end-session.tester.md](../../features/auth/test-cases/06-resume-or-end-session.tester.md)

**Shared setup (copied from the source file):**

> Use case: [06-resume-or-end-session.md](../../features/auth/06-resume-or-end-session.md). Screen text: [ui-ux.md](../../features/auth/ui-ux.md). Fixtures: [README.md](../../features/auth/test-cases/README.md#fixtures).
> Some cases need a developer or super admin to change data on the server; the step says so.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| AUTH-06-T01 | AUTH-06 | Login, PIN & session | AC1 | Signed in as OWN-A | Fixtures in the shared setup | 1. Close the app fully. 2. Airplane mode on. 3. Reopen. | The app opens signed in (Home) without asking for the number or PIN. | Critical |
| AUTH-06-T02 | AUTH-06 | Login, PIN & session | AC2, AC3 | Signed in as WTR-A on DEV-1 | Fixtures in the shared setup | Ask a developer to end DEV-1's session on the server (delete its token). Then open any screen that loads data (for example pull to refresh on Home). | The app returns to the Login screen with `Your session has ended. Please log in again.`; after signing in again, nothing from the old session is left. | Critical |
| AUTH-06-T03 | AUTH-06 | Login, PIN & session | AC4 | Signed in as MCP-A on Change PIN | Fixtures in the shared setup | Enter a wrong current PIN and submit. | `Current PIN is incorrect`; **not** sent back to login. | Critical |
| AUTH-06-T04 | AUTH-06 | Login, PIN & session | AC5 | WTR-A signed in on DEV-1<br>**Fails until AUTH-D2 is fixed** — expected result is the target | Fixtures in the shared setup | Owner switches WTR-A off (Staff screen). On DEV-1, open any screen that loads data. Then try to sign in again as WTR-A. | DEV-1 returns to Login with `Your account is inactive.` in red; nothing of the session remains. The new sign-in shows `Your account is inactive.` (Today: DEV-1 keeps working until logout.) | Critical |
| AUTH-06-T05 | AUTH-06 | Login, PIN & session | Alt: rejected restaurant | OWN-A signed in | Fixtures in the shared setup | Ask a super admin to reject REST-A. Send the app to the background and bring it back. | The Rejected screen is shown (ONB). Restore REST-A afterwards. | Medium |
| AUTH-06-T06 | AUTH-06 | Login, PIN & session | AC7 | WTR-A signed in on DEV-1<br>**Fails until AUTH-D2 is fixed** — expected result is the target | Fixtures in the shared setup | Ask a super admin to switch REST-A off. On DEV-1, pull to refresh on Home. | Login screen with `Your restaurant is inactive.` in red. Restore REST-A afterwards. (Today: keeps working.) | Critical |
| AUTH-06-T07 | AUTH-06 | Login, PIN & session | AC8 | OWN-A signed in, on Home (app kept in the foreground)<br>**Fails until AUTH-D2 is fixed** — expected result is the target | Fixtures in the shared setup | Ask a super admin to set REST-A back to Pending. Without leaving the app, pull to refresh on Home. | The Pending-approval screen replaces Home; OWN-A is still signed in (no Login screen). After the super admin approves again, the app returns to Home. (Today: Home keeps working until the next start / foreground.) | Critical |
