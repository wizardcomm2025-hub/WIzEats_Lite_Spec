# POS Lite frontend: end-to-end test cases

For QA testers, with a developer on hand for the steps marked *Developer*. Each case follows one real business flow across several modules, from the first screen to the last, using the POS app as owner, waiter and chef would.

These cases are **new** (written 2026-12-02); no feature spec has them. They add no new behaviour: every expected result comes from a feature or FE case, named in the **Source** column. If a step fails, the source case says exactly what should have happened. If a source case is tagged *Fails until … is fixed*, that step fails today for the same reason.

Record results as for the tester cases (see [README.md](./README.md#recording-results)): one Status per E2E case, plus the number of the first failing step.

## Shared setup

| Item | Value |
|---|---|
| Restaurant | REST-A, approved, `restaurantCode` `CODE-A`, Tax Rate 5 %, discount on, Takeaway / Delivery / Room Service switched on, UPI ID set. Fresh day (no orders yet). |
| Users | OWN-A (owner), WTR-A (waiter), CHF-A (chef), each with a changed PIN |
| Menu | Category `Starters` with `Paneer Tikka` ₹250 and `Chicken 65`; category `Drinks` with `Lime Soda` |
| Seating | Zone `Main Hall` with four tables (`Table 1` …); floor `Ground Floor` with rooms `101`, `102` |
| Devices | DEV-1 phone (waiter or owner), DEV-2 phone (chef), DEV-T tablet in landscape. A saved printer PRN-1 on DEV-1 and DEV-T (any kind: Wi-Fi, Sunmi or USB) |
| Fixture definitions | [features/auth/test-cases/README.md](../features/auth/test-cases/README.md#fixtures) and each feature's `test-cases/README.md` |

## Index

| ID | Flow | Roles | Modules | Priority |
|---|---|---|---|---|
| [E2E-01](#e2e-01--register-a-restaurant-and-sign-in-for-the-first-time) | Register a restaurant and sign in for the first time | Owner, super admin | ONB, AUTH, FE | Critical |
| [E2E-02](#e2e-02--owner-sets-up-the-restaurant) | Owner sets up the restaurant | Owner | FE, RST, TBL, ROOM, MENU, STAFF | Critical |
| [E2E-03](#e2e-03--dine-in-order-from-table-to-payment) | Dine-in order from table to payment | Waiter, chef | ORD, KITCH, WAIT, BILL, HIST | Critical |
| [E2E-04](#e2e-04--takeaway-with-printed-kot-and-bill-paid-by-upi) | Takeaway with printed KOT and bill, paid by UPI | Waiter | ORD, PRN, BILL | Critical |
| [E2E-05](#e2e-05--discount-tax-round-off-and-split-payment) | Discount, tax, round-off and split payment | Owner | BILL, HIST | Critical |
| [E2E-06](#e2e-06--room-service-order) | Room-service order | Owner, waiter | RST, ROOM, ORD, BILL | High |
| [E2E-07](#e2e-07--delivery-order-through-the-board) | Delivery order through the board | Waiter | ORD, DLV, BILL | High |
| [E2E-08](#e2e-08--tablet-order-at-the-counter) | Tablet order at the counter | Waiter | FE, ORD, PRN, BILL | High |
| [E2E-09](#e2e-09--owner-closes-the-day) | Owner closes the day | Owner | RPT, HIST | High |
| [E2E-10](#e2e-10--staff-member-joins-and-is-switched-off) | Staff member joins and is switched off | Owner, waiter | STAFF, AUTH | High |
| [E2E-11](#e2e-11--network-trouble-during-service) | Network trouble during service | Waiter | FE, ORD, BILL | Critical |
| [E2E-12](#e2e-12--app-update-during-service) | App update during service | Waiter | FE | High |
| [E2E-13](#e2e-13--shared-device-hand-over) | Shared device hand-over | Owner, waiter, chef | AUTH, FE | High |

---

## E2E-01 — Register a restaurant and sign in for the first time

| Field | Value |
|---|---|
| Use cases | ONB-01, ONB-02, ONB-03 (panel, by a developer), AUTH-01, AUTH-02, AUTH-04, FE-01, FE-03 |
| Preconditions | A phone number with no account. An e-mail inbox you can read. App up to date (FE-01-T01). |
| Test data | PROFILE-OK from [ONB fixtures](../features/onboarding/test-cases/README.md) |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Open the app. | Splash, then Login. No update screen. | FE-01-T01 |
| 2 | Enter the new phone number and continue; fill the restaurant form with PROFILE-OK; tap `Save & Continue`. | `Success!` / `Restaurant submitted for approval`, then the waiting screen naming your e-mail. | ONB-01-T01 |
| 3 | Sign in with the phone and the PIN from the e-mail. | `Verification in Progress`, `Check Approval Status`, `LOGOUT FROM SYSTEM`. No other screen can be reached. | ONB-02-T01 |
| 4 | Tap `Check Approval Status`. | `Checked just now — still under review.` | ONB-02-T02 |
| 5 | *Developer / super admin:* accept the restaurant in the panel. Then tap `Check Approval Status` again (or leave the app and return). | The app moves on without a new sign-in. | ONB-02 AC3 |
| 6 | The app asks for a new PIN. Enter the current PIN and a new one twice; tap `Change PIN`. | Home opens. | AUTH-04-T02 |
| 7 | Open the drawer. | The owner drawer as in FE-03-T02. | FE-03-T02 |

## E2E-02 — Owner sets up the restaurant

| Field | Value |
|---|---|
| Use cases | FE-04, RST-02, TBL-01, TBL-02, ROOM-01, ROOM-02, MENU-01, MENU-02, STAFF-02 |
| Preconditions | The owner from E2E-01, on Home, with nothing set up |
| Test data | Zone `Garden`; table `G1` capacity 4; floor `Ground Floor`; room `101`; category `Starters`; item `Paneer Tikka` ₹250; waiter `Test Waiter` |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Drawer → `Setup` → `How to Setup`. | The six-step guide. | FE-04-T01 |
| 2 | Drawer → `Account` → `Profile`. Enter a GSTIN, Tax Rate `5`, switch Room Service on; `Save Changes`. | Toast `Profile updated successfully`. The drawer now shows `Hospitality`. | RST-02-T01, FE-03-T03 |
| 3 | Enter an invalid GSTIN; Save. | Field red: `Enter a valid 15-character GSTIN, e.g. 22AAAAA0000A1Z5`; toast `Please fix the highlighted fields`. Restore a valid one. | [RST ui-ux](../features/restaurant-settings/ui-ux.md) |
| 4 | `Zone Management` → `+` → `Garden` → `Add Zone`. | `Garden` listed with `Tables: 0`. | TBL-01-T02 |
| 5 | `Table Management` → add `G1`, capacity `0`. Then capacity `4`. | `0`: `Capacity must be at least 1`. `4`: toast `Table created`. | [TBL ui-ux](../features/tables/ui-ux.md), TBL-02 |
| 6 | `Floor Management` → add `Ground Floor`; `Room Management` → add `101`, capacity 2. | Both listed; room `101` shows `Capacity: 2`. | ROOM-01, ROOM-02-T01 |
| 7 | `Category Management` → add `Starters`. `Item Management` → add `Paneer Tikka`, ₹250. | Toasts `Category added`, `Menu item added`; the item is listed under `Starters`. | MENU-01, MENU-02 |
| 8 | `User Management` → `Add Staff`: `Test Waiter`, a new phone, role `Waiter`; `Create Staff`. | Toast `Staff created successfully`; listed as `Waiter`, `Active`. | STAFF-02-T01 |
| 9 | Go Home; tap `DINE IN`. | `Garden` with `G1` available. | ORD-01-T02 |

## E2E-03 — Dine-in order from table to payment

| Field | Value |
|---|---|
| Use cases | ORD-01, ORD-02, ORD-03, KITCH-01, KITCH-02, WAIT-01, WAIT-02, BILL-01, BILL-02, HIST-01, HIST-02 |
| Preconditions | Shared setup. WTR-A on DEV-1, CHF-A on DEV-2. |
| Test data | `Paneer Tikka` × 2, `Chicken 65` × 1 |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | DEV-1: `DINE IN` → `Table 1` (occupy). | The table turns occupied; the menu opens. | ORD-01 |
| 2 | Add `Paneer Tikka` × 2 and `Chicken 65`; open the cart; untick `Chicken 65`; send the KOT. | Toast `KOT generated successfully! 1 held item still in the cart.`; `Chicken 65` stays. | ORD-02-T03 |
| 3 | DEV-2 (chef): KOT screen, `New`. | The KOT with `Paneer Tikka × 2`. | KITCH-01 |
| 4 | Chef: `Accept`, then `Mark Completed`, then `Mark Ready`. | The card moves New → Preparing → Completed → Ready. *Fails until KITCH-D1 is fixed.* | KITCH-02-T01, KITCH-02-T02 |
| 5 | DEV-1: drawer → `Ready Orders` → `Pickup` → `Delivered to Customer`. | The card moves to `Delivered` with a `DELIVERED` pill. *Fails until WAIT-D1 is fixed.* | WAIT-02-T01 |
| 6 | DEV-1: back to `Table 1`; the held `Chicken 65` is in the cart; send it. | Toast `Items added to KOT successfully!` (same order number). | ORD-03-T01 |
| 7 | Go back to the table grid. | `Table 1` shows `Ordered`. Tapping it opens this order. | ORD-02-T02 |
| 8 | In the cart tap `View Bill`; continue to Bill Payment. | Lines, subtotal, 5 % tax, total; bill number on the receipt. A further KOT is refused. | BILL-01-T02 |
| 9 | Pay in full by `CASH`, entering more than the total. | Change due shown; success dialog; `Done`. | BILL-02-T01 |
| 10 | Table grid. | `Table 1` is `Available`. | BILL-02-T02 |
| 11 | Drawer → `Order History` → `History`. | The order: `Paid`, channel, item count, grand total. Not in `Live`. | HIST-02-T02 |

## E2E-04 — Takeaway with printed KOT and bill, paid by UPI

| Field | Value |
|---|---|
| Use cases | ORD-02, PRN-01, PRN-03, BILL-01, BILL-02 |
| Preconditions | WTR-A on DEV-1 with PRN-1 saved and online |
| Test data | `Paneer Tikka` × 2 (₹500 + 5 % = ₹525) |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | `TAKEAWAY` → add `Paneer Tikka` × 2 → send the KOT. | Toast `KOT generated successfully!`; KOT card with order and KOT numbers. | ORD-02-T01 |
| 2 | On the KOT card tap `Print KOT`. | PRN-1 prints the KOT at full width and cuts it. No print screen, no alert. | PRN-03-T01 |
| 3 | Tap `Collect Payment`. | Bill Payment: subtotal `₹500.00`, tax `₹25.00`, total `₹525`, `CASH` / `UPI`. | BILL-01-T01 |
| 4 | Choose `UPI`. | A UPI QR built from the restaurant's UPI ID, for ₹525. | [BILL ui-ux](../features/billing/ui-ux.md) |
| 5 | Confirm the UPI payment; print the bill. | Success dialog with `Next Order`; PRN-1 prints the bill with its bill number. | BILL-02, PRN-03 |
| 6 | *Fault:* switch PRN-1 off and print the bill again from Order History. | The printer failure handling in PRN-03 (alert and the Android print screen). | PRN-03 |

## E2E-05 — Discount, tax, round-off and split payment

| Field | Value |
|---|---|
| Use cases | BILL-01, BILL-02, BILL-03, HIST-02 |
| Preconditions | OWN-A on DEV-1. Discount switched on in Profile. |
| Test data | `Paneer Tikka` × 2 on `Table 1`; 10 % discount; split ₹300 cash + rest UPI |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Dine In → `Table 1` → send a KOT with `Paneer Tikka` × 2 → `View Bill`. | Bill Breakdown with subtotal ₹500. | BILL-01-T02 |
| 2 | Apply a 10 % discount; continue. | `Discount Applied!` · `−₹50.00`. Bill Payment: discount `₹50.00`, tax `₹22.50`, round-off `₹0.50`, total `₹473`. | BILL-01-T04 |
| 3 | Check the arithmetic by hand. | 500 − 50 = 450 taxable; 450 × 5 % = 22.50; 472.50 rounds up to 473 (.50 rounds up); round-off +0.50. | [project-overview.md → Bill arithmetic](../project-overview.md#ordering-and-billing-rules-from-the-code-and-the-feature-specs-2026-11-13) |
| 4 | Add a `CASH` leg of ₹300 and a `UPI` leg for the rest; confirm. | Both legs listed; remaining ₹0; success dialog. *Developer:* two payments whose amounts add up to the total. | BILL-02-T04 |
| 5 | Drawer → `Analytics` → `Order History` → `History`. | The order shows grand total `₹473.00`, `Paid`. | HIST-02-T02 |

## E2E-06 — Room-service order

| Field | Value |
|---|---|
| Use cases | RST-02, ROOM-02, ORD-01, ORD-02, BILL-01, BILL-02 |
| Preconditions | Room Service on (E2E-02 step 2); floor `Ground Floor` with room `101` |
| Test data | `Chicken 65` |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Home → `ROOM SERVICE` → `101` → `Ready to Occupy` → add `Chicken 65` → send. | Toast `KOT generated successfully!`; `101` shows `Ordered`. | ORD-02-T10 |
| 2 | Open `101` again → `View Bill` → pay by cash. | Payment success; `101` free again. | BILL-01, BILL-02 |
| 3 | Owner: Profile → switch Room Service off; Home. | No `ROOM SERVICE` tile (tiles follow the switches, RST-D1 fixed) and no `Hospitality` section in the drawer. | [ORD ui-ux §1](../features/orders/ui-ux.md), FE-03-T03 |

## E2E-07 — Delivery order through the board

| Field | Value |
|---|---|
| Use cases | DLV-01, DLV-02, BILL-02 (the order itself comes from PUB) |
| Preconditions | Delivery on. WTR-A on DEV-1. The app **can't start** a delivery order (DLV-D4, accepted): the board only handles orders placed online. |
| Test data | *Developer:* a delivery order for customer `Ravi`, `9876543210`, with `Lime Soda`, placed through `POST /api/public/order` on REST-A's `DELIVERY` channel ([PUB-02](../features/public-order/02-place-public-order.md)) |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Home → `DELIVERY` before the order is placed. | `Delivery Orders`, `No Delivery Orders` · `No delivery orders in this section. Pull down to refresh.` | DLV-01-T01 |
| 2 | *Developer:* place the delivery order. Pull down on the board. | The order shows as a `Pending` card. *Fails until DLV-D1 is fixed* (today the board stays empty). | [DLV-01](../features/delivery/01-open-delivery-board.md) |
| 3 | On the board tap `Accept`, then `Out For Delivery`. | Toasts `Order #… accepted`, `Order #… is out for delivery`; button `Complete Payment`. *Fails until DLV-D2 / DLV-D3 are fixed.* | DLV-02-T01, DLV-02-T02 |
| 4 | Tap `Complete Payment`; pay by cash. | Bill Payment opens for the order; after full payment the order leaves the board. *Fails until DLV-D3 is fixed* (today: toast `Order #<orderId> payment completed` and no payment is recorded). | [DLV-02](../features/delivery/02-move-delivery-order.md), BILL-02 |

## E2E-08 — Tablet order at the counter

| Field | Value |
|---|---|
| Use cases | FE-03, ORD-01, ORD-02, PRN-03, BILL-01, BILL-02 |
| Preconditions | WTR-A on DEV-T (landscape) with PRN-1 saved |
| Test data | `Paneer Tikka` |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Look at the rail. | The waiter rail: `Home`, `Tables`, `Menu`, `Orders`, `Dashboard`, `Ready`; bottom `Printer`, `Users`, `Logout`. | FE-03-T07 |
| 2 | `Tables` → a table → add `Paneer Tikka`. | The order panel stays on the right beside the menu. | FE-03-T09 |
| 3 | Send the KOT; tap `Print` on the KOT banner. | PRN-1 prints the KOT. | PRN-03-T02 |
| 4 | `View Bill` → pay by cash. | Bill Breakdown and Bill Payment open inside the panel; success. | FE-03-T09, BILL-02 |
| 5 | Rotate to portrait. | Phone layout (drawer); rotate back for the rail. | FE-03-T10 |

## E2E-09 — Owner closes the day

| Field | Value |
|---|---|
| Use cases | RPT-01, RPT-02, RPT-03, HIST-01, HIST-02, HIST-03 |
| Preconditions | E2E-03 to E2E-05 run today. One more Takeaway KOT sent and **not** paid. OWN-A signed in. |
| Test data | — |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Drawer → `Analytics` → `Dashboard` (`Today`). | Revenue and order counts include only paid orders (RPT rules); channel and top-selling sections fill in. | RPT-01-T01 (rules) |
| 2 | Tap `Yesterday`, then `Today`. | `Loading analytics data...`; yesterday's figures; today's again. | RPT-01-T02 |
| 3 | `Export Report (CSV)`. | Toast `Files saved to Downloads folder`; the CSV lists the items and totals. | RPT-03-T01 |
| 4 | Order History → `Live`. | The unpaid Takeaway is listed with a bill button. | HIST-01, BILL-01-T03 |
| 5 | `History`: search by the last digits of a paid order's number; then `₹525`. | Matching orders listed. | HIST-03-T01 |

## E2E-10 — Staff member joins and is switched off

| Field | Value |
|---|---|
| Use cases | STAFF-02, STAFF-03, AUTH-02, AUTH-04, AUTH-06 |
| Preconditions | OWN-A on DEV-1; DEV-2 free |
| Test data | `Test Waiter`, a new phone number |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | OWN-A adds `Test Waiter` as `Waiter`. | Toast `Staff created successfully`. | STAFF-02-T01 |
| 2 | DEV-2: sign in with the new phone and PIN `123456`. | `Set a new PIN`; after setting one, the waiter Home. | STAFF-02-T02 |
| 3 | OWN-A: switch `Test Waiter` off → `Deactivate`. | Dialog `Deactivate staff member?`; the row shows inactive. | STAFF-03-T01 |
| 4 | DEV-2: pull to refresh on any list. | Login phone step, red text `Your account is inactive.` *Fails until AUTH-D2 is fixed* (today: keeps working). | AUTH-06 AC5 |
| 5 | DEV-2: try to sign in again. | Refused with the inactive message. | STAFF-03-T01 |

## E2E-11 — Network trouble during service

| Field | Value |
|---|---|
| Use cases | FE-02, FE-05, ORD-02, BILL-02, FE-01 |
| Preconditions | WTR-A on DEV-1, Takeaway cart with `Paneer Tikka` |
| Test data | — |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Turn Wi-Fi and data off. | Banner `No Internet Connection` / `Check your network and try again`. | FE-02-T01 |
| 2 | Send the KOT. | The no-reply message; the items stay in the cart. | FE-02-T06, ORD-02-T08 |
| 3 | Turn the network on. | `Back Online`, then the banner hides. | FE-02-T02 |
| 4 | Send the same KOT again, unchanged. | One KOT in the kitchen. *Fails until ORD-D4 is fixed* (today two may arrive). | FE-05-T04 |
| 5 | Take payment; *developer* drops the reply. | `No reply from the server. The payment may already be recorded — the bill is being re-checked.`; the bill is re-read. | FE-05-T05 |
| 6 | Close the app fully. Turn the network off. Reopen. | Today: `Unable to connect` blocks the app (FE-Q1). AUTH-06 expects the signed-in screen. | FE-01-T04 |

## E2E-12 — App update during service

| Field | Value |
|---|---|
| Use cases | FE-01 |
| Preconditions | WTR-A signed in on DEV-1, an open cart |
| Test data | Server latest version `9.9.9`, then back to the installed version |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | *Developer:* set the latest version to `9.9.9`. Leave the app and return. | `Update Required` replaces the app. | FE-01-T06 |
| 2 | Tap `Update Now`. | The Play Store opens on WhizEats Lite. | FE-01-T03 |
| 3 | *Developer:* set the latest version back to the installed one. Reopen the app. | The app opens still signed in (no PIN). | FE-01-T06 |

## E2E-13 — Shared device hand-over

| Field | Value |
|---|---|
| Use cases | AUTH-05, AUTH-02, FE-03 |
| Preconditions | DEV-1 phone, OWN-A signed in |
| Test data | WTR-A, CHF-A |

| Step | Action | Expected result | Source |
|---|---|---|---|
| 1 | Drawer → Logout → `Logout` in the dialog. | Login screen. | AUTH-05-T01 |
| 2 | Sign in as WTR-A; open the drawer. | Waiter drawer only; nothing from the owner session. | FE-03-T11 |
| 3 | Log out; sign in as CHF-A. | The KOT screen; chef drawer only. | FE-03-T01, FE-03-T05 |
| 4 | Printer settings after the hand-overs. | The saved printer is still there (it belongs to the device). | [PRN README](../features/printer/README.md) (PRN-D3) |
