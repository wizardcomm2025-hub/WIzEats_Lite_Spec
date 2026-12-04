# 03 — Chef dashboard

## Summary

From the drawer (Kitchen → `Dashboard`) the chef sees **Today's Overview** with three counts: Received, Accepted and Rejected. Since 2026-12-04 the counts are the restaurant's KOTs of the day (KITCH-D3, server part). The app shows these cards for role `chef` in any letter case (KITCH-D3, app part since the same day).

## Prerequisites

- **Backend:** `POST /api/chef/dashboard` — [api-contract.md](./api-contract.md#post-apichefdashboard)
- **Data:** `kots`, `order_items`

## Actors & preconditions

- **Actor:** chef. The API refuses other roles (since 2026-12-04, KITCH-D2 / X-D1).
- **Preconditions:** signed in.

## Main flow

1. The chef opens the drawer and taps `Dashboard` under `Kitchen`.
2. If `role` is `chef` in any letter case (KITCH-D3, since 2026-12-04), the app posts `/chef/dashboard` (once per sign-in; pull to refresh asks again).
3. The server counts the restaurant's KOTs created today (server time): `total_received` all, `total_accepted` status 1, 3 or 4, `total_rejected` status 2 (since 2026-12-04; before, only KOTs whose `chefId` was the caller, accepted = status 1).
4. The app shows three cards: `Received`, `Accepted`, `Rejected`. The header shows the user's name and `CHEF-<userId>`.

## Alternative flows

- **Role saved as `chef` / `CHEF`** (panel or API). The chef cards, as for `Chef` (since 2026-12-04; before, the app called the waiter dashboard and showed `Total Orders`, header `WAIT-<userId>`).
- **A KOT moved to Completed or Ready.** It stays in Accepted (since 2026-12-04).
- **Server error.** 500 `Something went wrong`; the app keeps its loader or last counts.

## Acceptance criteria

1. Given CHF-A and no KOTs today, when the dashboard opens, then `Received 0`, `Accepted 0`, `Rejected 0`.
2. *(KITCH-D3)* Given REST-A has three KOTs today — one Pending, one Ready, one Rejected — then `Received 3`, `Accepted 1`, `Rejected 1`, whoever changed them.
3. *(KITCH-D3, fixed 2026-12-04)* Given a chef saved as `chef`, then the app shows the chef cards.

## Platform notes

### POS API

`StaffController::getChefDashboardDetails` → `StaffService::getChefKotStats`. Since 2026-12-04 it counts the restaurant's KOTs through `order_items` (before, by `chefId` only).

### Data — MySQL

Read only.

### POS app

`waiterDashboard/waiterScreen.tsx` (`isChef = resolveRole(user?.role) === 'chef'`, any letter case, like the rest of the app, since 2026-12-04), `StatsOverview`.

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- The waiter dashboard — WAIT.

## Open questions

- None open. Related decision: KITCH-D3 (fixed).
