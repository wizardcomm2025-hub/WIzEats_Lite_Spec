# 03 — Chef dashboard

## Summary

From the drawer (Kitchen → `Dashboard`) the chef sees **Today's Overview** with three counts: Received, Accepted and Rejected. Since 2026-12-04 the counts are the restaurant's KOTs of the day (KITCH-D3, server part). The app still shows these cards only for role exactly `Chef` (app part, To fix).

## Prerequisites

- **Backend:** `POST /api/chef/dashboard` — [api-contract.md](./api-contract.md#post-apichefdashboard)
- **Data:** `kots`, `order_items`

## Actors & preconditions

- **Actor:** chef. The API refuses other roles (since 2026-12-04, KITCH-D2 / X-D1).
- **Preconditions:** signed in.

## Main flow

1. The chef opens the drawer and taps `Dashboard` under `Kitchen`.
2. If `role` is exactly `Chef` (target: `chef` in any case — KITCH-D3), the app posts `/chef/dashboard` (once per sign-in; pull to refresh asks again).
3. The server counts the restaurant's KOTs created today (server time): `total_received` all, `total_accepted` status 1, 3 or 4, `total_rejected` status 2 (since 2026-12-04; before, only KOTs whose `chefId` was the caller, accepted = status 1).
4. The app shows three cards: `Received`, `Accepted`, `Rejected`. The header shows the user's name and `CHEF-<userId>`.

## Alternative flows

- **Role saved as `chef` / `CHEF`** (panel or API). Today the app treats the user as a waiter here: it calls the waiter dashboard and shows `Total Orders` (WAIT), header `WAIT-<userId>`. *Target:* the chef cards.
- **A KOT moved to Completed or Ready.** It stays in Accepted (since 2026-12-04).
- **Server error.** 500 `Something went wrong`; the app keeps its loader or last counts.

## Acceptance criteria

1. Given CHF-A and no KOTs today, when the dashboard opens, then `Received 0`, `Accepted 0`, `Rejected 0`.
2. *(KITCH-D3)* Given REST-A has three KOTs today — one Pending, one Ready, one Rejected — then `Received 3`, `Accepted 1`, `Rejected 1`, whoever changed them.
3. *(Target, KITCH-D3 — app part)* Given a chef saved as `chef`, then the app shows the chef cards. (Today: the waiter dashboard.)

## Platform notes

### POS API

`StaffController::getChefDashboardDetails` → `StaffService::getChefKotStats`. Since 2026-12-04 it counts the restaurant's KOTs through `order_items` (before, by `chefId` only).

### Data — MySQL

Read only.

### POS app

`waiterDashboard/waiterScreen.tsx` (`isChef = user?.role === 'Chef'`, case-sensitive, unlike the rest of the app), `StatsOverview`.

### Super-admin panel

None.

### Integrations

None.

## Configuration

None.

## Out of scope

- The waiter dashboard — WAIT.

## Open questions

- None open. Related decision: KITCH-D3 (server fixed, app part open).
