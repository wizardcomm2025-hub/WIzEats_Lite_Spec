# 01 — App start & version check: tester UI test cases

**Screens:** Splash, Force Update (`Update Required` / `Unable to connect`). · **Spec:** [01-App-Start-and-Version-Check](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **13 cases**

> Copied from `features/*/test-cases/` at spec commit `9b23b64`, re-synced 2026-12-09 for the HIST-D2 and RPT-D3 app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## CFG-01 — Get the app configuration

No tester cases in the source: [01-get-app-configuration.md](../../features/app-configuration/01-get-app-configuration.md) has no screen of its own (it is tested through other screens).


## FE-01 (new frontend use case)

Use case: [01-App-Start-and-Version-Check spec](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md). Written from the app code; these cases exist only here.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-01-T01 | FE-01 | App start & version check | AC1 — up-to-date app opens | Server's latest version = the installed version. Not signed in. | Installed version (Settings → Apps → WhizEats Lite) | Open the app. | Splash screen, then Login. No update screen. | Critical |
| FE-01-T02 | FE-01 | App start & version check | AC2 — outdated app is blocked | Developer sets the server's latest version to `9.9.9`. | `9.9.9` | Open the app. | Full screen: title `Update Required`, text `A new version of WhizEats Lite is available. Please update the app to continue.`, button `Update Now`, and small text `Installed v<installed>  ·  Required v9.9.9`. No Login, menu or back navigation. | Critical |
| FE-01-T03 | FE-01 | App start & version check | AC3 — Update Now opens the store | As T02 | — | Tap `Update Now`. | The Play Store opens on WhizEats Lite (or the browser on the Play Store page if the Play Store app is missing). | High |
| FE-01-T04 | FE-01 | App start & version check | AC4 — no network at start | Airplane mode on. Signed in or not. | — | Open the app. | Full screen: title `Unable to connect`, text `We could not check for updates. Check your internet connection and try again.`, button `Retry`, small text `Installed v<installed>`. The bottom banner shows `No Internet Connection`. **Note (decided 2026-12-17, FE-Q1 option a):** this blocks a signed-in user too, as intended; [AUTH-06](../../features/auth/06-resume-or-end-session.md) AC1 now says the first version check must succeed first. After `Retry` with the network back, the app opens without asking for the PIN (T05). | Critical |
| FE-01-T05 | FE-01 | App start & version check | AC5 — Retry after the network is back | As T04 | — | Turn airplane mode off. Tap `Retry`. | The button shows a spinner while checking, then the app opens (Login, or the signed-in screen without asking for the PIN). | High |
| FE-01-T06 | FE-01 | App start & version check | AC6 — new version published while the app is open | Signed in as WTR-A on Home. Developer then sets the latest version to `9.9.9`. | `9.9.9` | Press Home on the device, then reopen the app from recent apps. | `Update Required` replaces the app. After updating (or after the developer restores the version and you reopen it), the user is still signed in. | High |
| FE-01-T07 | FE-01 | App start & version check | AC7 — network lost later doesn't block | Signed in as WTR-A. The app started normally. | — | Turn on airplane mode. Leave the app and return. | The app stays usable (cached screens). No `Unable to connect` screen. The banner shows `No Internet Connection`. | Medium |
| FE-01-T08 | FE-01 | App start & version check | AC2 for every role | Server version `9.9.9` | OWN-A, WTR-A, CHF-A | Open the app signed in as each user in turn. | `Update Required` for all three. The chef doesn't reach the KOT screen. | High |
| FE-01-T09 | FE-01 | App start & version check | AC8 — installed version newer than the server's (rule decided 2026-12-17, FE-Q2) | Developer sets the server's latest version lower than installed (e.g. `1.0.6` with `1.0.7` installed). | `1.0.6` | Open the app. | The app opens normally (Login or the signed-in screen); no `Update Required`. Also try `1.0.7` latest with `1.0.8` installed. *Built in the app 2026-12-17 (FE-Q2).* *Before (history):* `Update Required` showed with `Latest v1.0.6`, and `Update Now` opened the store at the same version. | Medium |
| FE-01-T10 | FE-01 | App start & version check | Phone and tablet | Server version `9.9.9` | Phone; tablet in landscape | Open the app on each device. | The screen text is centred and the button is full width on both. Nothing is cut off. | Low |

## FE-09 (new frontend use case)

Use case: [01-App-Start-and-Version-Check spec](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md#fe-09--sign-out-when-the-server-forces-a-logout). Target of [CFG-D3](../../features/app-configuration/README.md#decisions) (*To fix*, 2026-12-10): all three cases fail until it is fixed. A developer sets the value by SQL in `app_configuration`; "now in ms" means `ROUND(UNIX_TIMESTAMP(NOW(3)) * 1000)`. The server's latest version equals the installed one.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-09-T01 | FE-09 | App start & version check | AC2, AC6 — forced logout signs out a user signed in earlier. Fails until CFG-D3 is fixed | Signed in as WTR-A on a phone; `force_logout_timestamp` 0 | `force_logout_timestamp` = now in ms | (1) Developer sets the value to now in ms. (2) Put the app in the background and bring it back. (3) Close the app fully and open it again. | (2) The app signs out and shows the Login phone step. (3) Login still shows; no orders, menu or user data of the session show anywhere. The message on Login: **Blocked: CFG-Q2** (b). | Critical |
| FE-09-T02 | FE-09 | App start & version check | AC3 — signing in again after the forced logout. Fails until CFG-D3 is fixed | After T01 | WTR-A's PIN | Sign in as WTR-A. Put the app in the background and bring it back; then close and reopen it. | The user stays signed in each time; no second sign-out. | Critical |
| FE-09-T03 | FE-09 | App start & version check | AC4, AC5 — earlier value, 0, signed out. Fails until CFG-D3 is fixed | Signed in as OWN-A | `force_logout_timestamp` = a time before the sign-in (e.g. now in ms − 86400000); then 0 | (1) Set the earlier value; reopen the app. (2) Set 0; reopen the app. (3) Log out; set now in ms; reopen the app. | (1) and (2): still signed in. (3) Login shows as usual, and signing in works and stays signed in. | High |
