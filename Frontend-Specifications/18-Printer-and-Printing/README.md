# 18 — Printer settings & printing

**Screens:** Printer (Wi-Fi / Sunmi / USB), every Print button.

**Use cases:** PRN-01, PRN-02, PRN-03 · **Test cases:** [developer](../../Frontend-Test-Cases/18-Printer-and-Printing/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/18-Printer-and-Printing/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `PrinterSettingsScreen` | Drawer `Account` / `Operations` | Rail `Printer` | ✓ | ✓ | — | PRN |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [PRN-01](../../features/printer/01-find-and-save-printer.md) | Find and save a printer | O, W | Printer | Wi-Fi (IP or search), Sunmi or USB. | 15 | 0 |
| [PRN-02](../../features/printer/02-check-and-test-print.md) | Check the printer and test print | O, W | Printer | Status check and test page. | 13 | 0 |
| [PRN-03](../../features/printer/03-print-bill-or-kot.md) | Print a bill or KOT | O, W | KOT sheet / banner, payment success, History | Every print button, one routine. | 17 | 0 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-PRN-01 | Choose one printer per device: Wi-Fi (search the network, IP and port), Sunmi built-in, or USB (pick the device). Kept after sign-out. | O, W | In app | [PRN-01](../../features/printer/01-find-and-save-printer.md) |
| FR-PRN-02 | Check the printer's status and print a test page. | O, W | In app; *To fix* PRN-D1 / D2 / D4 | [PRN-02](../../features/printer/02-check-and-test-print.md) |
| FR-PRN-03 | Print KOTs and bills straight to the saved printer. With none saved, or on failure, open the Android print screen (iOS: share sheet). | O, W | In app | [PRN-03](../../features/printer/03-print-bill-or-kot.md) |
| FR-PRN-04 | Separate kitchen and counter printers; Bluetooth printers | — | Not in app (out of scope, PRN) | [PRN README](../../features/printer/README.md) |

## 4. Workflow

### W12. Printer set-up

Printer → choose the kind (Wi-Fi / Sunmi / USB) → Wi-Fi: `Search printers` or enter IP and port → `Save printer` → check the status → `Test print`. Spec: [PRN-01](../../features/printer/01-find-and-save-printer.md), [PRN-02](../../features/printer/02-check-and-test-print.md).

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| Printer — Wi-Fi | IP; Port | IP must be a valid IPv4 (field turns red; `Save printer` disabled). **Port not checked**: blank, 0 or text → 9100; > 65535 is saved | — | Device only | PRN-D2 |

## 6. API calls

| Call | Where | Contract |
|---|---|---|
| Printer on the local network (TCP 9100), Sunmi / USB native modules | Printing | [PRN api-contract](../../features/printer/api-contract.md) |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

None specific to these screens.
