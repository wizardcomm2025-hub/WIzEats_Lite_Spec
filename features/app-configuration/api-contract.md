# App configuration — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-12-02 (API commit `815855e`).

| Endpoint | Middleware | Rate limit | Use case |
|---|---|---|---|
| `GET /api/app-configuration` | none (`api` group only) — no token read | none (CFG-D1) | [01](./01-get-app-configuration.md) |

No request fields.

| Situation | HTTP | Body |
|---|---|---|
| A row exists | 200 | `{ "status": true, "message": "App configuration fetched successfully", "data": { "id": <int>, "force_logout_timestamp": <int>, "last_updated_secrets_timestamp": <int>, "ios_p1": "<text>", "ios_p2": "<text>", "ios_p3": "<text>", "android_p1": "<text>", "android_p2": "<text>", "android_p3": "<text>", "p2_frequency": <int>, "ios_app_store": "<url>" \| null, "android_play_store": "<url>" \| null, "created_at": "YYYY-MM-DD HH:MM:SS", "updated_at": "YYYY-MM-DD HH:MM:SS" } }` |
| No row | 404 | `{ "status": false, "message": "App configuration not found", "data": null }` |
| Database error | 500 | `{ "status": false, "message": "Failed to fetch app configuration", "data": null }` |
| `POST` / other method | 405 | Laravel's method-not-allowed reply |
