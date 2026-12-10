# 07 — Bill Breakdown & Bill Payment

**Screens:** Bill Breakdown, Bill Payment, payment success dialog, customer display.

**Use cases:** BILL-01, BILL-02, BILL-03, FE-06, FE-07, FE-08 · **Test cases:** [developer](../../Frontend-Test-Cases/07-Bill-and-Payment/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/07-Bill-and-Payment/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7; FE-06, FE-07 and FE-08 against branch `dev_spec` (commit `fb3e6d2`, 2026-12-09).

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `BillBreakdownScreen` | Cart `View Bill` | In the order panel | ✓ | ✓ | — | BILL-01 |
| `BillPaymentScreen` | Bill Breakdown; `Collect Payment`; History bill button | In the order panel | ✓ | ✓ | — | BILL-02 |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [BILL-01](../../features/billing/01-generate-bill.md) | Generate the bill | O, W | Bill Breakdown, Bill Payment | Save the bill (with any discount) before payment. | 4 | 15 |
| [BILL-02](../../features/billing/02-take-payment.md) | Take payment | O, W | Bill Payment | Cash, UPI or split. Closes the order and frees the table. Pays a bill generated earlier as saved (target BILL-D4). | 7 | 19 |
| [BILL-03](../../features/billing/03-get-saved-bill.md) | Get a saved bill | O, W | Bill Payment, History | Read a saved bill (target: Bill Payment reads it for every billed order, BILL-D4). | 0 | 7 |
| [FE-06](#fe-06--show-gst-as-equal-sgst-and-cgst-on-the-bill) | Show GST as equal SGST and CGST on the bill | O, W | Bill Payment, printed bill | Two rows of the same amount, half the tax; an odd paisa rounds up in both. | 3 | 0 |
| [FE-07](#fe-07--take-cash-the-button-shows-the-cash-the-customer-gives) | Take cash: the button shows the cash the customer gives | O, W | Bill Payment | `Take ₹<cash received> by Cash`; the leg still settles only what is owed, the rest is change. | 2 | 0 |
| [FE-08](#fe-08--discount-on-bill-payment-opened-from-order-history-phone) | Discount on Bill Payment opened from Order History (phone) | O, W | Bill Payment | `Add a Discount` shows when the discount switch is on and the bill isn't saved. | 2 | 0 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-BILL-01 | Bill Breakdown: lines, subtotal, tax at the order's rate, discount entry (percent or ₹) when discount is on. Discount comes off the subtotal and is capped at it. Where Bill Payment opens without Bill Breakdown (tablet panel, takeaway `Collect Payment`, Order History → `Live`), the discount entry is on Bill Payment until the bill is saved (FE-08). | O, W | In app; the Order History path on a phone fixed in the app 2026-12-09 (FE-08, `dev_spec`, commit `fb3e6d2`) | [BILL-01](../../features/billing/01-generate-bill.md) |
| FR-BILL-02 | Bill arithmetic: taxable = subtotal − discount; tax = taxable × rate ÷ 100 to paise; grand total rounded to the rupee (.50 up); round-off shown. | O, W | In app; server stores the figures as sent *To fix* BILL-D1 | [Bill arithmetic](../../project-overview.md#ordering-and-billing-rules-from-the-code-and-the-feature-specs-2026-11-13) |
| FR-BILL-03 | Generate the bill: bill number per financial year; no further KOTs on that order. Once generated, Bill Payment on any path (cart, Order History → `Live`, another device; phone or tablet) shows the saved bill, offers no discount, and pays the saved total without generating again. | O, W | In app for the page where the bill was generated; reopening it *To fix* [BILL-D4](../../features/billing/README.md#decisions) (app, 2026-12-10): today paying fails with `Bill already generated for this order` and the discount is offered again; numbering lock *To fix* BILL-D3 | [BILL-01](../../features/billing/01-generate-bill.md) |
| FR-BILL-04 | Bill Payment: `CASH` (amount received, quick amounts, change due), `UPI` (QR from the restaurant's UPI ID), or a split of both. For cash, the button `Take ₹<amount> by Cash` shows the cash received (FE-07). | O, W | In app; the cash button label fixed in the app 2026-12-09 (FE-07, `dev_spec`, commit `fb3e6d2`) | [BILL-02](../../features/billing/02-take-payment.md) |
| FR-BILL-05 | Payment confirmation: success dialog (`Done` / `Next Order`). The table or room is freed. | O, W | In app (BILL-D2 fixed) | BILL-02-T01, T02 |
| FR-BILL-06 | Payment safety: no second payment on a retry (same key); after no reply, re-read the bill. Show `Already paid`, `Bill not up to date`, and the saved-amount mismatch message. | O, W | App side in app; server *To fix* BILL-D3 | [BILL ui-ux](../../features/billing/ui-ux.md), FE-05-D06 |
| FR-BILL-07 | Receipt: print to the saved printer or share as PDF, with the bill number. | O, W | In app | [PRN-03](../../features/printer/03-print-bill-or-kot.md) |
| FR-BILL-08 | Customer display (terminals that have one): amount due, change, blank on close. | O, W | In app | BILL-02-T03 |
| FR-BILL-09 | Card or wallet payments, refunds, voids | — | Not in app (out of scope) | gap §4 |
| FR-BILL-10 | GST on the receipt and the printed bill: `SGST <rate ÷ 2>%` and `CGST <rate ÷ 2>%`, both the same amount (half the tax to the paisa; an odd paisa rounds up in both, e.g. tax 24.51 → 12.26 and 12.26). Shown whenever the rate is above 0. | O, W | **New (FE-06)**. Fixed in the app 2026-12-09 (`dev_spec`, commit `fb3e6d2`); before, CGST took the odd paisa and the two differed | [FE-06](#fe-06--show-gst-as-equal-sgst-and-cgst-on-the-bill) |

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
| Pay a bill generated earlier | Nothing: `POST /api/payments/bill/{orderId}` already returns the saved bill. The fix is in the app | BILL-D4 | App *To fix* (2026-12-10) |
| Trusted prices and totals | Price items from `menu_items`; recompute totals | ORD-D1, BILL-D1 | Not fixed |

## 8. Open questions

- [FE-Q21](../../Frontend-Review/Open-Questions.md#fe-q21--sgst--cgst-can-be-1-paisa-more-than-the-tax-m) (FE-06)

---

## FE-06 — Show GST as equal SGST and CGST on the bill

### Summary

The bill shows the order's one tax amount as two rows, `SGST <rate ÷ 2>%` and `CGST <rate ÷ 2>%`, and both rows always show **the same amount**: half the tax, rounded to the paisa. When the tax has an odd paisa, the half is rounded **up** in both rows, so SGST + CGST can be 1 paisa more than the tax charged. Example at 5 %: tax ₹24.51 → `SGST 2.5%` 12.26 and `CGST 2.5%` 12.26.

**Status: Fixed in the app 2026-12-09** (`POS_APP` branch `dev_spec`, commit `fb3e6d2`). *Was* (since 2026-10-05, commit `7da94ec`): SGST was half the tax rounded and CGST was the tax minus SGST, so the two rows always added up to the tax but differed by 1 paisa when the tax had an odd paisa (e.g. SGST 12.26, CGST 12.25). *Now:* both rows show the same half. Also since 2026-12-09, the two rows show whenever the order has a tax rate above 0, even when the tax is 0.00 (a 100 % discount); before, they were hidden when the tax was 0.

### Prerequisites

- [BILL-01](../../features/billing/01-generate-bill.md) (the bill's tax amount and rate).

### Actors & preconditions

- **Actor:** owner or waiter.
- **Trigger:** Bill Payment opens (from Bill Breakdown, `Collect Payment` or the History bill button), or the bill is printed or shared.
- **Preconditions:** the order has a tax rate above 0 (Profile → Tax Rate, copied onto the order; see [FR-BILL-02](#3-functional-requirements)).

### Main flow

1. The app works out the tax as in FR-BILL-02 (taxable × rate ÷ 100, to the paisa). The grand total and round-off use this tax amount.
2. Bill Breakdown shows the tax as one row: `Tax (<rate>%)`.
3. The receipt on Bill Payment, and the printed or shared bill, show two rows after the discount row: `SGST <rate ÷ 2>%`, then `CGST <rate ÷ 2>%`.
4. Each row shows half the tax in paise, rounded half up: tax 25.00 → 12.50 and 12.50; tax 24.51 → 12.26 and 12.26.

### Alternative flows

- **Odd paisa.** SGST + CGST = tax + 0.01. The grand total and round-off don't change; they come from the tax amount, not from the two rows.
- **Tax 0.00 at a rate above 0** (100 % discount). Both rows show `0.00`.
- **No tax rate (0 %).** No SGST or CGST row.

### Acceptance criteria

1. Given a bill at 5 % with tax 24.51, when Bill Payment opens, then the receipt shows `SGST 2.5%` 12.26 and `CGST 2.5%` 12.26.
2. Given a bill at 5 % with tax 25.00, then the receipt shows `SGST 2.5%` 12.50 and `CGST 2.5%` 12.50.
3. On every bill, the SGST amount equals the CGST amount.
4. The grand total and round-off are the same as with one tax row (AC1: 514.71 → `Round off` +0.29, `Grand Total` 515.00).
5. The printed and shared bill show the same two rows and amounts as the receipt on screen.
6. Given a tax rate above 0 and a 100 % discount, then both rows show 0.00. Given a 0 % rate, then neither row shows.
7. Bill Breakdown still shows one `Tax (<rate>%)` row.

### Platform notes

#### POS API
Not touched. The bill stores one `taxPercent` and `taxAmount`; there are no CGST or SGST columns.

#### Data — MySQL
Not touched.

#### POS app
`splitGst` in `src/app/main/billPayment/billFormat.ts`: `half = round(round(tax × 100) ÷ 2) ÷ 100`, used for both rows (rounding to whole paise first stops a float error from rounding x.xx5 down). Used by `BillReceipt.tsx` (Bill Payment) and `buildBillHtml` in `src/app/main/cart/components/usePrintBill.ts` (printed and shared bill). Unit test: `__tests__/billFormat.test.ts`.

#### Super-admin panel
Not touched.

#### Integrations
The printer (PRN-03) prints the rows as built.

### Configuration
The tax rate in Profile (RST-02).

### Out of scope
Per-item tax rates; IGST; CGST and SGST stored on the bill.

### Open questions
- [FE-Q21](../../Frontend-Review/Open-Questions.md#fe-q21--sgst--cgst-can-be-1-paisa-more-than-the-tax-m): the two rows can add up to 1 paisa more than the tax, and the Tax Report splits it differently.

---

## FE-07 — Take cash: the button shows the cash the customer gives

### Summary

On Bill Payment, when the cashier takes a cash leg, the button `Take ₹<amount> by Cash` shows the amount typed in `Cash Received` (what the customer hands over), not the part of the bill it settles. Example: bill ₹525, the customer gives ₹600 → `Take ₹600.00 by Cash`; `Settled by Cash` ₹525.00 and `Return to Customer` ₹75.00 show above it.

**Status: Fixed in the app 2026-12-09** (`POS_APP` branch `dev_spec`, commit `fb3e6d2`). *Was:* the button always showed the settled amount, so with ₹600 received on a ₹525 bill it read `Take ₹525.00 by Cash`. *Now:* it reads `Take ₹600.00 by Cash`. What is recorded doesn't change: the leg settles ₹525.00 and keeps ₹600.00 as the cash received; the change is ₹75.00.

### Prerequisites

- [BILL-02](../../features/billing/02-take-payment.md) (payment legs, cash change).

### Actors & preconditions

- **Actor:** owner or waiter.
- **Trigger:** Bill Payment with `Cash` chosen as the method.
- **Preconditions:** the bill is saved and money is still owed.

### Main flow

1. The cashier picks `Cash`. `Cash Received` is pre-filled with the amount still owed, and quick-cash amounts show below it.
2. The cashier types, or taps, the cash the customer gives.
3. The panel shows `Settled by Cash` (the cash, capped at what is owed) and, when the cash is more than that, `Return to Customer` (the difference).
4. The button shows `Take ₹<cash received> by Cash`.
5. Tapping it adds the leg: it settles the capped amount and keeps the cash received for the change.

### Alternative flows

- **Cash equal to or less than the amount owed.** The button shows the same amount as `Settled by Cash` (e.g. ₹300 of ₹525 in a split: `Take ₹300.00 by Cash`, `Balance for UPI / Online` ₹225.00).
- **`Cash Received` cleared.** The button falls back to the settled amount: the amount owed when cash is the last method left (exact money), otherwise ₹0.00 and disabled.
- **Cash is the last method and the cash is short.** The button is disabled, and the panel says `Cash is the last method left, so it has to cover the full ₹<owed> balance.` (unchanged).
- **UPI.** Unchanged: the button shows the UPI amount, which can't be more than what is owed.

### Acceptance criteria

1. Given a ₹525 bill and `Cash`, when the cashier enters ₹600 in `Cash Received`, then the button reads `Take ₹600.00 by Cash`, `Settled by Cash` shows ₹525.00 and `Return to Customer` shows ₹75.00.
2. When the cashier taps a quick-cash amount, the button shows that amount.
3. When the cashier taps the button, the bill is settled (remaining ₹0.00) and `Return to Customer` ₹75.00 shows for the whole bill; the payment confirms as in BILL-02.
4. Given cash of ₹300 on a ₹525 bill with UPI still available, then the button reads `Take ₹300.00 by Cash` and `Balance for UPI / Online` shows ₹225.00.
5. Given `Cash Received` cleared and cash as the last method, then the button reads `Take ₹525.00 by Cash`.
6. The UPI button is unchanged.

### Platform notes

#### POS API
Not touched. The payment still sends the settled amount per leg (BILL-02).

#### Data — MySQL
Not touched.

#### POS app
Button label in `src/app/main/billPayment/components/PaymentSplitSection.tsx`: for cash with an entry above 0 it shows the typed amount (`entryValue`), otherwise the settled amount (`entryAmount`). The leg (`amount`, `cashReceived`) and the change come from `useBillPayment.ts` and are unchanged.

#### Super-admin panel
Not touched.

#### Integrations
None. The customer display still shows the change after the payment (FR-BILL-08).

### Configuration
None.

### Out of scope
Card and wallet payments (FR-BILL-09).

### Open questions
None.

---

## FE-08 — Discount on Bill Payment opened from Order History (phone)

### Summary

On a phone, Order History → `Live` → the bill button opens **Bill Payment** directly, with no Bill Breakdown step. When the restaurant's discount switch is on and the bill isn't saved yet, Bill Payment shows the discount row `Add a Discount` above the receipt, so staff can give a discount on this path too.

**Status: Fixed in the app 2026-12-09** (`POS_APP` branch `dev_spec`, commit `fb3e6d2`). *Was:* on a phone, this path opened Bill Payment without the discount row, even with the discount switch on, so no discount could be given (the tablet order panel already had it). *Now:* the phone shows the row as the tablet and the takeaway `Collect Payment` path do.

### Prerequisites

- [HIST-01](../../features/order-history/01-see-live-orders.md) (the Live tab and its bill button).
- [BILL-01](../../features/billing/01-generate-bill.md) (discount rules: off the subtotal, capped at it).

### Actors & preconditions

- **Actor:** owner or waiter.
- **Trigger:** Order History → `Live` → the bill button on a running order (phone).
- **Preconditions:** Profile → discount switch on; the order's bill is not saved yet.

### Main flow

1. Staff tap the bill button on a Live order. The row shows a spinner while the order loads, then Bill Payment opens.
2. Above the receipt, the row `Add a Discount` shows.
3. Staff tap it, pick `Percentage %` or `Amount ₹`, enter the discount and tap `Add Discount`.
4. `Discount Applied!` · `−₹<amount>` shows; the row reads `<discount> off` with `−₹<amount>`; the receipt shows the discount row, and the tax, round-off and grand total are worked out again (BILL-01).
5. Staff take payment as in BILL-02.

### Alternative flows

- **Discount switch off.** No discount row.
- **Bill already saved** (printed or shared, or saved earlier). No discount row; the saved discount is fixed. Today this holds only on the page where the bill was generated: opened again, the app doesn't see the saved bill and shows the row ([BILL-D4](../../features/billing/README.md#decisions), *To fix*).
- **Tablet.** Unchanged: the order panel already showed the discount row.
- **`Hide discount`.** Collapses the editor; an applied discount stays.

### Acceptance criteria

1. Given a phone, the discount switch on and an unsaved bill, when staff open Bill Payment from Order History → `Live`, then `Add a Discount` shows above the receipt.
2. Given a 10 % discount applied on ORDER-RUN (₹500, tax 5 %), then the receipt shows the discount −50.00, tax 22.50, round-off +0.50 and `Grand Total` 473.00, and `Discount Applied!` shows.
3. When the payment is confirmed, the saved bill and the payment carry the discount (grand total 473.00).
4. Given the discount switch off, then no discount row shows.
5. Given a saved bill, then no discount row shows.
6. The tablet path is unchanged.

### Platform notes

#### POS API
Not touched. The discount is sent with `generateBill` or the payment, as in BILL-01 and BILL-02.

#### Data — MySQL
Not touched.

#### POS app
`useOrderBilling.openBill` (`src/app/main/orderHistory/hooks/useOrderBilling.ts`) now navigates with `showDiscount: true`. `BillPaymentScreen` shows `PanelDiscountSection` when `showDiscount` (or the tablet panel) and the bill isn't saved; the section hides itself when the discount switch is off.

#### Super-admin panel
Not touched.

#### Integrations
None.

### Configuration
Profile → discount switch (RST-02).

### Out of scope
Changing the discount on a saved bill.

### Open questions
None.
