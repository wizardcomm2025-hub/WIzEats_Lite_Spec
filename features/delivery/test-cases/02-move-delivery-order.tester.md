# 02 — Move a delivery order on — tester cases

Use case: [02-move-delivery-order.md](../02-move-delivery-order.md). Screen text: [ui-ux.md §2](../ui-ux.md#2-delivery-card-shown-since-2026-12-04--dlv-d1-fixed). Fixtures: [README.md](./README.md#fixtures).

WTR-A on the board with DLV-ORD shown (01-T03). All cases need a card on screen (shown since DLV-D1 was fixed, 2026-12-04).

| ID | Covers | Steps | Expected |
|---|---|---|---|
| DLV-02-T01 | AC1 | Tap `Accept`. | Spinner; other cards dimmed; toast `Order #… accepted`; the pill turns `Accepted` (blue); the button is now `Out For Delivery`. |
| DLV-02-T02 | AC3 | After T01 tap `Out For Delivery`. A developer checks WA-CATCH. | Toast `Order #… is out for delivery`; pill `Out for Delivery`; button `Complete Payment`. WA-CATCH shows the accepted and out-for-delivery texts sent to 9876543210. |
| DLV-02-T03 | AC4 — *Fails until DLV-D3 is fixed* | After T02 tap `Complete Payment`; pay the full amount in cash on Bill Payment; go back to the board. | Bill Payment opens for this order with its items and total; after paying, the success screen shows; the order is no longer on the board. A developer sees a bill and a payment for the order and the completed WhatsApp text. (Today: the KOT is set to Completed with no payment recorded.) |
