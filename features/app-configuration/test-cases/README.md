# App configuration — test cases

Rules: [conventions.md → Test cases](../../../conventions.md#test-cases-test-cases). Results go in `laravel-pos-api/api/specs/app-configuration/test-results.md`, never here.

**Expected results describe today's behaviour** (CFG-D1, CFG-D2 accepted — [README](../README.md#decisions)). No case is blocked. **Developer cases only:** there is no screen yet ([ui-ux.md](../ui-ux.md)).

## Fixtures

The AUTH fixtures apply ([AUTH](../../auth/test-cases/README.md#fixtures)). Additional:

| Fixture | State |
|---|---|
| CFG-ROW | Exactly one `app_configuration` row, put in by SQL: `id` 1, `force_logout_timestamp` 1764000000, `last_updated_secrets_timestamp` 1764000500, `ios_p1` `1.0.0`, `ios_p2` `1.1.0`, `ios_p3` `1.2.0`, `android_p1` `1.0.0`, `android_p2` `1.1.0`, `android_p3` `1.2.0`, `p2_frequency` 3, `ios_app_store` `https://apps.apple.com/app/id0`, `android_play_store` NULL |

`APP_DEBUG=false`. Run against `php artisan serve`.

## Coverage matrix

| Use case | Acceptance criterion / alternative flow | Tester IDs | Developer IDs |
|---|---|---|---|
| 01 | AC1 values returned | — | D01 |
| 01 | AC3 no sign-in; tokens ignored (CFG-D1) | — | D02 |
| 01 | AC2 no row; several rows (CFG-D2) | — | D04, D06 |
| 01 | Alt: method, rate, error | — | D03, D05, D07 |

## Developer endpoint checklist

| Endpoint | Auth | Account state | Restaurant isolation | Role | Super-admin boundary | Input validation | Business-rule bypass | Over-posting | Concurrency | Rate limit | Injection | Error hygiene |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `GET /api/app-configuration` (01) | D02 | D02 | n/a¹ | n/a¹ | D02 | D03 | n/a² | D03 | n/a² | D05 | D03 | D07 |

1. Public and the same for every caller.
2. Read only, no input.

## How to run the developer cases

PHPUnit feature tests (decided 2026-11-13): `laravel-pos-api/api/tests/Feature/AppConfiguration/`, one test method per case ID. Put rows in with SQL; check SHEET-CATCH ([PUB fixtures](../../public-order/test-cases/README.md#fixtures)) for error rows.
