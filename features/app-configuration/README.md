# App configuration

One public endpoint, `GET /api/app-configuration`, returns the single row of the `app_configuration` table: app version numbers per platform, a force-logout time, a secrets-update time and the store links. It was added to the API on 2026-11-30 (commit `6a990c9`). **The POS app doesn't call it yet**, and the meaning of the fields is not defined in the code (open question CFG-Q1).

The spec records today's behaviour (added 2026-12-02). CFG-D1 and CFG-D2 are accepted.

**Feature code:** `CFG` (test IDs `CFG-01-D01`, …)

## Use cases

| # | Use case | Actor | Tester file | Developer file |
|---|---|---|---|---|
| 01 | [Get the app configuration](./01-get-app-configuration.md) | Anyone (no sign-in); the POS app once it calls it | — (no screen yet) | [developer](./test-cases/01-get-app-configuration.developer.md) |

## Key concepts

- **App configuration:** one row in `app_configuration`, maintained by SQL (no panel page, no migration). See [data-model.md](./data-model.md).
- **Version tiers:** `ios_p1` / `p2` / `p3` and `android_p1` / `p2` / `p3` hold version strings (default `0.0`), and `p2_frequency` an integer (default 1). What each tier makes the app do is open (CFG-Q1).
- **Force-logout / secrets times:** `force_logout_timestamp` and `last_updated_secrets_timestamp` are integers (default 0); their unit (seconds or milliseconds) and effect are open (CFG-Q1).

## Documents

- [data-model.md](./data-model.md) · [api-contract.md](./api-contract.md) · [ui-ux.md](./ui-ux.md) · [test-cases/README.md](./test-cases/README.md) · [developer-guide.html](./developer-guide.html)
- Implementation: `laravel-pos-api/api/specs/app-configuration/` (created with the first plan)

## Depends on

- **AUTH** — once the app uses `force_logout_timestamp`, signing out belongs with [AUTH 06](../auth/06-resume-or-end-session.md).

## Decisions

Statuses per [conventions.md → Decision status](../../conventions.md#decision-status), set 2026-12-02.

| ID | Status | Short | Tests |
|---|---|---|---|
| CFG-D1 | Accepted | Public, no rate limit, every column returned | 01-D02, 01-D03, 01-D05 |
| CFG-D2 | Accepted | Table has no primary key and no migration; "first row" with several rows; 404 with none | 01-D04, 01-D06 |

- **CFG-D1 — Accepted (new 2026-12-02).** The endpoint needs no token and has no rate limit; it returns the whole row, including `id`, `created_at` and `updated_at`. Nothing in it is secret. A token, if sent, is ignored.
- **CFG-D2 — Accepted (new 2026-12-02).** `app_configuration` has no primary key, no auto-increment and no migration (an exception to the X-D7 target). The service reads `DB::table('app_configuration')->first()` with no order, so with several rows any one may come back; with none the reply is 404 `App configuration not found`.

## Cross-cutting open questions

- **CFG-Q1 (open, 2026-12-02):** what the fields mean and what the app must do with them — the p1 / p2 / p3 tiers and `p2_frequency` (e.g. forced vs. suggested update), the unit and effect of `force_logout_timestamp` and `last_updated_secrets_timestamp`, and when the app calls the endpoint (start-up, resume). Needed before the app work is specified; tester cases follow then.

## Feature-wide out of scope

- Editing the configuration (SQL only; no panel page).
