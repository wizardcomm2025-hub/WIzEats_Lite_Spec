# 02 — Open a restaurant's profile

## Summary

A super admin opens one restaurant's profile. A fixed header shows who the restaurant is and how it is doing: identity, approval, compliance, setup and *At a glance* figures. A tab bar leads to Reports, Order History, Menu, Tables & Zones, Users and Settings. The profile replaces the per-restaurant sidebar, and old links redirect to the matching tab. A pending restaurant's profile shows an approval banner.

## Prerequisites

- **Backend:** `GET /admin/restaurants/{id}` and the tab routes, plus the redirects from the old URLs, in [api-contract.md → Profile](./api-contract.md#profile) and [Old URLs](./api-contract.md#old-urls-redirects).
- **Data:** `restaurants`, `restaurant_configs`, `order_channels`, `users`, and the counted orders for *At a glance* ([data-model.md](./data-model.md#counting-rules-arp-d4-arp-d5)).
- **Depends on:** [01](./01-browse-directory.md); [ONB-03](../onboarding/03-approve-or-reject.md) for the banner's buttons.

## Actors & preconditions

- **Actor:** a super admin.
- **Trigger:** clicking a directory row; opening a profile link; opening an old panel URL.
- **Preconditions:** signed in.

## Main flow

1. `/admin/restaurants/{id}` redirects to the Reports tab (Sales Summary), keeping the query.
2. The page shows the top bar, `← All restaurants`, the profile header and the tab bar ([ui-ux.md §4–5](./ui-ux.md#4-profile-header-every-tab)).
3. The header shows the name, the `WhizEats Lite` label, status and approval chips, owner, phone, address, GST, FSSAI, the short ID, `On WhizEats since`, and the setup chips (the enabled channels and `KOT on` / `KOT off`).
4. *At a glance* shows Last order (relative, with the exact time), Orders this month, Revenue this month and Users. These come from the shared report endpoints and ignore the range (ARP-D4).
5. The tab bar shows `Order History` with the current live-order count and `Users` with the total.
6. The tab bar sticks to the top while scrolling, and the browser title is the restaurant's name.
7. `← All restaurants` returns to the directory.

## Alternative flows

- **Pending restaurant.** The approval chip reads `Pending approval`. The banner `Awaiting approval. Check GST and FSSAI before approving.` shows with `Accept` and `Reject`. The Reports tab shows `No reports yet` / `Reports will appear once this restaurant is approved and takes its first order.` Accepting reloads with `Approved`, and the banner goes.
- **Rejected restaurant.** The chip reads `Rejected`. There is no banner, and the profile opens as normal.
- **Inactive restaurant.** The chip reads `Inactive`, and the profile works as normal.
- **Missing values.** GST, FSSAI, phone or address empty → `Not added` in ink-muted. GST or FSSAI missing also shows an amber warning icon.
- **No logo.** The tile shows the name's first letter on primary-soft.
- **No paid order.** Last order shows `No orders yet`. Orders and Revenue this month show `0` and `₹0.00`.
- **Channel switched off with past orders.** It is not a setup chip (setup shows enabled channels only), but it still shows in reports for ranges with its orders (ARP-D3).
- **Old URL.** For example `/admin/analytics/{id}?filter=30days` → 301 to `/admin/restaurants/{id}/reports/sales-summary?range=30d`. The full table is in [api-contract.md](./api-contract.md#old-urls-redirects).
- **Unknown, malformed or not-onboarded ID.** Blocked: ARP-Q12 (proposed: 404 page).
- **Signed out.** Redirected to `/`.

## Acceptance criteria

1. Given REST-A, when `/admin/restaurants/{REST-A}` opens, then it lands on `…/reports/sales-summary` with the Reports tab active.
2. Given REST-A with a GST, FSSAI, Delivery on, Room Service off, Takeaway on and KOT on, then the header shows them. The setup chips are `Dine In`, `Takeaway`, `Delivery` and `KOT on`, with no `Room Service`.
3. Given REST-A with no FSSAI, then the header shows `FSSAI` `Not added` with an amber warning icon.
4. Given paid orders this month worth ₹1,050.00 over 2 orders, the last paid 5 days ago at 2:27 PM, then *At a glance* reads: Last order `5 days ago` with `<D Mon>, 2:27 PM` under it; Orders this month `2` with `<Mon YYYY>`; Revenue this month `₹1,050.00` with `<Mon YYYY>`. Hovering Last order shows the exact time.
5. Given the range `7d` is in the URL, then *At a glance* is unchanged by it.
6. Given 3 live orders and 4 users, then the tabs read `Order History · 3 live` and `Users 4`.
7. Given REST-P (pending), then the banner and its buttons show, and the Reports tab shows `No reports yet`.
8. Given each old URL in the redirect table, then it answers 301 to the matching new URL, with `filter` mapped to `range`.
9. Given any tab, then the header and tab bar are the same, and the browser title is the restaurant's name.
10. Given a long page, when scrolling, then the tab bar stays at the top.

## Platform notes

### POS API

Not touched. Web routes behind `auth:admin` ([api-contract.md → Profile](./api-contract.md#profile)). *At a glance* reads the shared report endpoints with the restaurant's ID (ARP-D4, ARP-Q1).

### Data — MySQL

Reads `restaurants`, `restaurant_configs`, `order_channels` (`isActive`, `isDelete`), `users` (count, owner vs staff by `role`) and the counted orders of the current IST month. Writes nothing.

### POS app

Not touched.

### Super-admin panel

This replaces the sidebar layout of the ADM, MENU, TBL, STAFF and RST panel pages. Texts are in [ui-ux.md §4–5](./ui-ux.md#4-profile-header-every-tab).

### Integrations

Not touched.

## Configuration

None. The product label is fixed (ARP-D11).

## Out of scope

- The approve / reject rules ([ONB-03](../onboarding/03-approve-or-reject.md)).
- Editing the header's facts (done in Settings, [08](./08-edit-settings.md)).

## Open questions

- ARP-Q5 (`On WhizEats since`) and ARP-Q12 (unknown ID). See the [README](./README.md#cross-cutting-open-questions).
