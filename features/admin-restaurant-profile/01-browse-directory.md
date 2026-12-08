# 01 — Browse the restaurant directory

## Summary

A super admin opens the Restaurant Directory to see every onboarded restaurant, with its status, its approval and the time of its last paid order. Counts at the top filter the list to active, inactive or pending restaurants. A search covers name, owner, phone and restaurant ID across all pages. Clicking a row opens that restaurant's profile. This replaces today's list ([ADM-02](../admin-panel/02-browse-restaurants.md)), which has a details row with `View Analytics` and a search over the current page only.

## Prerequisites

- **Backend:** `GET /admin`, see [api-contract.md → Directory](./api-contract.md#directory).
- **Data:** `restaurants`, and `payments` / `orders` for the last order, as in [data-model.md](./data-model.md#counting-rules-arp-d4-arp-d5).
- **Depends on:** [ADM-01](../admin-panel/01-sign-in-and-out.md) (sign-in); [ONB-03](../onboarding/03-approve-or-reject.md) (Accept / Reject).

## Actors & preconditions

- **Actor:** a super admin.
- **Trigger:** signing in, or `← All restaurants` on a profile.
- **Preconditions:** signed in to the panel (`auth:admin`).

## Main flow

1. The panel lists the restaurants that have finished onboarding (`isOnboardingDone` = 1), 25 a page.
2. The default sort is by `Last order`, newest first. Restaurants with no paid order come last, newest registration first.
3. The counts show `Total Restaurants`, `Active`, `Inactive` and `Pending approval` over all onboarded restaurants.
4. Each row shows the row number, name and short ID, owner, contact, location, last order, status and approval ([ui-ux.md §3](./ui-ux.md#3-restaurant-directory)).
5. Clicking a count filters the table to it, and clicking the same count again clears the filter.
6. Typing in search filters by name, owner, phone or ID over all onboarded restaurants, combined with any count filter.
7. Clicking a row, except on `Accept`, `Reject` or the copy icon, opens `/admin/restaurants/{id}` on the Reports tab.

## Alternative flows

- **Pending restaurant.** The approval column shows `Accept` and `Reject`. They work as in [ONB-03](../onboarding/03-approve-or-reject.md), and the row does not open.
- **No paid order yet.** `Last order` shows `No orders yet`.
- **Copy icon.** Copies the full 32-character ID. The row does not open.
- **Search with no match.** `No restaurants found`, with the counts unchanged.
- **Sort by name.** Clicking the `RESTAURANT` header sorts A → Z, and clicking again sorts Z → A. Clicking `LAST ORDER` returns to newest first.
- **Unknown query values.** An unknown `status`, `sort` or `dir` is ignored. A `page` past the last page gives an empty table with the footer.
- **Long address.** Capped at 2 lines, with the full text on hover.
- **Injection text in search.** Searched as plain text. No error, and no rows unless one matches literally.
- **Signed out.** Redirected to `/`.

## Acceptance criteria

1. Given 30 onboarded restaurants and 1 not onboarded, when the directory opens, then page 1 shows 25 rows and page 2 shows 5, the footer reads `Showing 1 to 25 of 30 results`, and the not-onboarded restaurant is absent.
2. Given restaurants with paid orders at different times and one with none, then they are listed by `Last order`, newest first, and the one with none is last with `No orders yet`.
3. Given 1 pending, 1 inactive and 4 active approved restaurants, then the counts read `6`, `5`, `1`, `1` (Total, Active, Inactive, Pending approval). Active counts `status` = 1, whatever the approval.
4. Given the counts, when `Pending approval` is clicked, then only the pending restaurant is listed, and clicking it again lists all.
5. Given a restaurant on page 2, when its owner's name is searched on page 1, then it appears.
6. Given a restaurant ID typed in full, in upper case or with dashes, then that restaurant is the only result.
7. Given a row, when it is clicked anywhere but `Accept`, `Reject` or the copy icon, then `/admin/restaurants/{id}/reports/sales-summary` opens.
8. Given the copy icon, when it is clicked, then the full ID is on the clipboard and the page stays.
9. Given a restaurant ID, then the row shows its first 8 and last 4 characters (`01a1158a…4022`), and hovering shows the full ID.
10. Given row numbers on page 2, then they continue from `26`.
11. There is no expand chevron, no details row and no `View Analytics`.

## Platform notes

### POS API

Not touched. A web route (`GET /admin`, `auth:admin`) with the query parameters in [api-contract.md → Directory](./api-contract.md#directory). Search, the filter and the sort run on the server.

### Data — MySQL

The query reads `restaurants` where `isOnboardingDone` = 1. The counts are computed over that set, not over the page. `Last order` is the latest payment time of the restaurant's paid orders ([data-model.md](./data-model.md#counting-rules-arp-d4-arp-d5), ARP-Q7). The ID search compares `HEX(restaurantId)` with the typed text, with dashes removed and upper-cased.

### POS app

Not touched.

### Super-admin panel

This replaces [ADM-02](../admin-panel/02-browse-restaurants.md)'s list, details row and page-only search (ADM-D3, for this page). Layout and texts are in [ui-ux.md §3](./ui-ux.md#3-restaurant-directory).

### Integrations

Not touched.

## Configuration

The page size (25) and the default sort are fixed in the design.

## Out of scope

- Accept and Reject themselves: [ONB-03](../onboarding/03-approve-or-reject.md).
- A Product column or filter (ARP-D11, ARP-Q9).
- Adding a restaurant from the panel.

## Open questions

- ARP-Q7 (which time `Last order` uses) and ARP-Q9 (no Product column) apply. See the [README](./README.md#cross-cutting-open-questions).
