# 10 — Delivery board

**Screens:** Delivery Orders.

**Use cases:** DLV-01, DLV-02 · **Test cases:** [developer](../../Frontend-Test-Cases/10-Delivery-Board/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/10-Delivery-Board/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `DeliveryScreen` | Home `DELIVERY` | Home tile | ✓ | ✓ | — | DLV |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [DLV-01](../../features/delivery/01-open-delivery-board.md) | Open the delivery board | O, W | Delivery Orders | Open delivery orders with stage, customer and items. | 6 | 10 |
| [DLV-02](../../features/delivery/02-move-delivery-order.md) | Move a delivery order on | O, W | Delivery Orders | Accept / Reject, Out For Delivery, Complete Payment. | 3 | 14 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-ORD-08 | Delivery board: `Pending` → `Accepted` → `Out for Delivery` → `Complete Payment`, polled every 15 s. Orders come from online ordering only (DLV-D4). | O, W | In app (DLV-D1, D2, D3 fixed 2026-12-04; `Complete Payment` opens Bill Payment) | [DLV](../../features/delivery/) |

## 4. Workflow

### W9. Delivery board

Home `DELIVERY` → board (polled every 15 s) → `Accept` / `Reject` → `Out For Delivery` → `Complete Payment`. Orders come only from online ordering (DLV-D4). `Complete Payment` opens Bill Payment; after a full payment the order leaves the board (DLV-D3, since 2026-12-04). Spec: [DLV](../../features/delivery/).

## 5. Field validation

No input fields on these screens.

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Delivery board | `POST /api/orders/channel/{channelId}` | T | Open, every 15 s | owner, waiter | [DLV](../../features/delivery/api-contract.md) |
| Delivery board — move | `POST /api/orders/update-status/{kotId}` | T | `Accept`, `Reject`, `Out For Delivery` (`Complete Payment` opens Bill Payment — BILL, since 2026-12-04) | owner, waiter | DLV |

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Delivery board | A valid channel query | DLV-D1 / D2 / D3 | Fixed 2026-12-04 (DLV-D3 server and app) |

## 7. Waiting on the server

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Delivery board | `POST /api/orders/channel/{channelId}` | T | Open, every 15 s | owner, waiter | [DLV](../../features/delivery/api-contract.md) |
| Delivery board — move | `POST /api/orders/update-status/{kotId}` | T | `Accept`, `Reject`, `Out For Delivery` (`Complete Payment` opens Bill Payment — BILL, since 2026-12-04) | owner, waiter | DLV |

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| Delivery board | A valid channel query | DLV-D1 / D2 / D3 | Fixed 2026-12-04 (DLV-D3 server and app) |

## 8. Open questions

None specific to these screens.
