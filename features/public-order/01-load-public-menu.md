# 01 — Load the public menu

## Summary

A customer's page (not built yet) asks for a restaurant's menu by its ID and gets the restaurant name, tax rate, active channels and items. Working since 2026-12-07 (PUB-D1, PUB-D2 fixed).

## Prerequisites

- **Backend:** `POST /api/public/menu` — [api-contract.md](./api-contract.md#post-apipublicmenu)
- **Data:** `restaurants`, `restaurant_configs`, `order_channels`, `menu_items`, `item_categories`

## Actors & preconditions

- **Actor:** anyone; no sign-in.
- **Preconditions:** the caller knows the restaurant's ID (e.g. from a printed QR link — not built yet).

## Main flow

1. The caller posts `{ "restaurantId": "<hex>" }`.
2. The server converts the ID, checks the restaurant exists, is approved and active, and returns its name, tax %, active channel codes and its active, not-deleted items in active, not-deleted categories (IDs hex).

## Alternative flows

- **Unknown, malformed, pending, rejected or switched-off restaurant.** 404 `Restaurant not found`.
- **More than 60 calls a minute from one IP.** 429 `Too Many Attempts.`
- **Database failure.** 500 `Failed to retrieve public menu items`; the detail goes to the Google Sheet log only.

## Acceptance criteria

1. Given REST-A's hex ID, then 200 with `restaurantName` `Rest A`, `taxPercent` `5.00`, its active channel codes and its active items.
2. Given an inactive item, a deleted item and an item in an inactive category, then none of them is listed.
3. Given a pending, rejected or switched-off restaurant, then 404 `Restaurant not found`.
4. Given `{}`, then 422 `The restaurant id field is required.`

## Platform notes

### POS API

`PublicController::menu` → `PublicService::getPublicMenuItems`.

### Data — MySQL

Read only. See [data-model.md](./data-model.md#menu-reads-use-case-01).

### POS app

None.

### Super-admin panel

None.

### Integrations

Failures go to the Google Sheet log (one entry each).

## Configuration

Rate limiter `publicMenu` (60 / min per IP) in `AppServiceProvider`.

## Out of scope

- The customer page — not built.

## Open questions

- None open. Related decisions: PUB-D1, PUB-D2, PUB-D3 (fixed 2026-12-07).
