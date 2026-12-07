# 01 — Load the public menu — developer cases

Use case: [01-load-public-menu.md](../01-load-public-menu.md). Contract: [api-contract.md](../api-contract.md#post-apipublicmenu). Fixtures: [README.md](./README.md#fixtures).

`POST /api/public/menu`, JSON, no token. "Not found" = 404 `{ status: false, message: "Restaurant not found", data: null }`.

| ID | Category | Request / manipulation | Expected |
|---|---|---|---|
| PUB-01-D01 | — (happy path) | `{ "restaurantId": "<REST-A hex>" }` | 200 `data.restaurantName` `Rest A`; `restaurantConfig` `{ taxPercent: "5.00" }`; `orderChannel` holds `DINE_IN`, `TAKEAWAY`, `ROOM_SERVICE`, `DELIVERY` once each, comma-separated, any order; `items` = ITEM-1, ITEM-2, ITEM-4, any order, each with 32-char hex `menuItemId` / `categoryId`, `name`, `price` (`"250.00"`), `isVeg`, `imageUrl`, `itemCategoryName` |
| PUB-01-D02 | Input validation | D01 with the hex (a) in upper case (b) in lower case (c) as a dashed GUID | The same 200 as D01 each time |
| PUB-01-D03 | Business-rule bypass | (a) D01: look for ITEM-3 and ITEM-DEL (b) set CAT-D `isActive = 0` by SQL; repeat (c) set REST-A's `ROOM_SERVICE` channel `isActive = 0`; repeat | (a) neither listed (b) ITEM-4 not listed (c) `orderChannel` has the other three codes only |
| PUB-01-D04 | Account state | `restaurantId` = REST-P hex; REST-R hex; REST-OFF hex | Not found each time |
| PUB-01-D05 | Restaurant isolation | `restaurantId` = REST-B hex | 200 with REST-B's data only: ITEM-B1 `B Curry` listed, no REST-A item. Any approved restaurant's menu is public by design |
| PUB-01-D06 | Input validation | (a) `{}` (b) `{ "restaurantId": "" }` (c) `{ "restaurantId": 123 }` (d) `{ "restaurantId": ["x"] }` (e) `{ "restaurantId": "<REST-A hex>", "tableId": 7 }` (f) `{ "restaurantId": "zz" }` (g) an unknown 32-char hex | 422 `{ status: false, message, errors }` with `message` (a)(b) `The restaurant id field is required.` (c)(d) `The restaurant id field must be a string.` (e) `The table id field must be a string.`; (f)(g) Not found |
| PUB-01-D07 | Over-posting | D01 plus `"tableId": "<REST-B table hex>", "roomId": "x", "isDelete": 0, "restaurantName": "Hacked"` | Same `data` as D01; extra fields ignored; nothing written |
| PUB-01-D08 | Authentication / Super-admin | D01 with (a) no `Authorization` header (b) `Bearer garbage` (c) OWN-B's token (d) a super-admin panel session cookie only; (e) `GET /api/public/menu` | (a)–(d) the same 200 as D01: no token is read (e) 405 |
| PUB-01-D09 | Rate limiting | 61 × D01 within one minute from one IP; then one call from a second IP | Calls 1–60 200; call 61 429 `{ message: "Too Many Attempts." }` with a `Retry-After` header; the second IP gets 200 |
| PUB-01-D10 | Injection | `restaurantId` = (a) `' OR '1'='1` (b) `%` (c) `0` (d) `1; DROP TABLE menu_items` | Not found each; `menu_items` intact (values are bound) |
| PUB-01-D11 | Error hygiene | In a throwaway database, rename `restaurant_configs`; D01 with SHEET-CATCH; rename it back | 500 `{ status: false, message: "Failed to retrieve public menu items", data: null }`; no SQL in the reply; SHEET-CATCH gets one row with `function` `App\Http\Controllers\Public\PublicController::menu` (logged once, in the controller, since 2026-12-07) |
