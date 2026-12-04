# 09 — Waiter Dashboard & Ready Orders

**Screens:** Ready Orders (Pickup / Delivered), Waiter Dashboard.

**Use cases:** WAIT-01, WAIT-02, WAIT-03 · **Test cases:** [developer](../../Frontend-Test-Cases/09-Waiter-Dashboard-and-Ready-Orders/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/09-Waiter-Dashboard-and-Ready-Orders/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `WaiterDashboard` (Waiter / Chef Dashboard) | Drawer `Dashboard` | Rail `Dashboard` | — | ✓ | ✓ | WAIT-03, KITCH-03 |
| `WaiterOrderScreen` (Ready Orders) | Drawer `Ready Orders` | Rail `Ready` | — | ✓ | — | WAIT-01/02 |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [WAIT-01](../../features/waiter/01-see-ready-orders.md) | See ready orders | W | Ready Orders | KOTs ready and not yet picked up. | 5 | 10 |
| [WAIT-02](../../features/waiter/02-mark-kot-delivered.md) | Mark a KOT delivered | W | Ready Orders | `Delivered to Customer`. | 3 | 15 |
| [WAIT-03](../../features/waiter/03-waiter-dashboard.md) | Waiter dashboard | W | Dashboard | Today's orders and top items. | 5 | 8 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-KOT-06 | Waiter pick-up: `Ready Orders` → `Delivered to Customer`; a `Delivered` tab shared across devices. | W | In app (WAIT-D1 and WAIT-D2 fixed 2026-12-04, server and app: cards titled `KOT #<kotNumber>`; `Delivered` loaded from the server) | [WAIT](../../features/waiter/) |
| FR-KOT-09 | Chef / waiter dashboards: today's counts. | C, W | In app (KITCH-D3 and WAIT-D3 fixed 2026-12-04; chef cards for `chef` in any letter case) | [KITCH-03](../../features/kitchen/03-chef-dashboard.md), [WAIT-03](../../features/waiter/03-waiter-dashboard.md) |

## 4. Workflow

### W8. Waiter pick-up

Ready Orders → `Pickup` tab → `Delivered to Customer` → the card moves to `Delivered`. Waiter Dashboard for today's figures. Depends on W7 (WAIT-D1). Spec: [WAIT](../../features/waiter/).

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Ready Orders | `POST /api/waiter/ready-kots` | T | Open, every 15 s, pull, after a pick-up; again with `{ "pickedUp": true }` for `Delivered` (WAIT-D2, since 2026-12-04) | waiter | [WAIT](../../features/waiter/api-contract.md) |
| Ready Orders — pick up | `POST /api/waiter/updatePickedUpStatus/{kotId}` | T | `Delivered to Customer` | waiter | WAIT |
| Waiter Dashboard | `POST /api/waiter/dashboard` | T | Open | waiter | WAIT |

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Ready Orders | Same for `ready-kots` / `updatePickedUpStatus` | WAIT-D1 | Fixed 2026-12-04 (server and app) |

## 7. Waiting on the server

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Ready Orders | `POST /api/waiter/ready-kots` | T | Open, every 15 s, pull, after a pick-up; again with `{ "pickedUp": true }` for `Delivered` (WAIT-D2, since 2026-12-04) | waiter | [WAIT](../../features/waiter/api-contract.md) |
| Ready Orders — pick up | `POST /api/waiter/updatePickedUpStatus/{kotId}` | T | `Delivered to Customer` | waiter | WAIT |

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Ready Orders | Same for `ready-kots` / `updatePickedUpStatus` | WAIT-D1 | Fixed 2026-12-04 (server and app) |

## 8. Open questions

None specific to these screens.
