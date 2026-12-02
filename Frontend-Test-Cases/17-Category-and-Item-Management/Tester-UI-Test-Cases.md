# 17 — Category & Item Management: tester UI test cases

**Screens:** Category Management, Item Management. · **Spec:** [17-Category-and-Item-Management](../../Frontend-Specifications/17-Category-and-Item-Management/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **20 cases**

> Copied from `features/*/test-cases/` at spec commit `4188505`, re-synced 2026-12-02 for the AUTH-D2 app fix (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## MENU-01 — Manage categories

Use case: [01-manage-categories.md](../../features/menu/01-manage-categories.md) · Source of these rows: [01-manage-categories.tester.md](../../features/menu/test-cases/01-manage-categories.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-manage-categories.md](../../features/menu/01-manage-categories.md). Screen text: [ui-ux.md §1](../../features/menu/ui-ux.md#1-category-management-app). Fixtures: [README.md](../../features/menu/test-cases/README.md#fixtures).
> Signed in as OWN-A; Category Management open (phone: menu → `Category Management`; tablet: Setup).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| MENU-01-T01 | MENU-01 | Category & Item Management | AC1 | As in the shared setup above | Fixtures in the shared setup | Look at the list. | `CATEGORY MANAGEMENT` / `Rest A` / `Manage food categories & items`. `Starters` with `Items: 3` (the inactive `Old Dish` counted; today also the deleted `Gone Dish` — `Items: 4` — until MENU-D4 is fixed); `Drinks` with `Items: 1`. | High |
| MENU-01-T02 | MENU-01 | Category & Item Management | AC2 | As in the shared setup above | `Starters` | Tap `Starters`; tap it again. | Expands: `Paneer Tikka` `₹250.00`, `Chicken 65` `₹300.00`, `Old Dish` `₹100.00`; second tap collapses. | High |
| MENU-01-T03 | MENU-01 | Category & Item Management | AC3 | As in the shared setup above | `+`, `Desserts`, `Add Category` | `+`; `Desserts`; `Add Category`. Open Item Management's picker. | Toast `Category added`; `Desserts` with `Items: 0`; the picker lists it. | High |
| MENU-01-T04 | MENU-01 | Category & Item Management | AC4 | As in the shared setup above | `+`, `Add Category` | `+`; leave the name empty (or only spaces); `Add Category`. | `Category name is required`; nothing sent; the sheet stays. | High |
| MENU-01-T05 | MENU-01 | Category & Item Management | AC5 (MENU-D2 fixed) | As in the shared setup above | `Starters`, `Starters & Snacks`, `Update Category` | Edit `Starters`; `Starters & Snacks`; `Update Category`. Open the ordering screen. | Toast `Category updated`; the card shows `Starters & Snacks`; so does the ordering screen's category list. | High |
| MENU-01-T06 | MENU-01 | Category & Item Management | AC6 (MENU-D2 fixed) | As in the shared setup above | `Starters`, `Deactivate` | Switch `Starters` off; `Deactivate`. Open the ordering screen. Then switch it on again. | Dialog `Deactivate category?` / `Are you sure you want to deactivate "Starters"?`; toast `Category "Starters" deactivated`; card faded; the ordering screen no longer offers `Paneer Tikka` / `Chicken 65`. On again: `Category "Starters" activated`; they are back. | High |
| MENU-01-T07 | MENU-01 | Category & Item Management | Alt: empty | As in the shared setup above | Fixtures in the shared setup | An owner with no categories opens the screen. | `No Categories Found` / `Create menu categories to organize your food and beverage items.` | Medium |
| MENU-01-T08 | MENU-01 | Category & Item Management | AC7; Alt: save failure | As in the shared setup above | `+`, `drinks`, `Add Category`, `Soups` | (a) `+`; `drinks`; `Add Category`. (b) Airplane on; `+`; `Soups`; `Add Category`. | (a) Toast `Category name already exists`; the sheet stays open; one `Drinks`. (b) Toast `Failed to add category`; the sheet stays open with `Soups`; nothing added. | High |
| MENU-01-T09 | MENU-01 | Category & Item Management | AC8 | As in the shared setup above<br>**Fails until MENU-D6 is fixed** — expected result is the target | `Starters`, `Starters 2`, `Update Category` | Edit `Starters`. Look at the description field. Change only the name to `Starters 2`; `Update Category`. Edit it again. | The description field shows `Hot starters` both times; after saving, the description is still `Hot starters` (a developer can confirm in the database). (Today: the field is empty and the save clears the description.) | High |

## MENU-02 — Manage menu items

Use case: [02-manage-menu-items.md](../../features/menu/02-manage-menu-items.md) · Source of these rows: [02-manage-menu-items.tester.md](../../features/menu/test-cases/02-manage-menu-items.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-manage-menu-items.md](../../features/menu/02-manage-menu-items.md). Screen text: [ui-ux.md §2](../../features/menu/ui-ux.md#2-item-management-app). Fixtures: [README.md](../../features/menu/test-cases/README.md#fixtures).
> Signed in as OWN-A; Item Management open (phone: menu → `Item Management`; tablet: Setup) unless stated.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| MENU-02-T01 | MENU-02 | Category & Item Management | AC1 (MENU-D2 fixed) | As in the shared setup above | `Starters` | Look at the screen with `Starters` selected. | `Loading menu items...`, then `Paneer Tikka`, `Chicken 65`, and `Old Dish` faded; no `Gone Dish`. | High |
| MENU-02-T02 | MENU-02 | Category & Item Management | AC1 | As in the shared setup above | `Drinks`, `Desserts` | Pick `Drinks`; pull down to refresh. Pick `Desserts` (no items). | `Lime Soda`; the same after refreshing. `Desserts`: `No Items Found` / `Add menu items to start building your restaurant's offerings.` | High |
| MENU-02-T03 | MENU-02 | Category & Item Management | AC2 (MENU-D1 fixed) | As in the shared setup above | `Paneer Butter Masala`, `280`, `Veg`, `Save Item` | Add; `Paneer Butter Masala`, `280`, a description, `Veg`; `Save Item`. Open the ordering screen. | `Saving...`; sheet closes; toast `Menu item added`; the item is listed; the ordering screen offers it. | High |
| MENU-02-T04 | MENU-02 | Category & Item Management | AC3 | As in the shared setup above | `Save Item` | Add; `Save Item` with name and price empty. | `Name is required`, `Price is required` in red. | High |
| MENU-02-T05 | MENU-02 | Category & Item Management | AC4 | As in the shared setup above | `Tap to upload image` | In the sheet tap `Tap to upload image`; choose the gallery; pick a large photo; save. | Chooser sheet; `Compressing image...`; the preview fills the box; toast `Image updated successfully`; after saving, the card shows the photo. | High |
| MENU-02-T06 | MENU-02 | Category & Item Management | AC4 | As in the shared setup above | Fixtures in the shared setup | Deny camera access permanently in system settings; tap the image box; choose the camera. | Dialog `Camera access is off` / `Allow Camera for this app in Settings to take photos.` with `Open Settings`, which opens the app's settings. | High |
| MENU-02-T07 | MENU-02 | Category & Item Management | AC5 | As in the shared setup above | Fixtures in the shared setup | Open the ordering screen (Home → Dine In → a table, or Takeaway). | `Paneer Tikka`, `Chicken 65`, `Lime Soda` offered; `Old Dish` (inactive) and `Gone Dish` (deleted) not offered. | High |
| MENU-02-T08 | MENU-02 | Category & Item Management | AC9 | As in the shared setup above | `Free Item`, `0`, `Save Item` | Add; `Free Item`, price `0`; `Save Item`. | Toast `The price field must be greater than 0.`; the sheet stays open with the values; nothing added. | High |
| MENU-02-T09 | MENU-02 | Category & Item Management | AC6 (MENU-D2 fixed) | As in the shared setup above | `Paneer Tikka`, `260`, `Update Item` | Edit `Paneer Tikka`; price `260`; `Update Item`. | `Updating...`; toast `Menu item updated`; the card shows `₹260.00`; so does the ordering screen. | High |
| MENU-02-T10 | MENU-02 | Category & Item Management | AC7 (MENU-D2 fixed) | As in the shared setup above | `Chicken 65`, `Deactivate` | Switch `Chicken 65` off; `Deactivate`. Open the ordering screen. Switch it on again. | Toast `Menu item "Chicken 65" deactivated`; card faded; the ordering screen no longer offers it. On again: `Menu item "Chicken 65" activated`; offered again. | High |
| MENU-02-T11 | MENU-02 | Category & Item Management | AC8 | As in the shared setup above | `paneer tikka`, `Starters`, `Paneer Tikka`, `Drinks` | Add `paneer tikka` to `Starters`; save. Then add `Paneer Tikka` to `Drinks`. | First: toast `Menu item name already exists in this category`; the sheet stays open. Second: `Menu item added`. | High |
