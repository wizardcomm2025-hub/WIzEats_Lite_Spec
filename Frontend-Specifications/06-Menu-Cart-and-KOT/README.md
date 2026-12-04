# 06 — Ordering menu, cart & KOT

**Screens:** Ordering menu, Cart, KOT sheet (phone) / KOT banner (tablet).

**Use cases:** ORD-02, ORD-03, ORD-04 · **Test cases:** [developer](../../Frontend-Test-Cases/06-Menu-Cart-and-KOT/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/06-Menu-Cart-and-KOT/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `MenuOrderFlowScreen` (ordering menu) | From a table / room / Takeaway | Rail `Menu` | ✓ | ✓ | — | ORD-02 |
| `Cart` (cart, KOT sheet) | Cart badge / footer | Order panel (right) | ✓ | ✓ | — | ORD-02/03/04 |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [ORD-02](../../features/orders/02-send-first-kot.md) | Send the first KOT (create the order) | O, W | Menu, Cart | Add items, tick the ones to send, add a note, send. Creates the order. | 10 | 22 |
| [ORD-03](../../features/orders/03-add-kot.md) | Add a KOT to a running order | O, W | Cart | Further KOTs on the same order until it is billed. | 4 | 11 |
| [ORD-04](../../features/orders/04-view-running-order.md) | View a running order | O, W | Cart | An existing order's KOTs and lines. | 3 | 7 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-POS-04 | Ordering menu: category list, item list with veg mark and price, search by item name. Only active items in active categories. | O, W | In app | [ORD ui-ux](../../features/orders/ui-ux.md), [MENU](../../features/menu/) |
| FR-POS-05 | Item availability: an inactive item or category isn't offered. No stock count. | O, W | In app (stock: not in app) | ORD-02-T09 |
| FR-POS-06 | Cart: add items, change quantity (+ / −; − at quantity 1 removes the line), tick or untick lines for the next KOT, add a KOT note. | O, W | In app | [ORD-02](../../features/orders/02-send-first-kot.md) |
| FR-POS-07 | Line prices and subtotal are computed in the app from menu prices. | O, W | In app; server trusts them *To fix* ORD-D1 | [ORD README](../../features/orders/README.md#decisions) |
| FR-POS-08 | Changing the channel with items in the cart asks `Switch to <channel>?`. | O, W | In app | [ORD ui-ux](../../features/orders/ui-ux.md) |
| FR-POS-09 | Customer name and phone: optional for Takeaway, required for Delivery. | O, W | In app (ORD-D3 fixed 2026-12-04) | [ORD-02](../../features/orders/02-send-first-kot.md) |
| FR-POS-10 | Item customisation (notes per item, modifiers) | — | Not in app (one note per KOT only) | gap §4 |

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-ORD-01 | The first KOT creates the order (`<restaurantCode>/<n>`, restarting daily). The order is linked to its table or room. | O, W | In app (ORD-D2 fixed); numbering fixed (ORD-D3, 2026-12-04) | [ORD-02](../../features/orders/02-send-first-kot.md) |
| FR-ORD-02 | Add KOTs to a running order until the bill is generated. | O, W | In app | [ORD-03](../../features/orders/03-add-kot.md) |
| FR-ORD-03 | View a running order with all its KOTs and lines. | O, W | In app | [ORD-04](../../features/orders/04-view-running-order.md) |
| FR-ORD-04 | One running order per table. | O, W | Target ORD-D4 | ORD-02-T07 |
| FR-ORD-06 | Order status as the app shows it: in progress, bill generated, paid. | O, W | In app | [Glossary → Order](../../project-overview.md#glossary) |
| FR-ORD-07 | Edit or cancel an order or a sent line; void a bill | — | Not in app (no screen or endpoint; void and refund out of scope) | gap §4 |

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-KOT-01 | Send a KOT with the ticked lines. With KOT grouping on, unticked lines are **held** in the cart for a later KOT on the same order. With it off, all lines go. | O, W | In app | [ORD-02](../../features/orders/02-send-first-kot.md), `kotSelection.ts` |
| FR-KOT-02 | Several KOTs per order, each numbered. The KOT card lists them under one order number. | O, W | In app; numbering fixed (ORD-D3, 2026-12-04) | [ORD-03](../../features/orders/03-add-kot.md) |
| FR-KOT-03 | KOT card / sheet (phone) and KOT banner (tablet) with `Print KOT`, share, `Continue Order`, and `Collect Payment` for takeaway. | O, W | In app | [ORD ui-ux](../../features/orders/ui-ux.md), [PRN-03](../../features/printer/03-print-bill-or-kot.md) |
| FR-KOT-04 | No duplicate KOT on a retry after no reply: same `Idempotency-Key`, plus the warning text. | O, W | App side in app; server *To fix* ORD-D4 | FE-05-D06 |
| FR-KOT-07 | KOT reprint: print again from the KOT card or banner while it's open. | O, W | In app | [PRN-03](../../features/printer/03-print-bill-or-kot.md) |
| FR-KOT-08 | Reprint an older KOT from Order History | — | Not in app (bills can be reprinted, KOTs can't) | gap §4 |

## 4. Workflow

### W4. Dine-in order (owner or waiter)

| # | Step | Screen | Spec |
|---|---|---|---|
| 1 | `DINE IN` | Home | ORD-01 |
| 2 | Pick the zone; tap a green table → `Ready to Occupy` | Table grid | ORD-01 |
| 3 | Browse categories or search; add items | Ordering menu | ORD-02 |
| 4 | Change quantities; untick items to hold; add a note | Cart | ORD-02 |
| 5 | Send the KOT → toast, KOT sheet (print / share) | Cart → KOT sheet | ORD-02, PRN-03 |
| 6 | More items later: tap the `Ordered` table → cart → add → send | Table grid → Cart | ORD-03, ORD-04 |
| 7 | `View Bill` → discount if any → continue | Bill Breakdown | BILL-01 |
| 8 | Take the payment → success → the table is free | Bill Payment | BILL-02 |

### W5. Takeaway order

`TAKEAWAY` → ordering menu → cart → send the KOT → KOT sheet: `Print KOT`, then `Collect Payment` → Bill Payment → `Next Order`. On a tablet, `New Order` parks the order (`Order #<number> saved — collect it from Order History.`) and its bill is taken later from Order History → `Live`. Spec: [ORD](../../features/orders/), [BILL-01](../../features/billing/01-generate-bill.md).

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Cart — customer block | Name; Phone | Delivery: both required; phone pattern. Takeaway: optional, pattern if filled in | `Customer name is required` · `Customer phone is required` | In app (ORD-D3 fixed 2026-12-04). First KOT only; not shown for Dine In / Room Service | [ORD ui-ux](../../features/orders/ui-ux.md) |
| Cart — send KOT | Ticked lines | At least one ticked | toast `Tick at least one item to send on this KOT.` | `items` required, quantity integer ≥ 1 | ORD-02 |
| Cart — quantity | Quantity | + / − only; − at 1 removes the line. Can't be typed, so no 0, negative or fraction | — | ≥ 1 integer; no maximum (ORD-02-D07) | ORD-02 |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Ordering menu | `POST /api/item/getMenuItems` | T | Open (cached once loaded) | owner, waiter | MENU, ORD |
| Cart — first KOT | `POST /api/orders/createOrder` (+ `Idempotency-Key`) | T | Send KOT | owner, waiter | ORD |
| Cart — further KOT | `POST /api/orders/kots/{orderId}` (+ key) | T | Send KOT | owner, waiter | ORD |
| Cart — open a running order | `POST /api/orders/{orderId}` | T | Tap an `Ordered` table / room, or a live order | owner, waiter | ORD |

## 7. Waiting on the server

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| No duplicate KOT / payment on retry | Honour `Idempotency-Key` | ORD-D4, BILL-D3 | Not fixed |
| Trusted prices and totals | Price items from `menu_items`; recompute totals | ORD-D1, BILL-D1 | Not fixed |

## 8. Open questions

None specific to these screens.
