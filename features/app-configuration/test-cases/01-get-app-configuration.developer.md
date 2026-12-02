# 01 — Get the app configuration — developer cases

Use case: [01-get-app-configuration.md](../01-get-app-configuration.md). Contract: [api-contract.md](../api-contract.md). Fixtures: [README.md](./README.md#fixtures).

`GET /api/app-configuration`, no token, CFG-ROW unless stated. "Cfg-OK" = 200 `{ status: true, message: "App configuration fetched successfully", data: { … } }` with CFG-ROW's values.

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| CFG-01-D01 | — (happy path) | CFG-ROW | Cfg-OK: `data` = `{ id: 1, force_logout_timestamp: 1764000000, last_updated_secrets_timestamp: 1764000500, ios_p1: "1.0.0", ios_p2: "1.1.0", ios_p3: "1.2.0", android_p1: "1.0.0", android_p2: "1.1.0", android_p3: "1.2.0", p2_frequency: 3, ios_app_store: "https://apps.apple.com/app/id0", android_play_store: null, created_at: "<YYYY-MM-DD HH:MM:SS>", updated_at: "<…>" }` — integers as JSON numbers, versions as strings |
| CFG-01-D02 | Authentication / Account state / Super-admin (accepted CFG-D1) | D01 with (a) `Bearer garbage` (b) OWN-A's token (c) WTR-A-OFF's token (d) a panel session cookie only | Cfg-OK each time; no token is read |
| CFG-01-D03 | Input validation / Over-posting / Injection | (a) `POST /api/app-configuration` (b) `GET /api/app-configuration?id=2&ios_p1=9.9` (c) `GET /api/app-configuration?x=' OR 1=1 --` | (a) 405 (b)(c) Cfg-OK, the query ignored; the table unchanged |
| CFG-01-D04 | Business rule (accepted CFG-D2) | `DELETE FROM app_configuration` | 404 `{ status: false, message: "App configuration not found", data: null }` |
| CFG-01-D05 | Rate limiting (accepted CFG-D1) | 200 × D01 within one minute from one IP | all Cfg-OK; no 429 |
| CFG-01-D06 | Business rule (accepted CFG-D2) | Add a second row by SQL (`id` 2, `ios_p1` `2.0.0`) | 200 with one of the two rows; which one is not defined — the case only checks that `data.id` is 1 or 2 |
| CFG-01-D07 | Error hygiene | In a throwaway database rename `app_configuration`; D01 with SHEET-CATCH; rename it back | 500 `{ status: false, message: "Failed to fetch app configuration", data: null }` — no `error` key, no SQL; SHEET-CATCH gets one row with `function` `App\Services\AppConfiguration\AppConfigurationService::getConfig` |
