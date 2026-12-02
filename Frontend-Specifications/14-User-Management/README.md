# 14 — User Management (staff)

**Screens:** User Management, Add Staff sheet, activate / deactivate dialogs.

**Use cases:** STAFF-01, STAFF-02, STAFF-03 · **Test cases:** [developer](../../Frontend-Test-Cases/14-User-Management/Developer-Test-Cases.md) · [tester](../../Frontend-Test-Cases/14-User-Management/Tester-UI-Test-Cases.md)

> One folder per app screen feature (split 2026-12-02); its test cases are in the folder of the same name under `Frontend-Test-Cases/`. Exact screen texts, the API contract and the decisions stay in the linked `features/` specs, which win if this file disagrees. Status values and role letters are explained in [README.md](../README.md#status-values). Verified against `POS_APP` branch `kot`, v1.0.7.

## 1. Screens and who reaches them

| Screen (`ScreenName`) | Phone entry | Tablet entry | Owner | Waiter | Chef | Spec |
|---|---|---|---|---|---|---|
| `UserManagementScreen` | Drawer `Account` / `Operations` | `Setup` list (owner) / Rail `Users` | ✓ all | ✓ own | ✓ own | STAFF |

## 2. Use cases

| Use Case ID | Use case | App role | Screen | What happens | T | D |
|---|---|---|---|---|---|---|
| [STAFF-01](../../features/staff/01-see-staff-list.md) | See the staff list | O (staff: own row) | User Management | Waiters and chefs with phone, role and state. | 8 | 12 |
| [STAFF-02](../../features/staff/02-add-staff.md) | Add a staff member | O | User Management — Add Staff | Name, phone, role; one active waiter and one active chef. | 12 | 16 |
| [STAFF-03](../../features/staff/03-switch-staff-on-off.md) | Switch a staff member on or off | O | User Management | Switch with confirmation. | 6 | 17 |

## 3. Functional requirements

| ID | Requirement | Roles | Status | Spec |
|---|---|---|---|---|
| FR-AUTH-11 | User Management: the owner sees all staff and adds a waiter or chef (one active of each). Waiter and chef see their own row. | O (W, C own row) | In app; server role checks *To fix* STAFF-D2 / D3 | [STAFF-01](../../features/staff/01-see-staff-list.md), [STAFF-02](../../features/staff/02-add-staff.md) |
| FR-AUTH-12 | Owner switches a staff member off or on, with confirmation. | O | In app; since 2026-12-02 a switched-off user is signed out at their next call (AUTH-D2 fixed) | [STAFF-03](../../features/staff/03-switch-staff-on-off.md) |

## 4. Workflow

No separate workflow: see the use cases.

## 5. Field validation

| Form (screen) | Field | Rule in the app | Message in the app | Server rule | Spec |
|---|---|---|---|---|---|
| User Management — Add Staff | Name; Phone; Role | Name required; phone `^[6-9][0-9]{9}$`; role required and not already held by an active staff member | `Name is required` · `Phone number is required` · `Enter a valid 10-digit number starting with 6-9` · `Please select a role` · `There is already an active <role>` | Any role string accepted today (X-D1 / STAFF-D3) | [STAFF ui-ux](../../features/staff/ui-ux.md) |

## 6. API calls

| Screen | Endpoint | Auth | When | Roles (target) | Contract |
|---|---|---|---|---|---|
| User Management | `POST /api/staff/getStaffDetails`, `POST /api/staff/create`, `POST /api/staff/update` | T | Open; `Create Staff`; switch | read: all (own row for staff); write: owner | [STAFF](../../features/staff/api-contract.md) |

## 7. Waiting on the server

No open server dependency specific to these screens (shared ones: [04 App shell](../04-App-Shell-Navigation-and-Errors/README.md#7-waiting-on-the-server)).

## 8. Open questions

- [FE-Q12](../../Frontend-Review/Open-Questions.md#fe-q12--unknown-role-m)
