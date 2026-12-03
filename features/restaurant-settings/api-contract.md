# Restaurant profile & settings — API contract

Shared shapes: [project-overview.md → API conventions](../../project-overview.md#api-conventions). Facts from the code on 2026-11-06, re-checked 2026-11-24 (API commit d54d6c8) and 2026-12-02 (API commit `3912b78`: RST-D4 and RST-D5 fixed, RST-D2 and RST-D3 fixed in the API). RST-D2 to RST-D5 are fixed (the app parts by the frontend developer); RST-D6 is accepted.

## Endpoints

| Endpoint | Middleware | Rate limit | Used by | Use case |
|---|---|---|---|---|
| `POST /api/restaurants/showDetails` | `auth:sanctum`, `restaurant.tenant` | none | App (Home, Orders, Profile, approval check) | [01](./01-view-restaurant-profile.md) |
| `POST /api/restaurants/updateDetails` | `auth:sanctum`, `restaurant.tenant` | none | App (Profile) | [02](./02-edit-profile-and-settings.md) |
| `GET /admin/restaurant-management/{restaurantId}` (web) | `web`, `auth:admin` | none | Panel | [03](./03-edit-in-panel.md) |
| `POST /admin/restaurant/update` (web) | `web` (CSRF), `auth:admin` | none | Panel | [03](./03-edit-in-panel.md) |
| `POST /admin/restaurant/config/update` (web) | `web` (CSRF), `auth:admin` | none | Panel | [03](./03-edit-in-panel.md) |

Roles (since 2026-12-02, RST-D3 / X-D1): `showDetails` — owner, waiter, chef; `updateDetails` — owner only (`role:owner` middleware, after the tenant checks), else 403 `{ "status": false, "message": "You do not have permission to perform this action", "data": null }`. Common failures for both API endpoints:

| Situation | HTTP | Body |
|---|---|---|
| No token / invalid token | 401 | `{ "message": "Unauthenticated." }` |
| User has no `restaurantId` | 403 | `Restaurant context missing` (tenant middleware shape — see project overview) |
| `GET` instead of `POST` | 405 | Method Not Allowed |

Since 2026-12-02 (AUTH-D2 / X-D2, fixed in code): 403 `Your account is inactive.` / `Your restaurant is not approved.` / `Your restaurant is inactive.`; `showDetails` skips only the approval check.

---

## `POST /api/restaurants/showDetails`

**Request:** no fields. Any body is ignored, including a `restaurantId`.

| Situation | HTTP | Body |
|---|---|---|
| Found | 200 | `{ "status": true, "message": "Restaurant details fetched successfully", "data": { … } }` |
| Tenant restaurant row missing | 404 | `{ "status": false, "message": "Restaurant not found", "data": null }` |
| Database error | 500 | `{ "status": false, "message": "Failed to fetch restaurant details", "data": null }` |

**`data`** — every column of the `restaurants` row (IDs as 32-char hex), plus:

| Key | Content |
|---|---|
| `restaurantConfig` | the whole `restaurant_configs` row: switches as `true` / `false`, `taxPercent` / `serviceChargePercent` as `"5.00"` strings or `null`, `kotDisplayName`, `qr`, `invoicePrefix`, `restaurantCode`, IDs as hex |
| `zone` | array of active zones; each has `tables` — active tables with `orderId` of the latest running order or `null` |

Values are **not** hidden. There is no `pin` or user data in this response. Hex quirk: see [data-model.md → Rules](./data-model.md#rules) (F2).

---

## `POST /api/restaurants/updateDetails`

### Request

Every field is optional. Only the fields below are used; anything else is dropped. A field sent as `null` (or `""`, which becomes `null`) is written as `NULL`.

| Field | Rule | Column |
|---|---|---|
| `restaurantName`, `restaurantOwnerName` | `sometimes|filled|string|max:255` | same name in `restaurants` |
| `restaurantAddress` | `nullable|string|max:65535` | `restaurants.restaurantAddress` |
| `restaurantGstId` | `nullable|string|max:15` | `restaurants.restaurantGstId` |
| `restaurantFssaiId`, `companyAddress`, `restaurantContact`, `alternateMobileNo` | `nullable|string|max:255` | same name in `restaurants` |
| `restaurantEmail` | `nullable|email|max:255` | `restaurants.restaurantEmail` |
| `restaurantLogo` | `nullable|url|max:255` | `restaurants.restaurantLogo` |
| `enableRestaurant`, `enableDelivery`, `enableTakeAway`, `enableRoomService`, `enableDiscount`, `showKotInBill` | `sometimes|boolean` (`null` refused with 422) | same name in `restaurant_configs` |
| `enableKot` | `sometimes|boolean` | alias of `enableKOT` (RST-D2): copied to `enableKOT` when `enableKOT` is absent; `enableKOT` wins if both are sent |
| `enableKOT` | `sometimes|boolean` | `restaurant_configs.enableKOT` |
| `taxPercent` | `nullable|numeric|min:0|max:100` | `restaurant_configs.taxPercent` decimal(5,2) |
| `serviceChargePercent` | `nullable|numeric|min:0|max:100` (any number of decimals) | `restaurant_configs.serviceChargePercent` |
| `invocePrefix` | not a rule (the misspelling is dropped like any unknown field) | — |
| `invoicePrefix` | `nullable|string|max:255` | `restaurant_configs.invoicePrefix` |
| `qr` | `nullable|string|max:255` | `restaurant_configs.qr` |
| `kotDisplayName` | `nullable|string|max:100` | `restaurant_configs.kotDisplayName` |

Rules since 2026-12-02 (RST-D2, RST-D4). A blank or `null` `restaurantName` / `restaurantOwnerName` is refused; `max` values follow the columns.

### Responses

| Situation | HTTP | Body |
|---|---|---|
| Saved | 200 | `{ "status": true, "message": "Restaurant details updated successfully", "data": { "restaurant": { …row }, "restaurantConfig": { …row } } }` |
| Validation | 422 | `{ "status": false, "message": "<first error>", "errors": { … } }` — messages below |
| Tenant restaurant row missing | 404 | `{ "status": false, "message": "Restaurant not found", "data": null }` |
| Database refuses a value (tax text or ≥ 1000, text too long, `null` switch) / any error | 500 | `{ "status": false, "message": "Failed to update restaurant details", "data": null }` — no exception text; nothing saved |

Validation messages (Laravel defaults):

| Failure | `message` |
|---|---|
| A text field not a string | `The <field> field must be a string.` (e.g. `The restaurant name field must be a string.`) |
| A switch not boolean | `The <field> field must be true or false.` (e.g. `The enable discount field must be true or false.`) |
| E-mail | `The restaurant email field must be a valid email address.` |
| Logo | `The restaurant logo field must be a valid URL.` |
| Blank name / owner | `The restaurant name field must have a value.` / `The restaurant owner name field must have a value.` |
| Too long | `The <field> field must not be greater than <n> characters.` |
| Tax / service charge | `The tax percent field must be a number.` · `… must be at least 0.` · `… must not be greater than 100.` (same with `service charge percent`) |
| `null` switch | `The <field> field must be true or false.` |

Booleans accept `true`, `false`, `1`, `0`, `"1"`, `"0"`.

### Side effects

When `enableTakeAway`, `enableDelivery` or `enableRoomService` is sent, the channel with `channelCode` `TAKEAWAY`, `DELIVERY` or `ROOM_SERVICE` gets `isActive` = that value, in the same transaction (since 2026-11-16, RST-D1 fixed). `orders/getOrderChannels` then lists only active channels. No e-mail is sent.

### What the app sends

```json
{
  "restaurantName": "…", "restaurantAddress": "…", "restaurantOwnerName": "…",
  "restaurantGstId": "…", "restaurantFssaiId": "…", "companyAddress": null,
  "restaurantContact": "…", "alternateMobileNo": "…" ,
  "enableRestaurant": true, "enableKot": false, "enableTakeAway": false,
  "enableDelivery": false, "enableRoomService": false,
  "taxPercent": "0", "serviceChargePercent": null, "restaurantEmail": "…",
  "qr": "", "enableDiscount": false, "kotDisplayName": "KOT", "showKotInBill": false
}
```

The values are the form's. `enableKot` is the held KOT setting, or `false` when the record has none. Empty optional texts go as `""` or `null`. Since 2026-12-03 (RST-D2, app) the body has **no** `serviceChargePercent` and `companyAddress`.

---

## Panel routes (web)

All three run behind the `web` group and `auth:admin`. The two POSTs need the session's CSRF token (the page sends it as the `X-CSRF-TOKEN` header). Since 2026-12-02 (RST-D4) both POSTs validate input; failures answer 422 JSON `{ "message": "<first error>", "errors": { … } }` because the page's two fetch calls send `Accept: application/json` (without that header Laravel redirects instead). The page's script still shows nothing on failure.

### `GET /admin/restaurant-management/{restaurantId}`

`{restaurantId}` is 32-char hex or a dashed UUID. The response is the HTML page ([ui-ux.md §3](./ui-ux.md#3-panel--restaurant-management-page)). An unknown or malformed ID gives 404 (since 2026-12-02, RST-D4 / X-D4). A restaurant without a config row shows the defaults (Restaurant on, KOT on, Delivery and Room Service off, tax / service charge / prefix empty).

### `POST /admin/restaurant/update`

JSON body: `restaurantId`, `restaurantName`, `restaurantContact`, `restaurantOwnerName`, `restaurantGstId`, `restaurantFssaiId`, `restaurantAddress`.

| Situation | Result |
|---|---|
| Valid values | All six columns set to what was sent; a contact, GST, FSSAI or address field left out is set to `NULL`. `updated_at` = now. `{ "success": true }` |
| Unknown or malformed `restaurantId` | 404 `{ "message": "Restaurant not found" }`; nothing changes |
| `restaurantId` missing | 422 `The restaurant id field is required.` |
| Text too long (contact / FSSAI 255, GST 15, address 65535) | 422 `The <field> field must not be greater than <n> characters.`; nothing saved |
| Name or owner name empty | 422 `The restaurant name field is required.` / `The restaurant owner name field is required.`; nothing saved |
| Other fields (`isApproved`, `status`, `restaurantEmail`, …) | Ignored |

### `POST /admin/restaurant/config/update`

JSON body: `restaurantId`, `enableRestaurant`, `enableDelivery`, `enableKOT`, `enableRoomService` (1 / 0), `taxPercent`, `serviceChargePercent`, `invoicePrefix`.

| Situation | Result |
|---|---|
| Valid values | Config row updated with all seven values; the `DELIVERY` and `ROOM_SERVICE` channels' `isActive` set to `enableDelivery` / `enableRoomService` in the same transaction (since 2026-12-02, RST-D5); `{ "success": true }` |
| A switch missing / `null` | 422 `The <field> field is required.`; nothing saved |
| Tax / service charge not a number, or above 100 | 422 `The <field> field must be a number.` / `must not be greater than 100.`; nothing saved |
| Tax / service charge empty | Stored `NULL` |
| Negative tax / service charge | 422 `… must be at least 0.`; nothing saved |
| `restaurantId` unknown | 404; no row inserted |
| The restaurant has no config row | A config row is created with the sent values (`updateOrCreate`), 200 |
| `enableTakeAway`, `enableDiscount`, `qr`, … | Ignored |

Common failures for both POSTs:

| Situation | Result |
|---|---|
| No panel session | 302 to `/`; with `Accept: application/json`: 401 `{ "message": "Unauthenticated." }` |
| No or wrong CSRF token | 419 `Page Expired`; JSON `{ "message": "CSRF token mismatch." }` |
| POS bearer token instead of a session | Same as no session |
