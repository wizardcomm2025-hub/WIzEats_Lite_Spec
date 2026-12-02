# 14 — User Management (staff): tester UI test cases

**Screens:** User Management, Add Staff sheet, activate / deactivate dialogs. · **Spec:** [14-User-Management](../../Frontend-Specifications/14-User-Management/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **26 cases**

> Copied from `features/*/test-cases/` at spec commit `71a27a7` (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## STAFF-01 — See the staff list

Use case: [01-see-staff-list.md](../../features/staff/01-see-staff-list.md) · Source of these rows: [01-see-staff-list.tester.md](../../features/staff/test-cases/01-see-staff-list.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-see-staff-list.md](../../features/staff/01-see-staff-list.md). Screen text: [ui-ux.md §1](../../features/staff/ui-ux.md#1-user-management-screen). Fixtures: [README.md](../../features/staff/test-cases/README.md#fixtures).
> "Open User Management" means: on a phone, menu → `Account` → `User Management`; on a tablet, Setup (owner) or the rail's users button (waiter / chef).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| STAFF-01-T01 | STAFF-01 | User Management (staff) | AC1 | Signed in as OWN-A on DEVICE-TAB | Fixtures in the shared setup | Open User Management. | Header `USER MANAGEMENT` / `Rest A` / `Manage your staff members`. Card `Staff Members` lists WTR-A and CHF-A, each with name, phone, role chip (`Waiter` / `Chef`), switch on and `Active`. | High |
| STAFF-01-T02 | STAFF-01 | User Management (staff) | AC1 | T01 | Fixtures in the shared setup | Look for OWN-A in the list. | The owner is not listed. | High |
| STAFF-01-T03 | STAFF-01 | User Management (staff) | AC2 | Signed in as WTR-A on DEVICE-PHONE | Fixtures in the shared setup | Open User Management. | Card `Your Profile` with only WTR-A's row; no switch, no `Add Staff`, no limit line. | High |
| STAFF-01-T04 | STAFF-01 | User Management (staff) | AC2 | Signed in as CHF-A on DEVICE-TAB | Fixtures in the shared setup | Tap the users button in the rail. | `Your Profile` with only CHF-A's row. | High |
| STAFF-01-T05 | STAFF-01 | User Management (staff) | AC3 | T01 (one active waiter, one active chef) | Fixtures in the shared setup | Look at the card. | `Add Staff` is greyed and can't be tapped; line `You have 1 active chef and 1 active waiter. Disable one to add another.` | High |
| STAFF-01-T06 | STAFF-01 | User Management (staff) | AC4 | Signed in as OWN-S | Fixtures in the shared setup | Open User Management. | `No users added yet`; `Add Staff` active; line `You can have 1 active chef and 1 active waiter.` | High |
| STAFF-01-T07 | STAFF-01 | User Management (staff) | Alt: role changed | A developer sets WTR-A's role to `manager` in the database (the panel refuses it once STAFF-D6 is fixed) | `manager` | As OWN-A, reopen User Management. | Only CHF-A is listed; the `Waiter` slot is free (`Add Staff` active). | High |
| STAFF-01-T08 | STAFF-01 | User Management (staff) | Alt: inactive | Panel: set CHF-A to `Inactive` | `Inactive` | As OWN-A, reopen User Management. | CHF-A's row is faded, switch off, `Inactive`; `Add Staff` active. | Medium |

## STAFF-02 — Add a staff member

Use case: [02-add-staff.md](../../features/staff/02-add-staff.md) · Source of these rows: [02-add-staff.tester.md](../../features/staff/test-cases/02-add-staff.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-add-staff.md](../../features/staff/02-add-staff.md). Screen text: [ui-ux.md §2](../../features/staff/ui-ux.md#2-add-staff-sheet). Fixtures: [README.md](../../features/staff/test-cases/README.md#fixtures).
> Unless stated: signed in as OWN-S (no staff) with User Management open. Delete the users created after each case.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| STAFF-02-T01 | STAFF-02 | User Management (staff) | AC1 | As in the shared setup above | `Add Staff`, `Test Waiter`, `Waiter`, `Create Staff` | `Add Staff`; Name `Test Waiter`, Phone PH-NEW, Role `Waiter`; `Create Staff`. | Spinner; toast `Staff created successfully`; the sheet closes; the list shows `Test Waiter`, PH-NEW, `Waiter`, `Active`. | High |
| STAFF-02-T02 | STAFF-02 | User Management (staff) | AC2 (accepted risk STAFF-D4) | As in the shared setup above | `123456` | After T01, on DEV-2: Login with PH-NEW, PIN `123456`. | `Set a new PIN` screen; after setting one, the waiter Home. Signing in again needs the new PIN. | High |
| STAFF-02-T03 | STAFF-02 | User Management (staff) | AC3 | As in the shared setup above | `Add Staff` | After T01, tap `Add Staff`. | `Waiter` chip greyed with `Already added` and can't be picked; `Chef` can. | High |
| STAFF-02-T04 | STAFF-02 | User Management (staff) | AC4 | As in the shared setup above | Fixtures in the shared setup | After T01, add a chef the same way. | Toast; both listed; `Add Staff` greyed; line `You have 1 active chef and 1 active waiter. Disable one to add another.` | High |
| STAFF-02-T05 | STAFF-02 | User Management (staff) | AC5 | As in the shared setup above | `Create Staff`, `5123456789`, `98765` | Open the sheet; tap `Create Staff` with everything empty. Then Phone `5123456789`; then `98765`. | Empty: `Name is required`, `Phone number is required`, `Please select a role` in red. `5123456789` and `98765`: `Enter a valid 10-digit number starting with 6-9`. Nothing created. | High |
| STAFF-02-T06 | STAFF-02 | User Management (staff) | AC6 | As in the shared setup above<br>**Fails until STAFF-D3 is fixed** — expected result is the target | `Dup`, `Waiter`, `Create Staff` | Name `Dup`, Phone PH-USED, `Waiter`; `Create Staff`. | Toast `This phone number is already registered.` (today: `Failed to create staff member`); the sheet stays open with the values; no new row. | High |
| STAFF-02-T07 | STAFF-02 | User Management (staff) | Alt: spaces | As in the shared setup above | `Chef` | Name of three spaces, valid phone, `Chef`; create. | Toast `The name field is required.`; nothing created. | Medium |
| STAFF-02-T08 | STAFF-02 | User Management (staff) | Alt: no network | As in the shared setup above | Fixtures in the shared setup | Valid values; airplane mode on; create. | Toast `Failed to create staff`; values kept. | High |
| STAFF-02-T09 | STAFF-02 | User Management (staff) | Alt: double tap | As in the shared setup above | `Create Staff` | Slow network; tap `Create Staff` several times quickly. | One spinner; one toast; one new row. | High |
| STAFF-02-T10 | STAFF-02 | User Management (staff) | Alt: close | As in the shared setup above | Fixtures in the shared setup | Type a name and phone; close the sheet; open it again. | Fields empty, no role picked. | High |
| STAFF-02-T11 | STAFF-02 | User Management (staff) | AC2 (accepted risk STAFF-D4) | As in the shared setup above | `123456`, `111111` | Create a waiter with PH-NEW2. Before the waiter signs in, a second tester signs in on DEV-2 with PH-NEW2 and `123456` and sets PIN `111111`. Then the waiter tries `123456`. | The second tester gets in. The waiter's `123456` is refused (wrong PIN — AUTH 02). | High |
| STAFF-02-T12 | STAFF-02 | User Management (staff) | Encoding | As in the shared setup above | `রাহুল 🍳` | Name `রাহুল 🍳`; create. | Shown exactly in the list and in the panel. | Medium |

## STAFF-03 — Switch a staff member on or off

Use case: [03-switch-staff-on-off.md](../../features/staff/03-switch-staff-on-off.md) · Source of these rows: [03-switch-staff-on-off.tester.md](../../features/staff/test-cases/03-switch-staff-on-off.tester.md)

**Shared setup (copied from the source file):**

> Use case: [03-switch-staff-on-off.md](../../features/staff/03-switch-staff-on-off.md). Screen text: [ui-ux.md §1](../../features/staff/ui-ux.md#switch-confirmation). Fixtures: [README.md](../../features/staff/test-cases/README.md#fixtures).
> Unless stated: signed in as OWN-A with User Management open.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| STAFF-03-T01 | STAFF-03 | User Management (staff) | AC1 (STAFF-D1 fixed 2026-11-17) | As in the shared setup above | `Deactivate` | Tap WTR-A's switch. Read the dialog. Tap `Deactivate`. Reopen the screen. Then try to sign in as WTR-A on DEV-2. | Dialog `Deactivate staff member?` / `Are you sure you want to deactivate "<WTR-A name>"?` with a red `Deactivate`. After confirming: a spinner on the row, then the toast `Staff member "<WTR-A name>" deactivated`; the switch is off, `Inactive`, row faded. After reopening: still `Inactive`. WTR-A's sign-in is refused. | High |
| STAFF-03-T02 | STAFF-03 | User Management (staff) | AC6 (STAFF-D1 fixed) | As in the shared setup above | `Inactive`, `Activate` | Panel: set CHF-A `Inactive`. App: reopen the screen; tap CHF-A's switch; `Activate`. | Dialog `Activate staff member?` / `Are you sure you want to activate "<CHF-A name>"?`. Toast `Staff member "<CHF-A name>" activated`; CHF-A `Active`; CHF-A can sign in again. | High |
| STAFF-03-T03 | STAFF-03 | User Management (staff) | AC4 | As in the shared setup above | Fixtures in the shared setup | Tap WTR-A's switch; cancel the dialog. | Dialog closes; no spinner, no toast; nothing changes. | High |
| STAFF-03-T04 | STAFF-03 | User Management (staff) | Waiter view | As in the shared setup above | Fixtures in the shared setup | Signed in as WTR-A, open User Management. | No switch on the own row. | Medium |
| STAFF-03-T05 | STAFF-03 | User Management (staff) | AC2 | As in the shared setup above<br>**Fails until AUTH-D2 is fixed** — expected result is the target | `Deactivate` | WTR-A signed in on DEV-2. On DEV-1 OWN-A switches WTR-A off (switch + `Deactivate`). On DEV-2 open any screen that loads data (for example pull to refresh on Home); then try to sign in again. | DEV-2 returns to Login with `Your account is inactive.` in red; signing in again is refused. (Today: DEV-2 keeps working until logout; only the new sign-in is refused.) | High |
| STAFF-03-T06 | STAFF-03 | User Management (staff) | AC5 | As in the shared setup above<br>**Fails until STAFF-D5 is fixed** — expected result is the target | `Deactivate` | REST-A has CHF-A active and CHF-A2 inactive. Tap CHF-A2's switch. Then switch CHF-A off (`Deactivate`) and tap CHF-A2's switch again. | First tap: toast `You can have 1 active chef and 1 active waiter.`, no dialog, CHF-A2 stays `Inactive` (today: the dialog shows and CHF-A2 becomes active — two active chefs). After CHF-A is off: the `Activate` dialog, then `Staff member "<CHF-A2 name>" activated`. | High |
