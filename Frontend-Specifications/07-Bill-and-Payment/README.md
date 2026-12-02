# 07 — Bill Breakdown & Bill Payment

**Screens:** Bill Breakdown, Bill Payment, payment success dialog, customer display.

**Use cases:** BILL-01, BILL-02, BILL-03 · **Test cases:** [developer](../../Frontend-Test-Cases/07-Bill-and-Payment/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/07-Bill-and-Payment/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `BillBreakdownScreen` | Cart `View Bill` | In the order panel | ✓ | ✓ | — | BILL-01 |
| `BillPaymentScreen` | Bill Breakdown; `Collect Payment`; History bill button | In the order panel | ✓ | ✓ | — | BILL-02 |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [BILL-01](../../features/billing/01-generate-bill.md) | Generate the bill | O, W | Bill Breakdown, Bill Payment | Save the bill (with any discount) before payment. | 4 | 15 |
| [BILL-02](../../features/billing/02-take-payment.md) | Take payment | O, W | Bill Payment | Cash, UPI or split. Closes the order and frees the table. | 4 | 19 |
| [BILL-03](../../features/billing/03-get-saved-bill.md) | Get a saved bill | O, W | Bill Payment, History | Read a saved bill for a reprint. | 0 | 6 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-BILL-01 | Bill Breakdown: lines, subtotal, tax at the order's rate, discount entry (percent or ₹) when discount is on. Discount comes off the subtotal and is capped at it. | O, W | In app | [BILL-01](../../features/billing/01-generate-bill.md) |
| FR-BILL-02 | Bill arithmetic: taxable = subtotal − discount; tax = taxable × rate ÷ 100 to paise; grand total rounded to the rupee (.50 up); round-off shown. | O, W | In app; server stores the figures as sent *To fix* BILL-D1 | [Bill arithmetic](../../project-overview.md#ordering-and-billing-rules-from-the-code-and-the-feature-specs-2026-11-13) |
| FR-BILL-03 | Generate the bill: bill number per financial year; no further KOTs on that order. | O, W | In app; numbering lock *To fix* BILL-D3 | [BILL-01](../../features/billing/01-generate-bill.md) |
| FR-BILL-04 | Bill Payment: `CASH` (amount received, quick amounts, change due), `UPI` (QR from the restaurant's UPI ID), or a split of both. | O, W | In app | [BILL-02](../../features/billing/02-take-payment.md) |
| FR-BILL-05 | Payment confirmation: success dialog (`Done` / `Next Order`). The table or room is freed. | O, W | In app (BILL-D2 fixed) | BILL-02-T01, T02 |
| FR-BILL-06 | Payment safety: no second payment on a retry (same key); after no reply, re-read the bill. Show `Already paid`, `Bill not up to date`, and the saved-amount mismatch message. | O, W | App side in app; server *To fix* BILL-D3 | [BILL ui-ux](../../features/billing/ui-ux.md), FE-05-D06 |
| FR-BILL-07 | Receipt: print to the saved printer or share as PDF, with the bill number. | O, W | In app | [PRN-03](../../features/printer/03-print-bill-or-kot.md) |
| FR-BILL-08 | Customer display (terminals that have one): amount due, change, blank on close. | O, W | In app | BILL-02-T03 |
| FR-BILL-09 | Card or wallet payments, refunds, voids | — | Not in app (out of scope) | gap §4 |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Bill Breakdown | Discount | Percent or ₹; capped at the subtotal; only when discount is on | `Discount Applied!` · `−₹<amount>` | Stored as sent (BILL-D1) | [BILL ui-ux](../../features/billing/ui-ux.md) |
| Bill Payment | Amount, legs | Pre-filled with the amount owed; split legs must cover the total; saved-amount check | `The bill was saved at ₹<x>, not ₹<y>. Check the amount and confirm again.` | Any text as type; totals as sent (BILL-D1) | BILL-02 |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| Bill Breakdown / Payment — generate | `POST /api/orders/generateBill/{orderId}` (+ key) | T | Continue to payment, or `Collect Payment` | owner, waiter | [BILL](../../features/billing/api-contract.md) |
| Bill Payment — saved bill | `POST /api/payments/bill/{orderId}` | T | Open, re-check after no reply | owner, waiter | BILL |
| Bill Payment — pay | `POST /api/payments/create2` (+ key) | T | Confirm payment | owner, waiter | BILL |

## 7. Waiting on the server

| App feature | Needs from the server | Decision | State on 2026-12-02 |
|---|---|---|---|
| No duplicate KOT / payment on retry | Honour `Idempotency-Key` | ORD-D4, BILL-D3 | Not fixed |
| Trusted prices and totals | Price items from `menu_items`; recompute totals | ORD-D1, BILL-D1 | Not fixed |

## 8. Open questions

None specific to these screens.
