# 01 — App start & version check

**Screens:** Splash, Force Update (`Update Required` / `Unable to connect`).

**Use cases:** CFG-01, FE-01, FE-09 · **Test cases:** [developer](../../Frontend-Test-Cases/01-App-Start-and-Version-Check/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/01-App-Start-and-Version-Check/Tester-UI-Test-Cases.md)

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
- **FE-09**: specified in full below, in [FE-09](#fe-09--sign-out-when-the-server-forces-a-logout) (target, CFG-D3).

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-AUTH-01 | Before sign-in or any other screen, check the installed version against the server's. Block an outdated app with `Update Required` and a store link. Block with `Unable to connect` if the first check fails. | all | **New (FE-01)** | [FE-01](../01-App-Start-and-Version-Check/README.md#fe-01--check-the-app-version-at-start-and-on-return) |
| FR-AUTH-11 | Forced logout: store the sign-in time (epoch ms) on sign-in; on each configuration check while signed in, sign out if `force_logout_timestamp` is later; otherwise do nothing. | all | **Target CFG-D3** (*To fix* 2026-12-10) | [FE-09](#fe-09--sign-out-when-the-server-forces-a-logout) |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Screen / trigger | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| App start, return to the foreground | `GET /api/app-configuration` | P | Every launch and every return to the app; reads `android_p1`, `android_play_store` and (target, CFG-D3) `force_logout_timestamp` | any | [CFG](../../features/app-configuration/api-contract.md) |

## 7. Waiting on the server

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Forced update from the server side | 426 / `APP_UPDATE_REQUIRED`, `SESSION_OUTDATED` | none yet | **The app handles them; the API never sends them** (FE-Q3) |
| Version per platform | iOS fields used by the app | CFG-Q1 | The app reads only `android_p1` / `android_play_store` (FE-Q4) |

## 8. Open questions

- [FE-Q1](../../Frontend-Review/Open-Questions.md#fe-q1--should-the-app-open-offline-h)
- [FE-Q2](../../Frontend-Review/Open-Questions.md#fe-q2--different-or-older-m) (resolved 2026-12-17)
- [FE-Q22](../../Frontend-Review/Open-Questions.md#fe-q22--versions-that-are-not-plain-numbers-l) (resolved 2026-12-17)
- [FE-Q3](../../Frontend-Review/Open-Questions.md#fe-q3--will-the-api-reject-old-builds-itself-h)
- [FE-Q4](../../Frontend-Review/Open-Questions.md#fe-q4--ios-l)
- [FE-Q5](../../Frontend-Review/Open-Questions.md#fe-q5--update-the-cfg-feature-spec-m)
- [CFG-Q2](../../features/app-configuration/README.md#cross-cutting-open-questions) (FE-09)

---

## FE-01 — Check the app version at start and on return

### Summary

Every time the app starts or comes back to the foreground, it asks the server for the minimum app version it must have (`android_p1`, decided 2026-12-17; before, it was treated as the latest version). If the installed version is older than that, the whole app is replaced by an `Update Required` screen with a link to the store, so outdated builds can't take orders. If the very first check fails, the app shows `Unable to connect` with `Retry` instead of opening. Added to the app on 2026-12-01; the [CFG](../../features/app-configuration/) spec, which still says the app doesn't call the endpoint, predates it.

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
2. **`android_p1` is the minimum version the app must have (decided 2026-12-17, CFG-Q1 for p1).** It is not "the latest version": publishing a newer build on the store forces nobody to update; the owner of the server raises `android_p1` only for a release that must be installed (a "p1 release"). Until then, an installed app of any older version that is still the same as or newer than `android_p1` runs as it is, with no extra screen. The app compares the server's `android_p1` with the installed `versionName`, after trimming spaces. *Rule decided 2026-12-17 (FE-Q2); built in the app 2026-12-17:* the app is outdated **only when the installed version is older than `android_p1`.** The two are compared as numbers, part by part from the left (`1.0.10` is newer than `1.0.9`; a missing part counts as 0, so `1.0` equals `1.0.0`).
3. If the installed version is **the same as or newer than** `android_p1`, or `android_p1` is empty or missing, the app carries on to Login or the signed-in screen. A build newer than the store's (a test or prod APK ahead of the Play Store) therefore opens normally.
4. If the installed version is **older**, the app shows `Update Required` instead of everything else, with `Installed v<installed>  ·  Required v<server>` *(wording proposed 2026-12-17 and built in the app 2026-12-17; before: `Latest v<server>`, because the value was treated as the latest version)*.
   - *Original text (history, until 2026-12-17):* "2. The app compares the server's `android_p1` with the installed `versionName`, after trimming spaces. 3. If they're equal, or `android_p1` is empty or missing, the app carries on … 4. If they differ, the app shows `Update Required` …". Built as an exact-match check: any difference blocked the app, also a newer installed build (seen on a phone with installed v1.0.8 and latest v1.0.7).
5. `Update Now` opens the server's `android_play_store` link, else the Play Store app, else the Play Store web page.
6. Each time the app returns to the foreground, steps 1–4 run again without the splash screen.

### Alternative flows

- **First check fails (no network, 404, 500, timeout).** `Unable to connect`: `We could not check for updates. Check your internet connection and try again.`, button `Retry` (spinner while checking). *Decided 2026-12-17 (FE-Q1, option a):* this stays, also for a signed-in user, so with no network the app cannot be opened; AUTH-06 AC1 is changed to say so. *Before (history): "Conflicts with AUTH-06 AC1 (open offline): FE-Q1."*
- **A later check fails.** The app stays usable; only a failed first check blocks.
- **Installed version newer than the server's (for example installed v1.0.8, Play Store v1.0.7).** *Decided 2026-12-17 (FE-Q2); built in the app 2026-12-17:* the app opens normally; `Update Required` does not show. *Until it is built (history):* treated as outdated, because the check is "equal", not "older than", and the user is asked to downgrade.
- **A version that is not made of numbers** (for example `1.0.0-beta`, or a store value that cannot be read). *Resolved 2026-12-17 (FE-Q22), as proposed; built in the app 2026-12-17:* a leading `v` is ignored; only the leading numbers are read, so `1.0.0-beta` is read as `1.0.0`; an unreadable or empty `android_p1` opens the app (fails open, as for a missing `android_p1`).
- **Server answers 426 / `APP_UPDATE_REQUIRED` on any call.** `Update Required` at once. The API never sends this today: FE-Q3.
- **401 with `SESSION_OUTDATED` on any call** (including `/auth/`). The session ends as in AUTH-06. Never sent today: FE-Q3.
- **Non-JSON reply.** Counts as "no version", so the app opens (fails open).
- **iOS.** Uses `android_p1` and the Android store links: FE-Q4.

### Acceptance criteria

1. Given the server's version equals the installed one, when the app starts, then it opens normally (Login or the signed-in screen).
2. Given the server's version is **newer** than the installed one (installed `1.0.7`, server `1.0.8`), when the app starts (any role, signed in or not), then only `Update Required` shows, with `A new version of WhizEats Lite is available. Please update the app to continue.`, `Update Now` and `Installed v<installed>  ·  Required v<server>`.
3. Given (2), when the user taps `Update Now`, then the store opens on WhizEats Lite.
4. Given no network (or any failure) on the first check, then `Unable to connect`, the text above, `Retry` and `Installed v<installed>` show, and nothing else can be reached.
5. Given (4), when the network returns and the user taps `Retry`, then the button shows a spinner and the app opens (or shows `Update Required`).
6. Given a signed-in user and a new server version, when the app returns to the foreground, then `Update Required` replaces the app, and the session stays stored.
7. Given a successful first check, when a later check fails, then the app stays usable.
8. **(FE-Q2, built in the app 2026-12-17)** Given the installed version is **newer** than the server's (installed `1.0.8`, server `1.0.7`), when the app starts or returns to the foreground, then it opens normally and `Update Required` does not show.
9. **(FE-Q2, built in the app 2026-12-17)** Given the installed version `1.0.9` and the server's `1.0.10`, then `Update Required` shows; given installed `1.0.10` and server `1.0.9`, then the app opens. The parts are compared as numbers, not as text.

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
Data-driven: the minimum required version (`android_p1`) and the store link (`app_configuration`). Both are changed by hand in the database; there is no admin-panel field for them (decided 2026-12-17). Hard-coded: the package name, the comparison rule, the texts.

### Out of scope
Optional ("soft") updates and the `p2` / `p3` tiers, `p2_frequency`, `last_updated_secrets_timestamp`: the app doesn't use them (CFG-Q1). `force_logout_timestamp`: see [FE-09](#fe-09--sign-out-when-the-server-forces-a-logout).

### Open questions
- FE-Q1, FE-Q2 (resolved 2026-12-17), FE-Q3, FE-Q4, FE-Q22 (resolved 2026-12-17) in [Open-Questions.md](../../Frontend-Review/Open-Questions.md).

---

## FE-09 — Sign out when the server forces a logout

### Summary

The server can sign every device out at once by setting `force_logout_timestamp` in `app_configuration` (epoch milliseconds). The app keeps the time of its last sign-in on the device. Each time it reads the app configuration, a signed-in app compares the two: if the server's time is later than the sign-in time, the app signs out; otherwise it does nothing. Users who sign in after the server's time stay signed in.

**Status: target, [CFG-D3](../../features/app-configuration/README.md#decisions) *To fix* (2026-12-10).** Today the app receives the field (`AppConfigRespose` in `src/models/auth.models.ts`) but doesn't use it, and stores no sign-in time (checked in `POS_APP` commit `fb3e6d2`, 2026-12-09).

### Prerequisites

- **Backend:** `GET /api/app-configuration` ([CFG-01](../../features/app-configuration/01-get-app-configuration.md)); no API change needed.
- **Data:** `app_configuration.force_logout_timestamp`, epoch milliseconds, 0 = never ([CFG data-model](../../features/app-configuration/data-model.md)).
- **Depends on:** [FE-01](#fe-01--check-the-app-version-at-start-and-on-return) (when the configuration is read), [AUTH-02](../../features/auth/02-sign-in-with-pin.md) (sign-in), [AUTH-06](../../features/auth/06-resume-or-end-session.md) (how a session ends on the device).

### Actors & preconditions

- **Actor:** system; the super admin or developer sets the value by SQL.
- **Trigger:** the app reads the app configuration: at start, on each return to the foreground, and on `Retry` (FE-01).
- **Preconditions:** a user is signed in on the device.

### Main flow

1. **Sign-in.** When a sign-in succeeds, the app stores the current time on the device as the last sign-in time, in epoch milliseconds (e.g. `1796877000000` for 2026-12-10 10:00 IST). Each new sign-in replaces it.
2. **Sign-out.** Signing out (`Logout`, or a session ended as in AUTH-06) removes it with the rest of the session data.
3. **Check.** Each time the configuration is read while a user is signed in, the app compares `force_logout_timestamp` with the stored sign-in time.
4. **Server time later** (`force_logout_timestamp` > sign-in time): the app signs out on the device as in AUTH-06 step 5 (cancels other requests, wipes storage, resets data) and shows the Login phone step.
5. **Otherwise** (equal, earlier, or 0): nothing happens.

To force everyone out, the value is set to the current time in milliseconds, for example `UPDATE app_configuration SET force_logout_timestamp = ROUND(UNIX_TIMESTAMP(NOW(3)) * 1000);`. Devices signed in before that moment are signed out at their next start or return; anyone who signs in afterwards stays signed in.

### Alternative flows

- **Nobody signed in.** No comparison; Login shows as usual.
- **`force_logout_timestamp` is 0** (the default). Nobody is signed out.
- **The configuration can't be read.** No comparison; FE-01's rules apply (`Unable to connect` on the first check only).
- **The app is outdated as well.** `Update Required` shows (FE-01); the sign-out still happens, so after updating the user sees Login.
- **Signed in before this feature shipped** (no stored sign-in time). Open: CFG-Q2.
- **The Login message, and whether the server token is deleted too.** Open: CFG-Q2.

### Acceptance criteria

*All fail until CFG-D3 is fixed.*

1. Given a user signs in, then the device stores the sign-in time in epoch milliseconds.
2. Given a signed-in user and `force_logout_timestamp` set later than their sign-in, when the app starts or returns to the foreground, then the user is signed out, the Login phone step shows, and no data of the session remains on the device.
3. Given (2), when the user signs in again, then they stay signed in on later starts and returns (their sign-in is now later than the server's time).
4. Given `force_logout_timestamp` earlier than the sign-in time, or equal to it, or 0, then nothing happens.
5. Given nobody is signed in, then the value has no effect.
6. Given the user signs out, then the stored sign-in time is removed.

### Platform notes

#### POS API
Not touched: the field is already returned (CFG-01).

#### Data — MySQL
`app_configuration.force_logout_timestamp` (bigint), set by SQL. No panel page.

#### POS app
To build: store the sign-in time on a successful sign-in (and include its key in the keys wiped on sign-out); in `checkAppVersion` (or right after it), compare `config.force_logout_timestamp` with it and sign out on the device as `expireSession` does.

#### Super-admin panel
Not touched (no page for the configuration).

#### Integrations
None.

### Configuration
Data-driven: `force_logout_timestamp`.

### Out of scope
Signing out one user or one restaurant (the value applies to every device); a panel page to set it.

### Open questions
- [CFG-Q2](../../features/app-configuration/README.md#cross-cutting-open-questions): users signed in before the feature ships, the Login message, the server token, and the device clock.
