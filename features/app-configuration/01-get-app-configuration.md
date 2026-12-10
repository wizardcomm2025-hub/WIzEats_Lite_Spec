# 01 — Get the app configuration

## Summary

Anyone can read the app configuration — version numbers per platform, the force-logout and secrets-update times and the store links — without signing in. The POS app doesn't call it yet.

## Prerequisites

- **Backend:** `GET /api/app-configuration` — [api-contract.md](./api-contract.md)
- **Data:** `app_configuration` — [data-model.md](./data-model.md)

## Actors & preconditions

- **Actor:** any caller; no sign-in.
- **Preconditions:** none. The row is put in by SQL.

## Main flow

1. The caller sends `GET /api/app-configuration` (no body, no token).
2. The server reads the first row of `app_configuration`.
3. It answers 200 `{ "status": true, "message": "App configuration fetched successfully", "data": { id, force_logout_timestamp, last_updated_secrets_timestamp, ios_p1, ios_p2, ios_p3, android_p1, android_p2, android_p3, p2_frequency, ios_app_store, android_play_store, created_at, updated_at } }`.

## Alternative flows

- **No row:** 404 `{ "status": false, "message": "App configuration not found", "data": null }`.
- **Several rows:** one of them, not defined which (CFG-D2).
- **Database failure:** 500 `{ "status": false, "message": "Failed to fetch app configuration", "data": null }`; the Google Sheet log gets the detail.
- **`POST`:** 405.

## Acceptance criteria

1. Given CFG-ROW, when `GET /api/app-configuration` is called with no token, then 200 with the row's values (integers as numbers, versions as strings).
2. Given an empty table, then 404 `App configuration not found`.
3. Given any token or none, then the same answer.

## Platform notes

### POS API

`routes/api.php` (outside the `auth:sanctum` group) → `AppConfigurationController::getConfig` → `AppConfigurationService::getConfig`. The controller's own `catch` (which would add `error`) can't be reached, because the service catches everything.

### Data — MySQL

Read only. See [data-model.md](./data-model.md).

### POS app

Not called yet (checked 2026-12-02). What the app does with the values is open (CFG-Q1). *Updated 2026-12-10:* the app calls it at start, on return and on `Retry` (since 2026-12-01; [FE-01](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md#fe-01--check-the-app-version-at-start-and-on-return)). `force_logout_timestamp` (epoch ms) is to sign out devices signed in before it: CFG-D3 *To fix*, [FE-09](../../Frontend-Specifications/01-App-Start-and-Version-Check/README.md#fe-09--sign-out-when-the-server-forces-a-logout).

### Super-admin panel

None.

### Integrations

Failures go to the Google Sheet log.

## Configuration

None.

## Out of scope

- Editing the values.

## Open questions

- CFG-Q1 — see the [README](./README.md#cross-cutting-open-questions).
