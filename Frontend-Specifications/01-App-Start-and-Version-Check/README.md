# 01 — App start & version check

**Screens:** Splash, Force Update (`Update Required` / `Unable to connect`).

**Use cases:** CFG-01, FE-01 · **Test cases:** [developer](../../Frontend-Test-Cases/01-App-Start-and-Version-Check/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/01-App-Start-and-Version-Check/Tester-UI-Test-Cases.md)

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
| [CFG-01](../../features/app-configuration/01-get-app-configuration.md) | Get the app configuration | any (no sign-in) | — (used by FE-01) | Anyone can read the app configuration (versions per platform, store links) without signing in. | 0 | 7 |

- **FE-01**: specified in full below, in [FE-01](#fe-01--check-the-app-version-at-start-and-on-return).

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-AUTH-01 | Before sign-in or any other screen, check the installed version against the server's. Block an outdated app with `Update Required` and a store link. Block with `Unable to connect` if the first check fails. | all | **New (FE-01)** | [FE-01](../01-App-Start-and-Version-Check/README.md#fe-01--check-the-app-version-at-start-and-on-return) |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Screen / trigger | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| App start, return to the foreground | `GET /api/app-configuration` | P | Every launch and every return to the app | any | [CFG](../../features/app-configuration/api-contract.md) |

## 7. Waiting on the server

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Forced update from the server side | 426 / `APP_UPDATE_REQUIRED`, `SESSION_OUTDATED` | none yet | **The app handles them; the API never sends them** (FE-Q3) |
| Version per platform | iOS fields used by the app | CFG-Q1 | The app reads only `android_p1` / `android_play_store` (FE-Q4) |

## 8. Open questions

- [FE-Q1](../../Frontend-Review/Open-Questions.md#fe-q1--should-the-app-open-offline-h)
- [FE-Q2](../../Frontend-Review/Open-Questions.md#fe-q2--different-or-older-m)
- [FE-Q3](../../Frontend-Review/Open-Questions.md#fe-q3--will-the-api-reject-old-builds-itself-h)
- [FE-Q4](../../Frontend-Review/Open-Questions.md#fe-q4--ios-l)
- [FE-Q5](../../Frontend-Review/Open-Questions.md#fe-q5--update-the-cfg-feature-spec-m)

---

## FE-01 — Check the app version at start and on return

### Summary

Every time the app starts or comes back to the foreground, it asks the server for the latest app version. If the installed version isn't the latest, the whole app is replaced by an `Update Required` screen with a link to the store, so outdated builds can't take orders. If the very first check fails, the app shows `Unable to connect` with `Retry` instead of opening. Added to the app on 2026-12-01; the [CFG](../../features/app-configuration/) spec, which still says the app doesn't call the endpoint, predates it.

### Prerequisites

- **Backend:** `GET /api/app-configuration` ([CFG api-contract](../../features/app-configuration/api-contract.md)), public.
- **Data:** one `app_configuration` row with `android_p1` and `android_play_store` ([CFG data-model](../../features/app-configuration/data-model.md)).
- **Depends on:** [AUTH-06](../../features/auth/06-resume-or-end-session.md) (session restore runs alongside it).

### Actors & preconditions

- **Actor:** system, for every user, signed in or not.
- **Trigger:** app start; app returns to the foreground; any API reply with HTTP 426 or code `APP_UPDATE_REQUIRED`.
- **Preconditions:** none.

### Main flow

1. On start, the app shows the splash screen and requests the app configuration.
2. The app compares the server's `android_p1` with the installed `versionName`, after trimming spaces.
3. If they're equal, or `android_p1` is empty or missing, the app carries on to Login or the signed-in screen.
4. If they differ, the app shows `Update Required` instead of everything else, with `Installed v<installed>  ·  Latest v<server>`.
5. `Update Now` opens the server's `android_play_store` link, else the Play Store app, else the Play Store web page.
6. Each time the app returns to the foreground, steps 1–4 run again without the splash screen.

### Alternative flows

- **First check fails (no network, 404, 500, timeout).** `Unable to connect`: `We could not check for updates. Check your internet connection and try again.`, button `Retry` (spinner while checking). **Conflicts with AUTH-06 AC1** (open offline): FE-Q1.
- **A later check fails.** The app stays usable; only a failed first check blocks.
- **Installed version newer than the server's.** Treated as outdated, because the check is "equal", not "older than": FE-Q2.
- **Server answers 426 / `APP_UPDATE_REQUIRED` on any call.** `Update Required` at once. The API never sends this today: FE-Q3.
- **401 with `SESSION_OUTDATED` on any call** (including `/auth/`). The session ends as in AUTH-06. Never sent today: FE-Q3.
- **Non-JSON reply.** Counts as "no version", so the app opens (fails open).
- **iOS.** Uses `android_p1` and the Android store links: FE-Q4.

### Acceptance criteria

1. Given the server's version equals the installed one, when the app starts, then it opens normally (Login or the signed-in screen).
2. Given the server's version differs, when the app starts (any role, signed in or not), then only `Update Required` shows, with `A new version of WhizEats Lite is available. Please update the app to continue.`, `Update Now` and `Installed v<installed>  ·  Latest v<server>`.
3. Given (2), when the user taps `Update Now`, then the store opens on WhizEats Lite.
4. Given no network (or any failure) on the first check, then `Unable to connect`, the text above, `Retry` and `Installed v<installed>` show, and nothing else can be reached.
5. Given (4), when the network returns and the user taps `Retry`, then the button shows a spinner and the app opens (or shows `Update Required`).
6. Given a signed-in user and a new server version, when the app returns to the foreground, then `Update Required` replaces the app, and the session stays stored.
7. Given a successful first check, when a later check fails, then the app stays usable.

### Platform notes

#### POS API
`GET /api/app-configuration`, no token, no rate limit (CFG-D1). The app reads `data.android_p1` and `data.android_play_store` only. The app sends `X-App-Version` and `X-App-Platform` on every call. The API ignores them today and never answers 426 / `APP_UPDATE_REQUIRED` / `SESSION_OUTDATED` (FE-Q3).

#### Data — MySQL
Reads the single `app_configuration` row (CFG-D2). Nothing written.

#### POS app
`ForceUpdateScreen` (`src/app/auth/`), chosen by `RootNavigator` before every other screen when `versionStatus` is `outdated` or `error`. `checkAppVersion` runs from `appInitializer` and on every `AppState` change to `active`. The 426 handler is set by `setForceUpdateHandler`. Installed version: native `AppInfo.versionName`.

#### Super-admin panel
Not touched. The row is maintained by SQL (CFG).

#### Integrations
Google Play Store (`market://details?id=com.whizeats.lite`, then `https://play.google.com/store/apps/details?id=com.whizeats.lite`).

### Configuration
Data-driven: the latest version and store link (`app_configuration`). Hard-coded: the package name, the comparison rule, the texts.

### Out of scope
Optional ("soft") updates and the `p2` / `p3` tiers, `p2_frequency`, `force_logout_timestamp`, `last_updated_secrets_timestamp`: the app doesn't use them (CFG-Q1).

### Open questions
- FE-Q1, FE-Q2, FE-Q3, FE-Q4 in [Open-Questions.md](../../Frontend-Review/Open-Questions.md).
