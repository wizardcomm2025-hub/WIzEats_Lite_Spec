# App configuration — data model

Sources: `db_script/pos_stage.sql` (dump of 2026-12-02), `app/Services/AppConfiguration/AppConfigurationService.php`.

## `app_configuration`

New in the dump of 2026-12-02. No primary key, no auto-increment, no migration (CFG-D2). Maintained by SQL only.

| Column | Type | Default | Meaning |
|---|---|---|---|
| `id` | int NOT NULL | — | row number (not a key) |
| `force_logout_timestamp` | bigint NOT NULL | 0 | Force-logout time, epoch **milliseconds**; 0 = never. A device whose last sign-in is earlier signs out at its next configuration check (CFG-D3, decided 2026-12-10) |
| `last_updated_secrets_timestamp` | bigint NOT NULL | 0 | open (CFG-Q1) |
| `ios_p1`, `ios_p2`, `ios_p3` | varchar(20) NOT NULL | `0.0` | iOS version tiers; `ios_p1` is the minimum required version (decided 2026-12-17, but the app reads only `android_p1`, FE-Q4); `p2` / `p3` meaning open, deferred (CFG-Q1) |
| `android_p1`, `android_p2`, `android_p3` | varchar(20) NOT NULL | `0.0` | Android version tiers; `android_p1` is the minimum required version (decided 2026-12-17), changed by hand; `p2` / `p3` meaning open, deferred (CFG-Q1) |
| `p2_frequency` | int NOT NULL | 1 | open (CFG-Q1) |
| `ios_app_store`, `android_play_store` | varchar(2048) NULL | NULL | store links |
| `created_at` | datetime NOT NULL | now | — |
| `updated_at` | datetime NOT NULL | now, on update | — |

Charset `utf8mb4_0900_ai_ci` (the other tables use `utf8mb4_unicode_ci`).

The endpoint reads `first()` with no `ORDER BY`. Nothing writes the table.
