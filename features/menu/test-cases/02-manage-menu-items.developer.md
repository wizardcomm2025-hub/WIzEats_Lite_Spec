# 02 — Manage menu items — developer cases

Use case: [02-manage-menu-items.md](../02-manage-menu-items.md). Contract: [api-contract.md](../api-contract.md#post-apiitemmenuitemsave). Fixtures: [README.md](./README.md#fixtures).

JSON with OWN-A's bearer token unless stated. "Failed" = 500 `{ status: false, message: "Failed to save menu item", data: null }`. "Created" = 200 `Menu item created successfully`; "Updated" = 200 `Menu item updated successfully`. No case is tagged any more (MENU-D4 and MENU-D5 fixed 2026-12-03).

| ID | Category | Request / manipulation | Expected | Database after |
|---|---|---|---|---|
| MENU-02-D01 | — (happy path) | `getMenuItems` `{}` | 200 `Menu items retrieved successfully`; ITEM-1, ITEM-2, ITEM-4 (not ITEM-3, not ITEM-DEL), oldest first; `price` like `"250.00"`; `pagination` `{ currentPage: 1, perPage: 10, total: 3, lastPage: 1, from: 1, to: 3 }` | — |
| MENU-02-D02 | — (paging) | `getMenuItems` `{ "page": 2, "perPage": 2 }`; then `{ "page": 5, "perPage": 2 }` | 1 item, `from` 3, `to` 3; then `data: []`, `from` 9, `to` 3 (as computed) | — |
| MENU-02-D03 | — (happy path; MENU-D2 fixed) | `showCategoryMenuItems` `{ "categoryId": "<CAT-S hex>", "menuItemId": "", "page": 1, "perPage": 10 }` (what the app sends) | 200; ITEM-1, ITEM-2, ITEM-3 (inactive included, deleted not), `total` 3 | — |
| MENU-02-D04 | Input validation / Injection | (a) `showCategoryMenuItems` `{}` (b) `getMenuItems` `{ "menuItemId": "' OR 1=1 --" }` | (a) ITEM-1–4 (b) 422 `Validation error` | — |
| MENU-02-D05 | Business rule (MENU-D1 fixed in the app) | (a) the app body `{ name: "Paneer Butter Masala", price: 280, description, categoryId: "<CAT-S>", isActive: true, isVeg: true, menuItemId: "", image: "" }` (b) the same with `menuItemId: 0` | (a) Created (b) 422 `The menu item id field must be a string.` | (a) one row (b) none |
| MENU-02-D06 | — (happy path) | create with `image` = IMG-PNG | Created; `imageUrl` = `<APP_URL>/storage/image/<uuid>.png`, reachable | row; file exists |
| MENU-02-D07 | Input validation | create with (a) no `categoryId` (b) no `name` (c) no `price` (d) `price: "abc"` (e) `isVeg: "yes"` (f) `price: 0` (g) `price: -50` (h) `name: "   "` | 422 (a) `The category id field is required.` (b)(h) `The name field is required.` (c) `The price field is required.` (d) `The price field must be a number.` (e) `The is veg field must be true or false.` (f)(g) `The price field must be greater than 0.` | none |
| MENU-02-D08 | — (happy path; MENU-D2 fixed) | (a) `{ "menuItemId": "<ITEM-1 hex>", "price": 260 }` (b) `{ "menuItemId": "<ITEM-1 hex>", "isActive": false }` (c) `{ "menuItemId": "<ITEM-1 hex>", "categoryId": "<CAT-D hex>" }` | Updated each | (a) 260.00 (b) inactive (c) ITEM-1 in Drinks |
| MENU-02-D09 | Input validation | create with `categoryId` = (a) `xyz` (b) 31 hex chars (c) CAT-S **dashed** | 422 `{ status: false, message: "Invalid category ID", data: null }` each | none |
| MENU-02-D10 | Restaurant isolation / Business rule | create with `categoryId` = (a) CAT-B hex (b) CAT-X hex (deleted) (c) 32 hex of no category | 422 `{ status: false, message: "Invalid category. Category not found", data: null }` each | none |
| MENU-02-D11 | Input validation | create with (a) a 256-character name (b) `price: 100000000` (c) `price: 12.345` | (a) 422 `The name field must not be greater than 255 characters.` (b) 422 `The price field must not be greater than 99999999.99.` (c) Created | (c) `12.35` |
| MENU-02-D12 | Business rule | (a) create `paneer tikka ` in CAT-S (b) create `Paneer Tikka` in CAT-D (c) rename ITEM-2 to `PANEER TIKKA` (d) create `Gone Dish` in CAT-S (ITEM-DEL is deleted) | (a)(c) 422 `{ status: false, message: "Menu item name already exists in this category", data: null }` (b)(d) Created | (b)(d) one row each |
| MENU-02-D13 | Over-posting | create with `restaurantId: "<REST-B>"`, `version: 9`, `createdBy: "x"`, `imageUrl: "https://evil.example/x.png"` | Created | row in REST-A; `version` 0; `createdBy` NULL; `imageUrl` NULL (only from `image`) |
| MENU-02-D14 | Input validation | `getMenuItems` `{ "perPage": 101 }`; `{ "page": 0 }` | 422 `Validation error` both | — |
| MENU-02-D15 | Restaurant isolation | `getMenuItems {}`; `showCategoryMenuItems {}`; `showCategoryMenuItems` with CAT-B's hex | no ITEM-B1; the last → `data: []` | — |
| MENU-02-D16 | Role | (a) WTR-A creates an item (b) WTR-A `getMenuItems` (c) WTR-A `showCategoryMenuItems` (d) CHF-A `getMenuItems` | (a)(c)(d) 403 `{ status: false, message: "You do not have permission to perform this action", data: null }` (b) 200 | no row |
| MENU-02-D17 | Authentication / Account state / Super-admin / Rate limit | all three endpoints: no token → 401; `GET` → 405; OWN-P → 403 `Your restaurant is not approved.`; NOREST → 403; panel cookie only → 401; 60/min → no 429 | as listed | — |
| MENU-02-D18 | Injection | create `name` = `<script>alert(1)</script>`, `description` = `'); DROP TABLE menu_items; --` | Created | stored exactly; the panel page shows text only |
| MENU-02-D19 | Concurrency | two parallel creates of `Samosa` in CAT-S | one Created; the other 422 `Menu item name already exists in this category` — or both Created if they race (no lock); record which | one (or two) rows |
| MENU-02-D20 | Error hygiene / Business rule | create with `image` = (a) `data:image/gif;base64,R0lGOD…` (b) `data:image/png;base64,` + base64 of `<html>…` (c) IMG-BIG | 422 `{ status: false, message: "The image must be a PNG or JPEG of at most 2 MB.", data: null }` each | no row, no file |
| MENU-02-D21 | Restaurant isolation / Input validation | update with `menuItemId` = (a) ITEM-B1 hex (b) 32 hex of no item (c) `xyz` (d) ITEM-1 dashed | (a)(b) 404 `{ status: false, message: "Menu item not found", data: null }` (c)(d) 422 `{ status: false, message: "Invalid menu item ID", data: null }` | unchanged |
| MENU-02-D22 | Input validation | `showCategoryMenuItems` `{ "categoryId": "xyz" }` | 422 `Validation error` | — |
