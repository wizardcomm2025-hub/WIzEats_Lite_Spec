# 01 — App start & version check: tester UI test cases

**Screens:** Splash, Force Update (`Update Required` / `Unable to connect`). · **Spec:** [01-App-Start-and-Version-Check](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **10 cases**

> Copied from `features/*/test-cases/` at spec commit `404f820`, re-synced 2026-12-04 for the ORD-D3 app fix and the DLV, KITCH and WAIT app fixes (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## CFG-01 — Get the app configuration

No tester cases in the source: [01-get-app-configuration.md](../../features/app-configuration/01-get-app-configuration.md) has no screen of its own (it is tested through other screens).


## FE-01 (new frontend use case)

Use case: [01-App-Start-and-Version-Check spec](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md). Written from the app code; these cases exist only here.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| FE-01-T01 | FE-01 | App start & version check | AC1 — up-to-date app opens | Server's latest version = the installed version. Not signed in. | Installed version (Settings → Apps → WhizEats Lite) | Open the app. | Splash screen, then Login. No update screen. | Critical |
| FE-01-T02 | FE-01 | App start & version check | AC2 — outdated app is blocked | Developer sets the server's latest version to `9.9.9`. | `9.9.9` | Open the app. | Full screen: title `Update Required`, text `A new version of WhizEats Lite is available. Please update the app to continue.`, button `Update Now`, and small text `Installed v<installed>  ·  Latest v9.9.9`. No Login, menu or back navigation. | Critical |
| FE-01-T03 | FE-01 | App start & version check | AC3 — Update Now opens the store | As T02 | — | Tap `Update Now`. | The Play Store opens on WhizEats Lite (or the browser on the Play Store page if the Play Store app is missing). | High |
| FE-01-T04 | FE-01 | App start & version check | AC4 — no network at start | Airplane mode on. Signed in or not. | — | Open the app. | Full screen: title `Unable to connect`, text `We could not check for updates. Check your internet connection and try again.`, button `Retry`, small text `Installed v<installed>`. The bottom banner shows `No Internet Connection`. **Note:** this blocks a signed-in user, which conflicts with [AUTH-06](../../features/auth/06-resume-or-end-session.md) AC1 ("opens without PIN, even offline"). See FE-Q1. | Critical |
| FE-01-T05 | FE-01 | App start & version check | AC5 — Retry after the network is back | As T04 | — | Turn airplane mode off. Tap `Retry`. | The button shows a spinner while checking, then the app opens (Login, or the signed-in screen without asking for the PIN). | High |
| FE-01-T06 | FE-01 | App start & version check | AC6 — new version published while the app is open | Signed in as WTR-A on Home. Developer then sets the latest version to `9.9.9`. | `9.9.9` | Press Home on the device, then reopen the app from recent apps. | `Update Required` replaces the app. After updating (or after the developer restores the version and you reopen it), the user is still signed in. | High |
| FE-01-T07 | FE-01 | App start & version check | AC7 — network lost later doesn't block | Signed in as WTR-A. The app started normally. | — | Turn on airplane mode. Leave the app and return. | The app stays usable (cached screens). No `Unable to connect` screen. The banner shows `No Internet Connection`. | Medium |
| FE-01-T08 | FE-01 | App start & version check | AC2 for every role | Server version `9.9.9` | OWN-A, WTR-A, CHF-A | Open the app signed in as each user in turn. | `Update Required` for all three. The chef doesn't reach the KOT screen. | High |
| FE-01-T09 | FE-01 | App start & version check | Installed version newer than the server's | Developer sets the server's latest version lower than installed (e.g. `1.0.6` with `1.0.7` installed). | `1.0.6` | Open the app. | **Blocked: FE-Q2.** Today `Update Required` shows with `Latest v1.0.6`, and `Update Now` opens the store at the same version. | Medium |
| FE-01-T10 | FE-01 | App start & version check | Phone and tablet | Server version `9.9.9` | Phone; tablet in landscape | Open the app on each device. | The screen text is centred and the button is full width on both. Nothing is cut off. | Low |
