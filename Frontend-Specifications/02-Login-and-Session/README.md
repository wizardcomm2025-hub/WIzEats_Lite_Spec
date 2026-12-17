# 02 — Login, PIN & session

**Screens:** Login (phone step, PIN step, Forgot PIN), Change PIN, Logout dialog.

**Use cases:** AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, AUTH-06 · **Test cases:** [developer](../../Frontend-Test-Cases/02-Login-and-Session/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/02-Login-and-Session/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

```
App start
├── Force Update ............ Update Required / Unable to connect        (FE-01)
├── Splash
├── Login ................... phone step → PIN step (Forgot PIN)          (AUTH-01/02/03)
│   └── Restaurant registration (new number)                           (ONB-01)
├── Pending approval / Rejected                                         (ONB-02)
├── Change PIN (forced) .................................................(AUTH-04)
└── Main app (by role) ↓
```

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [AUTH-01](../../features/auth/01-check-phone.md) | Check a phone number | anyone | Login — phone | The user enters a mobile number. Known numbers go to the PIN step, new ones to registration. | 12 | 17 |
| [AUTH-02](../../features/auth/02-sign-in-with-pin.md) | Sign in with PIN | O, W, C | Login — PIN | A known user enters their 6-digit PIN and lands on their role's screen. | 16 | 18 |
| [AUTH-03](../../features/auth/03-reset-forgotten-pin.md) | Reset a forgotten PIN | O, W, C | Login — PIN | `Forgot PIN?` e-mails a new PIN and forces a change. | 9 | 15 |
| [AUTH-04](../../features/auth/04-change-pin.md) | Change PIN | signed in | Change PIN | Current PIN plus a new one twice. Forced after a reset. | 13 | 15 |
| [AUTH-05](../../features/auth/05-log-out.md) | Log out | signed in | Drawer / rail | Logout after confirming; everything but the printer is cleared. | 9 | 9 |
| [AUTH-06](../../features/auth/06-resume-or-end-session.md) | Resume or end a session | system | all | The stored session is resumed at start. A 401, or an X-D2 403 for a switched-off user or restaurant, ends it; "not approved" opens Pending approval. | 7 | 10 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-AUTH-02 | Sign in with a 10-digit mobile number, then a 6-digit PIN. The phone step tells new numbers apart from existing ones. | all | In app | [AUTH-01](../../features/auth/01-check-phone.md), [AUTH-02](../../features/auth/02-sign-in-with-pin.md) |
| FR-AUTH-03 | Reset a forgotten PIN by e-mail from the PIN step. | all | In app | [AUTH-03](../../features/auth/03-reset-forgotten-pin.md) |
| FR-AUTH-04 | Force a PIN change at sign-in after a reset or a default PIN (`mustChangePin`), with no other way into the app. | all | In app | [AUTH-04](../../features/auth/04-change-pin.md) |
| FR-AUTH-05 | Log out with confirmation from the drawer or rail. Clear every stored key except the printer, and reset all screens. | all | In app | [AUTH-05](../../features/auth/05-log-out.md) |
| FR-AUTH-06 | Resume the stored session at start without asking for the PIN. | all | In app. **Not possible offline since 2026-12-01: the first version check must succeed (FR-AUTH-01; decided 2026-12-17, FE-Q1 option a)** | [AUTH-06](../../features/auth/06-resume-or-end-session.md) |
| FR-AUTH-07 | End the session on any 401 outside `/auth/` (or `SESSION_OUTDATED`). Show `Your session has ended. Please log in again.` Act once for several 401s. | all | In app (`SESSION_OUTDATED` never sent by the API: FE-Q3) | [AUTH-06](../../features/auth/06-resume-or-end-session.md), [FE-05](../04-App-Shell-Navigation-and-Errors/README.md#fe-05--show-server-and-network-errors) |
| FR-AUTH-08 | When the user or restaurant is switched off, or approval is withdrawn, sign out with the server's message or show the Pending-approval screen. | all | In app since 2026-12-02 (AUTH-D2 / X-D2 fixed) | [AUTH-06](../../features/auth/06-resume-or-end-session.md) |
| FR-AUTH-09 | Token expiry: sessions don't expire. Switched-off users are stopped by FR-AUTH-08. | — | Accepted X-D3 | [project-overview.md](../../project-overview.md#known-gaps-and-targets) |
| FR-AUTH-14 | User profile for staff (own name, phone, PIN change from settings) | — | Not in app (only the forced PIN change and the own-row view exist) | gap §4 |

## 4. Workflow

### W1. Start the app and sign in (all roles)

| # | Step | Screen | Spec |
|---|---|---|---|
| 1 | The app opens; the version is checked; the session is restored | Splash → Force Update if outdated or offline | FE-01, AUTH-06 |
| 2 | Enter the 10-digit mobile number; `Continue` | Login, phone step | AUTH-01 |
| 3 | Enter the 6-digit PIN; `Login` (or `Forgot PIN?`) | Login, PIN step | AUTH-02, AUTH-03 |
| 4 | → Pending approval, Change PIN, or the role's start screen | — | ONB-02, AUTH-04, FE-03 |

### W13. Log out and hand over the device

Drawer / rail `Logout` → confirm → Login. All local data is cleared except the saved printer. The next user sees only their role's screens. Spec: [AUTH-05](../../features/auth/05-log-out.md), FE-03.

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Login — phone | Mobile number | Required; exactly 10 digits; max 10; number pad; `+91` fixed | `Mobile number is required` · `Enter a valid 10-digit number` | Must start 6–9: `Please enter a valid mobile number` | [AUTH ui-ux](../../features/auth/ui-ux.md) |
| Login — PIN | PIN | 6 digits; non-digits dropped; `Login` disabled until 6 | — | Wrong → `Invalid PIN`; throttled 5/min per phone | AUTH-02 |
| Change PIN | Current / New / Confirm | 6 digits each; confirm = new; new ≠ current; button disabled until all hold | `New PIN and confirmation do not match` · `New PIN must be different from the current PIN` | Wrong current → `Current PIN is incorrect` | AUTH-04 |

## 6. API calls

| Screen / trigger | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Login — phone step | `POST /api/auth/checkPhone` | P | `Continue` | any | [AUTH](../../features/auth/api-contract.md) |
| Login — PIN step | `POST /api/auth/loginPin` | P | `Login` | any | AUTH |
| Login — Forgot PIN | `POST /api/auth/forgotPin` | P | `Forgot PIN?` | any | AUTH |
| Change PIN | `POST /api/auth/changePin` | T | `Change PIN` | any signed-in user | AUTH |
| Logout (drawer, rail, Change PIN) | `POST /api/auth/logout` | T | Confirm | any signed-in user | AUTH |
| Signed in (start, return), Pending approval, Profile | `POST /api/restaurants/showDetails` | T | Start, every return to the app, `Check Approval Status`, opening Profile | any (exempt from the approval check, X-D2) | [RST](../../features/restaurant-settings/api-contract.md) |

## 7. Waiting on the server

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Sign out switched-off users | 403 states in the tenant middleware | X-D2 / AUTH-D2 | Fixed 2026-12-02 (server and app) |

## 8. Open questions

- [FE-Q1](../../Frontend-Review/Open-Questions.md#fe-q1--should-the-app-open-offline-h)
- [FE-Q20](../../Frontend-Review/Open-Questions.md#fe-q20--defects-found-in-the-feature-test-files-l)
