# 08 — Edit settings

## Summary

On the Settings tab, a super admin edits a restaurant's details, compliance numbers and configuration in three cards, each with its own Save. GST and FSSAI are checked for length before saving. Turning `Enable Restaurant` off asks for confirmation first. A save updates the profile header at once. The product line reads `WhizEats Lite` and can't be changed.

## Prerequisites

- **Backend:** `GET /admin/restaurants/{id}/settings`, and `POST /admin/restaurant/settings` (ARP-D24; the older `/admin/restaurant/update` and `/config/update` stay) ([api-contract.md → Saves](./api-contract.md#saves-unchanged-routes-changed-rules); base behaviour in [RST api-contract](../restaurant-settings/api-contract.md)).
- **Data:** `restaurants`, `restaurant_configs`, and `order_channels` (Delivery and Room Service synced, RST-D5).
- **Depends on:** [RST-03](../restaurant-settings/03-edit-in-panel.md); [02](./02-open-restaurant-profile.md).

## Actors & preconditions

- **Actor:** a super admin.
- **Trigger:** the Settings tab, a field change, a Save button.
- **Preconditions:** signed in.

## Main flow

1. The tab shows four cards inside **one form** with **one `Save` button**, fixed at the bottom of the screen (ARP-D24, [ui-ux.md §11](./ui-ux.md#11-settings-tab)):
   - `Restaurant details`: name, contact, **email**, owner, address;
   - `Compliance`: GST and FSSAI;
   - `Configuration`: the eight switches (Enable Restaurant, Take Away, Delivery, Room Service, KOT, Group items in a KOT, Show KOT in bill, Discount) and the read-only Product, Restaurant code and QR lines;
   - `Billing and KOT`: Tax %, Service charge %, Invoice prefix and KOT display name.
2. `Save` is off until a field changes; the bar reads `No changes` or `Unsaved changes`. One click sends every field to `POST /admin/restaurant/settings`, which saves `restaurants` and `restaurant_configs` in **one transaction**. If any field is invalid, **nothing is saved** and the message shows under that field.
3. Email may be empty, or a valid address of at most 255 characters (the address of the owner's PIN reset and of the approval mail). GST and FSSAI may each be empty. A non-empty GST must be exactly 15 characters, and a non-empty FSSAI exactly 14 digits. Tax % and Service charge % are empty or 0 to 100 (empty is saved as not set).
4. Turning `Enable Restaurant` off opens `Turn off <name>?` at once. `Cancel` puts the switch back on. `Turn off` keeps it off, and the save happens with `Save` (it is not asked again).
5. A successful save shows a green toast and updates the header: name, owner, phone, address, GST, FSSAI and setup chips.
6. The Delivery, Room Service and Take Away switches also set their channels' `isActive`, as in RST-D5.
7. The old routes `POST /admin/restaurant/update` and `POST /admin/restaurant/config/update` stay for other callers.

## Alternative flows

- **GST of 14 or 16 characters.** 422 `The restaurant gst id field must be 15 characters.`, shown under the field. Nothing is saved.
- **FSSAI with a letter or 13 digits.** 422 `The restaurant fssai id field must be 14 digits.` Nothing is saved.
- **Name or owner empty.** 422 `The restaurant name field is required.` / `The restaurant owner name field is required.` (RST-03).
- **GST cleared.** Saved as empty, and the header shows `GST Not added` with the amber icon.
- **Enable Restaurant turned on.** No confirmation.
- **Fields not on the card sent directly (`isApproved`, `status`, `restaurantEmail`).** Ignored (RST-03).
- **Session expired.** 419. The page asks to reload (RST-03).
- **Concurrent saves of different cards.** Each changes only its own fields, so neither overwrites the other.
- **Toast text.** Blocked: ARP-Q12 (proposed `Saved`).
- **Take Away switch.** Not on the card. `restaurant_configs.enableTakeAway` is untouched (ARP-Q10).

## Acceptance criteria

1. Given REST-A with GST `19AACCR4189A1ZE`, when `Save` is clicked after changing the address, then the address changes and GST and FSSAI are unchanged.
2. Given REST-A with tax 5 % and prefix `INV`, when `Save` is clicked after turning Delivery on, then Delivery is on, the Delivery channel is active, and tax and prefix are unchanged.
3. Given GST `19AACCR4189A1Z` (14 characters), when `Save` is clicked, then `The restaurant gst id field must be 15 characters.` shows and nothing changes.
4. Given FSSAI `1001203100043A`, then `The restaurant fssai id field must be 14 digits.` shows and nothing changes.
5. Given valid GST and FSSAI, when saved, then the header shows the new values at once.
6. Given `Enable Restaurant` turned off, then the dialog `Turn off The Wooddy Pizza?` with its text shows. `Cancel` keeps it on, and nothing is saved.
7. Given `Turn off` confirmed and the card saved, then `enableRestaurant` = 0.
8. Given the Configuration card, then the Product line shows `WhizEats Lite` with no control.
9. Given the Settings tab, then there is no date filter and no Download.

## Platform notes

### POS API

Not touched. Web routes behind `auth:admin` and CSRF. The changed rules are in [api-contract.md → Saves](./api-contract.md#saves-unchanged-routes-changed-rules).

### Data — MySQL

Writes `restaurants` (details or compliance) and `restaurant_configs` (four switches), and syncs `order_channels.isActive` for Delivery and Room Service (RST-D5). Fields that are not sent are not written.

### POS app

The app reads these values as RST specifies (for example, Delivery appears on Home after a refresh).

### Super-admin panel

This replaces the Restaurant Settings page ([RST-03](../restaurant-settings/03-edit-in-panel.md)). Texts are in [ui-ux.md §11](./ui-ux.md#11-settings-tab).

### Integrations

Not touched.

## Configuration

The product line is fixed (ARP-D11).

## Out of scope

- Tax %, service charge %, invoice prefix and Take Away in the panel (ARP-Q10).
- Logo upload.

## Open questions

- ARP-Q6, ARP-Q10 and ARP-Q12. See the [README](./README.md#cross-cutting-open-questions).
