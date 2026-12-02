# 17 — Category & Item Management

**Screens:** Category Management, Item Management.

**Use cases:** MENU-01, MENU-02 · **Test cases:** [developer](../../Frontend-Test-Cases/17-Category-and-Item-Management/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/17-Category-and-Item-Management/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `MenuCategoryScreen`, `AddMenuItemScreen` | Drawer `Setup` → `Menu` | `Setup` → list | ✓ | — | — | MENU |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [MENU-01](../../features/menu/01-manage-categories.md) | Manage categories | O | Category Management | Categories with item counts. | 9 | 16 |
| [MENU-02](../../features/menu/02-manage-menu-items.md) | Manage menu items | O | Item Management | Items per category, paged. | 11 | 22 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-MENU-01 | Category Management: add, rename, switch on or off. | O | In app | [MENU-01](../../features/menu/01-manage-categories.md) |
| FR-MENU-02 | Item Management: per category, paged; name, price (> 0 on the server), veg flag, description, image; switch on or off. | O | In app. The app checks only "required" for price (FE-Q8) | [MENU-02](../../features/menu/02-manage-menu-items.md) |
| FR-MENU-03 | Item variants or modifiers (size, add-ons) | — | Not in app (table exists, unused) | gap §4 |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Category Management | Category name | Required; spaces only count as empty | `Category name is required` | MENU-01 | [MENU ui-ux](../../features/menu/ui-ux.md) |
| Item Management | Name; Price | Both required; price uses the numeric keyboard. **No number or range check** | `Name is required` · `Price is required` | `numeric`, `gt:0`: `The price field must be greater than 0.`; target ≤ 99 999 999.99 | MENU-02; gap C1 |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Category Management | `POST /api/item/getItemsCategory`, `POST /api/item/categorySave` | T | Open; save, switch | owner (read: all ordering roles) | [MENU](../../features/menu/api-contract.md) |
| Item Management | `POST /api/item/showCategoryMenuItems` (paged), `POST /api/item/menuItemSave` | T | Open, category change, scroll; save, switch | owner | MENU |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

- [FE-Q8](../../Frontend-Review/Open-Questions.md#fe-q8--price-and-tax-checks-in-the-app-m)
