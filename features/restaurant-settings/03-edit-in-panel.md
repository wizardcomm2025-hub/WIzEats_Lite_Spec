# 03 — Edit restaurant and configuration in the panel

## Summary

A super admin opens a restaurant's management page in the web panel. The page has two independent forms:

- **Restaurant Details:** name, contact, owner, GST, FSSAI, address.
- **Configuration:** Enable Restaurant, Enable Delivery, Enable KOT, Enable Room Service, Tax %, Service Charge %, Invoice Prefix.

Each form saves with its own button and confirms with a browser alert. Since 2026-12-02 (RST-D2) the API can change the KOT switch and the invoice prefix too, and since 2026-12-03 the app save no longer clears the service charge.

## Prerequisites

- **Backend (web):**
  - `GET /admin/restaurant-management/{restaurantId}`
  - `POST /admin/restaurant/update`
  - `POST /admin/restaurant/config/update`

  See [api-contract.md](./api-contract.md#panel-routes-web).
- **Data:** `restaurants`, `restaurant_configs` — [data-model.md](./data-model.md)
- **Depends on:** ADM (panel sign-in, navigation to the page)

## Actors & preconditions

- **Actor:** super admin signed in to the panel.
- **Trigger:** opens the restaurant management page for a restaurant, edits, and clicks `Save Restaurant Details` or `Save Configuration`.
- **Preconditions:** the restaurant exists and has a settings row (every onboarded restaurant has one).

## Main flow

1. The page loads the restaurant and its settings into the two forms. The browser tab title is `Analytics`, and the page heading and subtitle are `Category Overview` / `Category management` (copy kept as-is).
2. **Restaurant Details:** the admin edits and clicks `Save Restaurant Details`. The page posts all six fields as JSON with the CSRF token. The server requires the name and owner name (422 otherwise, since 2026-12-02 — RST-D4) and writes the rest as sent (empty → null). The browser shows the alert `Restaurant Updated`.
3. **Configuration:** the admin edits and clicks `Save Configuration`. The page posts the four switches as 1 / 0, plus tax, service charge and prefix. The server validates them (RST-D4) and switches the Delivery and Room Service channels with them (RST-D5), both since 2026-12-02. The alert `Config Updated` shows.
4. The app sees the change the next time it re-reads the details ([01](./01-view-restaurant-profile.md)).

## Alternative flows

- **Empty field.** An empty name or owner name is refused (422); no alert, nothing saved (since 2026-12-02, RST-D4). Other fields may be emptied.
- **Contact Number changed.** Only `restaurants.restaurantContact` changes; the owner still signs in with the old number (login uses `users.phone`).
- **Tax or service charge not a number, or out of range.** The server answers 422 (before 2026-12-02: 500). Either way no alert appears and nothing is saved.
- **Negative tax or service charge.** Refused (422), no alert, nothing saved (since 2026-12-02, RST-D4).
- **Service charge without two decimals** (`7`). Saved as `7.00`; the panel has no decimal rule.
- **Delivery / Room Service switch.** The channel follows the switch (since 2026-12-02, RST-D5), so Home offers Delivery / Room Service exactly when ticked. Room Service on also shows the Floor / Room menus in the app.
- **Enable Restaurant switch.** Stored; nothing in the app reads it today.
- **Next app save.** Keeps the service charge (RST-D2, app fixed 2026-12-03; before, it cleared it).
- **Session expired or CSRF token stale.** No alert; nothing is saved (the reply isn't JSON).
- **Unknown restaurant in the URL.** 404 (since 2026-12-02, RST-D4 / X-D4; before, a server error page).

## Acceptance criteria

1. Given ADMIN-1 opens REST-A's page, then both forms show REST-A's current values.
2. Given the name is changed and `Save Restaurant Details` is clicked, then the alert `Restaurant Updated` shows, a reload shows the new name, and the app shows it after its next refresh.
3. Given tax `5`, service charge `10`, prefix `INV` and Enable KOT off, when `Save Configuration` is clicked, then the alert `Config Updated` shows and a reload shows `5.00`, `10.00`, `INV`, unticked.
4. Given tax `abc`, when saved, then no alert shows and a reload shows the old tax.
5. Given Enable Room Service ticked, then the app owner's menu shows Floor Management and Room Management after a refresh.
6. Given Enable Delivery ticked, then after an app refresh Home offers Delivery; unticked, it doesn't. Same for Enable Room Service and Room Service (RST-D5, since 2026-12-02).
7. Given an empty Owner Name is saved, then no alert shows and the owner name is unchanged (RST-D4, since 2026-12-02).
8. Given no panel session, then nothing changes.

## Platform notes

### POS API

Web routes, not `/api`. They run behind the `web` group (session, CSRF) and `auth:admin`. `AdminController::restaurantManagement`, `updateRestaurant` and `updateConfig` validate and answer 404 for an unknown restaurant (`findRestaurantOrFail`); `updateConfig` also switches the channels (RST-D4, RST-D5, since 2026-12-02). Both update routes answer `{ "success": true }` on success; the page's fetch calls send `Accept: application/json`.

### Data — MySQL

- `updateRestaurant` updates by ID. An unknown ID changes 0 rows and still reports success.
- `updateConfig` runs `RestaurantConfig::updateOrCreate` by `restaurantId` inside a transaction: with no config row it creates one (the model generates `configId`), and it sets the `DELIVERY` and `ROOM_SERVICE` channels in the same transaction (RST-D4, RST-D5).

### POS app

Not involved; it reflects the result ([01](./01-view-restaurant-profile.md)).

### Super-admin panel

`resources/views/admin/restaurant.blade.php`. Values are HTML-escaped in the inputs. The page uses `fetch`, then `alert`, with no error handling.

### Integrations

None.

## Configuration

None.

## Out of scope

- Panel sign-in, the restaurant list, and links to this page — ADM.
- Users, items, tables, categories and zones pages — ADM / STAFF / MENU / TBL.
- Approve / reject — ONB 03.

## Open questions

- None open. Related decisions: RST-D2 (fixed), RST-D4 (fixed), RST-D5 (fixed).
