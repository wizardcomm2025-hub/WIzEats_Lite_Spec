# 02 — Move a delivery order on

## Summary

On a delivery card staff tap `Accept` or `Reject`, then `Out For Delivery`, then `Complete Payment`. Each tap sets the order's KOT stage, and accepting, sending out and completing message the customer on WhatsApp. Since 2026-12-04 the stage rules hold and the message reaches the customer (DLV-D2, DLV-D3). Since the same day's app fix, `Complete Payment` takes a real payment through Bill Payment (DLV-D3).

## Prerequisites

- **Backend:** `POST /api/orders/update-status/{kotId}` — [api-contract.md](./api-contract.md#post-apiordersupdate-statuskotid); BILL (payment, through Bill Payment)
- **Data:** `kots`, `orders`
- **Integration:** WhatsApp Cloud API (`WHATSAPP_API_URL`, `WHATSAPP_ACCESS_TOKEN`)

## Actors & preconditions

- **Actor:** owner or waiter. The API refuses chefs (since 2026-12-04, X-D1).
- **Preconditions:** a delivery card on screen.

## Main flow

1. `Pending` card: `Reject` (status 2) or `Accept` (1). `Accepted` card: `Out For Delivery` (4). `Out for Delivery` card: `Complete Payment`. One action at a time; the other cards are dimmed.
2. For Accept, Reject and Out For Delivery the app posts `{ "status": <n> }` to `/orders/update-status/<kotId>`. A card with no KOT ID shows the toast `Order #<orderId> has no KOT to update` instead.
3. The server finds the KOT on a delivery order of the restaurant, checks the role, the value and that the change is allowed, updates `status` and `updated_at`, sends the WhatsApp text for 1 / 4 to the order's customer phone, and answers 200 `KOT status updated successfully` with `{ kotId, status }`. The app shows `Order #<orderId> accepted` / `rejected` / `is out for delivery` and changes the card's stage. (Since 2026-12-04; before, nothing was updated and nothing sent — see the history in the README.)
4. **`Complete Payment`.** Opens the normal Bill Payment page for the order (BILL). When the bill is fully paid, the server sets the KOT to Completed (3) and sends the completed message. Closing the success dialog goes back to the board, which reloads on every visit, so the order leaves it. The cart is not touched. (DLV-D3, since 2026-12-04; before, the app posted status 3 and showed `Order #<orderId> payment completed`, with no payment or bill.)

## Alternative flows

- **Malformed ID** (`0`, `NaN`, 32 zeros, `1 OR 1=1`), another restaurant's or a non-delivery KOT. 404 `KOT not found` (since 2026-12-04; before, the ID was cast with `(int)` and matched no KOT or any restaurant's KOT, with SQL text in the reply).
- **A stage jump** (e.g. Pending → Out for Delivery, or back from Completed). 409 `Invalid status change` (since 2026-12-04).
- **Order without a customer phone.** The stage changes; no WhatsApp message (logged).
- **`status` missing or not an integer.** 422 `{ status: false, message: "Validation error", errors }`.
- **Failure in the app.** Red toast with the server's message or `Failed to update delivery status`; the card stays as it was.

## Acceptance criteria

1. *(DLV-D2)* Given DLV-ORD (Pending, REST-A), when `Accept` is tapped, then the toast `Order #… accepted` shows, the card is `Accepted`, and KOT status is 1.
2. *(DLV-D2)* Given a Pending delivery KOT, when status 4 is posted, then 409 `Invalid status change`.
3. *(DLV-D3)* Given DLV-ORD has `customerPhone` 9876543210, when it is accepted, then the WhatsApp request goes to 9876543210 with `Your order has been accepted.`
4. *(DLV-D3, fixed 2026-12-04)* Given an `Out for Delivery` card, when `Complete Payment` is tapped and the bill paid in full, then a payment and bill exist for the order and the card leaves the board.
5. *(DLV-D2)* Given a Dine In order's KOT or REST-B's delivery KOT, then 404 `KOT not found`.

## Platform notes

### POS API

`OrderController::updateOrderKOTStatus` (path string; refusals via `OrderRefusal`, anything else 500 `Something went wrong`) → `KotService::updateOrderKOTStatus` → `DeliveryNotifier` (the order's `customerPhone`; errors logged only). Since 2026-12-04.

### Data — MySQL

`kots.status`, `kots.updated_at`. Strict mode is on (`config/database.php`).

### POS app

`useDelivery.updateStatus`, `updateDeliveryStatusThunk`, `DeliveryOrderCard`. `useDelivery.handleCompletePayment` opens `BillPaymentScreen` with `origin: 'delivery'`; the board reloads on focus (`useFocusEffect`). The toast's `<orderId>` is the order's 32-char hex ID today.

### Super-admin panel

None.

### Integrations

WhatsApp Cloud API — a text message to the order's customer (DLV-D3, since 2026-12-04; before, to a fixed number).

## Configuration

`WHATSAPP_API_URL`, `WHATSAPP_ACCESS_TOKEN` in `.env`.

## Out of scope

- The Bill Payment page itself — BILL.

## Open questions

- None open. Related decisions: DLV-D2 (fixed), DLV-D3 (fixed).
