# 07 — Use the Menu, Tables & Zones and Users tabs

## Summary

A super admin manages a restaurant's menu, zones and tables, and staff from three profile tabs instead of separate sidebar pages. The forms and dialogs are today's ([MENU-03](../menu/03-menu-in-panel.md), [TBL-03](../tables/03-zones-tables-in-panel.md), [STAFF-04](../staff/04-edit-users-in-panel.md)). The tabs add sub-tabs, counts, a category filter and search for items, tables grouped by zone, and an owner row pinned first that can't be deactivated. Whether admins should edit here at all is ARP-Q6. Until it is answered, today's editing stays.

## Prerequisites

- **Backend:** `GET /admin/restaurants/{id}/menu/…`, `…/tables/…` and `…/users` ([api-contract.md](./api-contract.md#profile)), and today's save routes ([MENU](../menu/api-contract.md), [TBL](../tables/api-contract.md), [STAFF](../staff/api-contract.md)), with the owner rule on `POST /admin/user/update` ([api-contract.md → Saves](./api-contract.md#saves-unchanged-routes-changed-rules)).
- **Data:** `item_categories`, `menu_items`, `zones`, `tables`, `users`.
- **Depends on:** [02](./02-open-restaurant-profile.md); MENU-03, TBL-03 and STAFF-04.

## Actors & preconditions

- **Actor:** a super admin.
- **Trigger:** opening the Menu, Tables & Zones or Users tab.
- **Preconditions:** signed in.

## Main flow

1. **Menu.** The page opens on `Categories`, with the counts `<n> categories · <m> items`. Each category row shows its item count (`4 items`), its Visible switch and edit.
2. **Menu → Items.** Lists items with their category and price. The `Category` filter (all, or one category) and `Search items` (by name) narrow the list, and work together.
3. **Tables & Zones.** Opens on `Zones`. `Tables` shows one card per zone with `<n> tables · <s> seats` and a tile per table (name and seats). Zones with the same name are numbered for display: `Main Hall (2)`.
4. The header counts read `<z> zones · <t> tables · <s> seats`.
5. **Users.** Lists every user of the restaurant with name, phone, a role chip, the Active switch and edit. The summary reads `<n> users · 1 owner, …`.
6. The owner row is pinned first. Its switch is on and disabled, with `Owner, always active`.
7. Add, edit and the switches behave as in MENU-03, TBL-03 and STAFF-04. After a save, the tab reloads on the same sub-tab, filter and search.
8. Neither the date filter nor Download shows on these tabs (ARP-D7).

## Alternative flows

- **Zone with no tables.** Its card shows `No tables in this zone`.
- **Category with no items.** `0 items`.
- **Filter plus search with no match.** An empty table; the text is not in the design (ARP-Q12).
- **Owner deactivation sent directly.** `POST /admin/user/update` with the owner's `id` and `status` 0 → 422 and nothing saved. The message is Blocked: ARP-Q12.
- **Delete icon, `+ Add User`, Manager / Cashier roles.** Not built until ARP-Q10 is answered. Today `+ Add User` does nothing (STAFF-04).
- **View only decided (ARP-Q6).** If answered "view only", the add, edit and switch controls are removed. This use case changes then.

## Acceptance criteria

1. Given REST-A with 3 categories holding 4, 2 and 0 items, then Categories shows `3 categories · 6 items` and the rows `4 items`, `2 items`, `0 items`.
2. Given Items with `Category: <C1>`, then only C1's items show. Searching a name within it narrows further.
3. Given 2 zones (`Main Hall` with tables of 4 + 4 seats, `Balcony` with none), then Tables shows `Main Hall` · `2 tables · 8 seats` with two tiles, and `Balcony` · `0 tables · 0 seats` · `No tables in this zone`.
4. Given two zones both named `Main Hall`, then the second shows as `Main Hall (2)`.
5. Given REST-A's users, then the owner is the first row, with a disabled on switch and `Owner, always active`.
6. Given a waiter's switch turned off, then the save works as in STAFF-04.
7. Given an item edited and saved on Items filtered to C1, then the page returns to Items with C1 still selected.
8. Given any of these tabs, then there is no date filter and no Download, and the range stays in the links back to Reports.

## Platform notes

### POS API

Not touched. Web routes behind `auth:admin`. The saves are today's panel routes, plus the owner rule.

### Data — MySQL

Reads as in MENU-03, TBL-03 and STAFF-04. The counts are computed per category and per zone. Item counts include what the list includes (deleted rows, as in MENU-03 today). Seats are Σ `tables.capacity`. The writes are those features'.

### POS app

Not touched. Changes show in the app as MENU, TBL and STAFF specify.

### Super-admin panel

These tabs replace the Category, Item, Zone, Table and User Management pages. Texts are in [ui-ux.md §8–10](./ui-ux.md#8-menu-tab).

### Integrations

Image upload for items, as in MENU-03.

## Configuration

None.

## Out of scope

- Delete actions, adding users and new roles (ARP-Q10).
- Floors and rooms: the design has no tab for them ([ROOM](../rooms/README.md); not in the panel today).

## Open questions

- ARP-Q6, ARP-Q10 and ARP-Q12. See the [README](./README.md#cross-cutting-open-questions).
