# App configuration

One public endpoint, `GET /api/app-configuration`, returns the single row of the `app_configuration` table: app version numbers per platform, a force-logout time, a secrets-update time and the store links. It was added to the API on 2026-11-30 (commit `6a990c9`). **The POS app doesn't call it yet**, and the meaning of the fields is not defined in the code (open question CFG-Q1). Since 2026-12-10 the meaning of `force_logout_timestamp` is decided: CFG-D3.

The spec records today's behaviour (added 2026-12-02). CFG-D1 and CFG-D2 are accepted; CFG-D3 (force logout in the app) is *To fix*.

**Feature code:** `CFG` (test IDs `CFG-01-D01`, …)

## Use cases

| # | Use case | Actor | Tester file | Developer file |
|---|---|---|---|---|
| 01 | [Get the app configuration](./01-get-app-configuration.md) | Anyone (no sign-in); the POS app once it calls it | — (no screen yet) | [developer](./test-cases/01-get-app-configuration.developer.md) |

## Key concepts

- **App configuration:** one row in `app_configuration`, maintained by SQL (no panel page, no migration). See [data-model.md](./data-model.md).
- **Version tiers:** `ios_p1` / `p2` / `p3` and `android_p1` / `p2` / `p3` hold version strings (default `0.0`), and `p2_frequency` an integer (default 1). `p1` is the minimum required version, changed by hand (decided 2026-12-17). What `p2` and `p3` make the app do is open and deferred (CFG-Q1).
- **Force-logout time:** `force_logout_timestamp` is epoch **milliseconds** (default 0 = never). A signed-in app whose last sign-in is earlier than it signs out (CFG-D3, decided 2026-12-10).
- **Secrets time:** `last_updated_secrets_timestamp` is an integer (default 0); its unit and effect are open (CFG-Q1).

## Documents

- [data-model.md](./data-model.md) · [api-contract.md](./api-contract.md) · [ui-ux.md](./ui-ux.md) · [test-cases/README.md](./test-cases/README.md) · [developer-guide.html](./developer-guide.html)
- Implementation: `laravel-pos-api/api/specs/app-configuration/` (created with the first plan)

## Depends on

- **AUTH** — the force logout (CFG-D3) signs out as [AUTH 06](../auth/06-resume-or-end-session.md) does; the sign-in time is stored on [AUTH 02](../auth/02-sign-in-with-pin.md) sign-in.

## Decisions

Statuses per [conventions.md → Decision status](../../conventions.md#decision-status), set 2026-12-02.

| ID | Status | Short | Tests |
|---|---|---|---|
| CFG-D1 | Accepted | Public, no rate limit, every column returned | 01-D02, 01-D03, 01-D05 |
| CFG-D2 | Accepted | Table has no primary key and no migration; "first row" with several rows; 404 with none | 01-D04, 01-D06 |
| CFG-D3 | To fix (2026-12-10) | App signs out when `force_logout_timestamp` (epoch ms) is later than its last sign-in | FE-09-T01 … T03 ([frontend](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md#fe-09--sign-out-when-the-server-forces-a-logout)) |

- **CFG-D1 — Accepted (new 2026-12-02).** The endpoint needs no token and has no rate limit; it returns the whole row, including `id`, `created_at` and `updated_at`. Nothing in it is secret. A token, if sent, is ignored.
- **CFG-D2 — Accepted (new 2026-12-02).** `app_configuration` has no primary key, no auto-increment and no migration (an exception to the X-D7 target). The service reads `DB::table('app_configuration')->first()` with no order, so with several rows any one may come back; with none the reply is 404 `App configuration not found`.
- **CFG-D3 — To fix (2026-12-10).** *Today:* the app reads the configuration at start, on return and on `Retry`, but ignores `force_logout_timestamp`, and keeps no sign-in time (`POS_APP` commit `fb3e6d2`). *Target:* `force_logout_timestamp` is epoch milliseconds. On every successful sign-in the app stores the current time (epoch ms) on the device; signing out removes it. Each time it reads the configuration while signed in, the app compares: if `force_logout_timestamp` > the stored sign-in time, it signs out on the device as AUTH-06 step 5 does and shows the Login phone step; otherwise it does nothing. 0 never signs anyone out. No API change. Specified in full in [FE-09](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md#fe-09--sign-out-when-the-server-forces-a-logout). Tests: FE-09-T01 … T03 (tester, in `Frontend-Test-Cases/01-App-Start-and-Version-Check/`), `Fails until CFG-D3 is fixed`.

## Cross-cutting open questions

- **CFG-Q1 (open for everything except p1, 2026-12-02):** *Resolved 2026-12-17 for `android_p1` / `ios_p1`:* the value is the **minimum required version**. An app older than it is blocked with `Update Required`; an app at or above it is not told anything. It is changed by hand in the database (no admin-panel field). *Deferred ("later", 2026-12-17):* `p2` / `p3` and `p2_frequency` (for example a dismissible "update available" prompt), `last_updated_secrets_timestamp`. Original question: what the fields mean and what the app must do with them — the p1 / p2 / p3 tiers and `p2_frequency` (e.g. forced vs. suggested update), the unit and effect of `force_logout_timestamp` and `last_updated_secrets_timestamp`, and when the app calls the endpoint (start-up, resume). Needed before the app work is specified; tester cases follow then.
  - _Partly resolved 2026-12-10:_ `force_logout_timestamp` is epoch milliseconds; the app signs out when it is later than the device's last sign-in time, and does nothing otherwise (CFG-D3). Still open: the p1 / p2 / p3 tiers, `p2_frequency` and `last_updated_secrets_timestamp`.
- **CFG-Q2 (open, 2026-12-10):** details of the force logout (CFG-D3). (a) A user signed in before the app stores a sign-in time has none: treat it as 0 (signed out once at the next check, if the value is above 0) or store the current time on the first check (never signed out by an earlier value)? (b) Which message shows on the Login phone step: none, `Your session has ended. Please log in again.` (as AUTH-06), or a new one? (c) Should the app also call `POST /api/auth/logout` so the server deletes the token, or only sign out on the device? (d) The sign-in time comes from the device clock; a device clock set ahead could keep a user signed in. Is that acceptable, or should the sign-in reply carry the server time?

## Feature-wide out of scope

- Editing the configuration (SQL only; no panel page).
