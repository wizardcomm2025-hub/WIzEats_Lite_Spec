# 06 — Browse order history — developer cases

Use case: [06-browse-order-history.md](../06-browse-order-history.md). Contract: [api-contract.md → Profile](../api-contract.md#profile), [Downloads](../api-contract.md#downloads). Fixtures: [README.md](./README.md#fixtures).

| ID | Category | Caller | Request / manipulation | Expected | Database after |
|---|---|---|---|---|---|
| ARP-06-D01 | — (happy path) | SESS | `GET …/<REST-A>/orders/history` with ORDERS-30P and ORDER-LIVE; `?page=2` | 200; page 1 has 25 paid orders, newest payment first; page 2 has 5; ORDER-LIVE on neither | unchanged |
| ARP-06-D02 | — | SESS | ORDER-DUP; `?range=30d&q=<shared number>`; `?q=<ORDER-PAID hex upper case with dashes>` | Both duplicates; ORDER-PAID alone | unchanged |
| ARP-06-D03 | — | SESS | `GET …/orders/<ORDER-DISC hex>` | 200 fragment; Gross sales, Discount, Taxable value, CGST, SGST, Rounding and Total equal `orders.subTotal`, `discountAmount`, `subTotal − discountAmount`, `taxAmount / 2` (each), `roundOff`, `grandTotal` (Blocked: ARP-Q2 for the CGST / SGST split rule) | unchanged |
| ARP-06-D04 | Auth; super-admin boundary | none; TOKEN-OWN-A | `GET …/orders/history` and `…/history/download` | 302 → `/` | no download row |
| ARP-06-D05 | Input validation | SESS | `?status=cancelled`; `?status=all`; `?status=xyz`; `?page=abc` | `cancelled` / `all`: Blocked: ARP-Q11. `xyz` → treated as `paid`; `abc` → page 1 | unchanged |
| ARP-06-D06 | Restaurant isolation | SESS | REST-B paid order today; REST-A history `?q=<its number>`; `GET …/<REST-A>/orders/<REST-B order hex>` | No row; detail Blocked: ARP-Q12 (proposed: 404, no data) | unchanged |
| ARP-06-D08 | Business rule (ARP-D13 fixed) | SESS; a paid order with `taxAmount` 5.01 (odd paise); open its order detail (also the Tax report and CSV for the range) | CGST `₹2.51` and SGST `₹2.51` — equal; never `₹2.51` and `₹2.50` |
| ARP-06-D07 | Injection; error hygiene | SESS | `?q=' OR 1=1 --`; `/history/download?q=' OR 1=1 --` | 200, no rows; a header-only CSV (Blocked: ARP-Q12 for an empty download); no SQL text | at most one download row |
| ARP-06-D09 | Business rule (ARP-D25) | SESS | 4 paid orders (Dine In cash, Dine In UPI, Takeaway split, Takeaway cash); History with `channel=DINE_IN`, `payment=cash`, `upi`, `split`, `channel=TAKEAWAY&payment=cash`, `channel=X&payment=Y`; then `/history/download?channel=TAKEAWAY&payment=cash` | Only the matching orders each time; both filters together narrow further; unknown values = all 4; the CSV has the Takeaway cash order only; no `No payment` choice | download row with filters |
