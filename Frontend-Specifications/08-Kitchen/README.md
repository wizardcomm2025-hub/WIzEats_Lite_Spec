# 08 — Kitchen Orders & Chef Dashboard

**Screens:** Kitchen Orders (KOT screen), Chef Dashboard.

**Use cases:** KITCH-01, KITCH-02, KITCH-03 · **Test cases:** [developer](../../Frontend-Test-Cases/08-Kitchen/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/08-Kitchen/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `KOT` (Kitchen Orders) | Drawer `KOT` | Rail `KOT` | — | — | ✓ (start) | KITCH-01/02 |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [KITCH-01](../../features/kitchen/01-see-kots-by-stage.md) | See KOTs by stage | C | Kitchen Orders | Tabs New, Preparing, Completed, Ready. | 7 | 13 |
| [KITCH-02](../../features/kitchen/02-move-kot-through-stages.md) | Move a KOT through its stages | C | Kitchen Orders | Accept or reject, then Completed, then Ready. | 3 | 14 |
| [KITCH-03](../../features/kitchen/03-chef-dashboard.md) | Chef dashboard | C | Dashboard | Today's Received / Accepted / Rejected. | 6 | 9 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-KOT-05 | Kitchen screen: tabs `New`, `Preparing`, `Completed`, `Ready`; `Accept` / `Reject`, `Mark Completed`, `Mark Ready`; polled every 15 s. | C | In app; **lists are empty until KITCH-D1 is fixed** (server sends raw IDs; still true in the backend checked 2026-12-02) | [KITCH](../../features/kitchen/) |
| FR-KOT-09 | Chef / waiter dashboards: today's counts. | C, W | In app; figures *To fix* KITCH-D3 / WAIT-D3 | [KITCH-03](../../features/kitchen/03-chef-dashboard.md), [WAIT-03](../../features/waiter/03-waiter-dashboard.md) |

## 4. Workflow

### W7. Kitchen (chef)

| # | Step | Screen | Spec |
|---|---|---|---|
| 1 | Sign in → Kitchen Orders opens on `New` | KOT | KITCH-01 |
| 2 | `Accept` (or `Reject`) | `New` tab | KITCH-02 |
| 3 | `Mark Completed`, then `Mark Ready` | `Preparing` → `Completed` → `Ready` | KITCH-02 |
| 4 | Today's counts | Chef Dashboard | KITCH-03 |

**Today the tabs stay empty:** the server can't list or update KOTs (KITCH-D1, still present in the backend on 2026-12-02).

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Kitchen Orders | `POST /api/chef/pending-kots` | T | Open, tab change, every 15 s | chef | [KITCH](../../features/kitchen/api-contract.md) |
| Kitchen Orders — move | `POST /api/chef/update-status/{kotId}` | T | `Accept`, `Reject`, `Mark Completed`, `Mark Ready` | chef | KITCH |
| Chef Dashboard | `POST /api/chef/dashboard` | T | Open | chef | KITCH |

## 7. Waiting on the server

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Kitchen tabs, chef moves | Hex IDs in `pending-kots`; `update-status` finds KOTs by hex | KITCH-D1 | **Not fixed**: the backend checkout still selects the raw `k.kotId` and updates by the hex string |

## 8. Open questions

None specific to these screens.
