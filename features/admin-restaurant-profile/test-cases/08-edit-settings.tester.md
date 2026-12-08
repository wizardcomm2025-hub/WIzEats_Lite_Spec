# 08 — Edit settings — tester cases

Use case: [08-edit-settings.md](../08-edit-settings.md). Screen text: [ui-ux.md §11](../ui-ux.md#11-settings-tab). Fixtures: [README.md](./README.md#fixtures).

Signed in as ADM-1, REST-A's profile → `Settings`. REST-A has GST `19AACCR4189A1ZE`, FSSAI `10012031000436`, tax 5 %, invoice prefix `INV`.

| ID | Covers | Steps | Expected |
|---|---|---|---|
| ARP-08-T01 | AC1 | Change the address; `Save details`; reload. | The new address; GST and FSSAI unchanged; the header shows the new address at once. |
| ARP-08-T02 | AC2 | Turn `Enable Delivery` on; `Save configuration`. Then check the app's Home as OWN-A after a refresh. | Saved; the header gains a `Delivery` chip; the app offers Delivery; tax 5 % and prefix `INV` unchanged (check in the app's settings, RST). |
| ARP-08-T03 | AC3 | GST `19AACCR4189A1Z`; `Save compliance`. | `The restaurant gst id field must be 15 characters.` under the field; the header still shows the old GST. |
| ARP-08-T04 | AC4 | FSSAI `1001203100043A`; `Save compliance`. | `The restaurant fssai id field must be 14 digits.`; nothing saved. |
| ARP-08-T05 | AC5 | Valid GST `27AAACR5055K1ZB`; `Save compliance`. | A green toast (text Blocked: ARP-Q12); the header shows the new GST without a reload. |
| ARP-08-T06 | AC6 | Turn `Enable Restaurant` off; `Cancel`. | Dialog `Turn off <REST-A name>?` / `<REST-A name> will stop taking orders until it is turned back on. Past orders and reports stay.` with `Cancel` and `Turn off`; after `Cancel` the switch is on. |
| ARP-08-T07 | AC7 | Turn it off; `Turn off`; `Save configuration`; reload. | The switch stays off after the reload. |
| ARP-08-T08 | AC8, AC9 | Read the Configuration card and the page. | `Product` / `Read-only. Set when the restaurant is onboarded.` with `WhizEats Lite`, no control; no date chips or Download on Settings. |
