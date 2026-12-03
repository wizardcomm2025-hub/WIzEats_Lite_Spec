# 03 — Switch a staff member on or off

## Summary

The owner taps a staff member's Active/Inactive switch and confirms. The app sends the change, and the server saves the new status (working since 2026-11-17 — STAFF-D1 fixed). A switched-off user is refused at their next sign-in and, since 2026-12-02, on every call of their existing tokens (AUTH-D2 / X-D2), and their device then signs out to Login. Since 2026-12-02 the endpoint is owner-only and limited to the caller's own waiters and chefs (STAFF-D2), and the server refuses a switch-on that would give a second active chef or waiter (STAFF-D5), and since 2026-12-03 the app's switch shows that limit as a toast before sending anything.

## Prerequisites

- **Backend:** `POST /api/staff/update` — [api-contract.md](./api-contract.md#post-apistaffupdate)
- **Data:** `users.name`, `users.status` — [data-model.md](./data-model.md)
- **Depends on:** [01](./01-see-staff-list.md); AUTH (what Inactive means at sign-in and, since 2026-12-02, on every call)

## Actors & preconditions

- **Actor:** the owner in the app. The API refuses any other role with 403 (STAFF-D2 / X-D1, since 2026-12-02).
- **Trigger:** taps the switch on a staff row.
- **Preconditions:** the staff list is shown (01).

## Main flow

1. The owner taps the switch on WTR-A.
2. A dialog asks `Deactivate staff member?` / `Are you sure you want to deactivate "<name>"?`, with buttons `Deactivate` and cancel. For an inactive member the dialog says `Activate staff member?` and `Activate`.
3. On confirm, the row shows a spinner. The app sends `{ userId, name, isActive }`.
4. The server checks the caller is the owner (403; STAFF-D2 / X-D1), finds the user — a waiter or chef of the caller's restaurant, else 404 — and, when switching on, checks that no other active member has the same role (422; STAFF-D5). Then it sets `name` and `status` (= `isActive`).
5. It answers 200 `Staff member updated successfully` with the updated user in `data` (no `pin`).
6. The app updates the row locally (switch and `Active` / `Inactive`, faded when inactive) and shows the toast `Staff member "<name>" deactivated` / `Staff member "<name>" activated`.
7. If the member is now inactive, their next sign-in is refused (AUTH 02), and since 2026-12-02 their next call with an existing token is refused with 403 `Your account is inactive.` and the app signs them out ([AUTH 06](../auth/06-resume-or-end-session.md)).

## Alternative flows

- **Activating when the role is full.** A direct API call gets 422 `You can have 1 active chef and 1 active waiter.` (since 2026-12-02, STAFF-D5). The app shows that text as a toast without a dialog and sends nothing (STAFF-D5, since 2026-12-03).
- **Unknown user ID** (valid hex). 404 `Staff member not found`.
- **Another restaurant's user, an owner, or the caller themselves.** 404 `Staff member not found`, nothing changes (since 2026-12-02, STAFF-D2).
- **Caller is a waiter or chef (API).** 403 `You do not have permission to perform this action` (since 2026-12-02, X-D1).
- **ID not 32-character hex.** 404 `Staff member not found` (since 2026-12-02, X-D4; before, 500 `Failed to update staff member`).
- **`name` or `isActive` missing.** 422 `The name field is required.` / `The is active field is required.`
- **Server refuses.** The spinner goes away, the switch stays where it was, and the toast shows the server's message.
- **Double tap in the app.** Only one request: a second change for the same person is skipped while the first is in flight, and other rows' switches are disabled.
- **Cancel in the dialog.** Nothing is sent.

## Acceptance criteria

1. Given OWN-A taps WTR-A's switch and confirms, then the toast `Staff member "<WTR-A name>" deactivated` shows, the row shows `Inactive` (faded), and after reopening the screen WTR-A is still `Inactive`.
2. Given WTR-A is switched off, then WTR-A's next sign-in is refused. An existing token gets 403 `Your account is inactive.` (since 2026-12-02), and the device then shows Login with that message (AUTH-D2).
3. Given the API is called with OWN-B's user ID (another restaurant), OWN-A's own ID, or by WTR-A, then nothing changes (404 / 404 / 403) (STAFF-D2).
4. Given cancel in the dialog, then nothing is sent.
5. Given CHF-A is active and CHF-A2 is inactive, when the owner taps CHF-A2's switch, then the toast `You can have 1 active chef and 1 active waiter.` shows and CHF-A2 stays `Inactive`. (The server already refuses it with that message.)
6. Given WTR-A inactive and no other active waiter, when the owner activates WTR-A, then the toast `Staff member "<name>" activated` shows and WTR-A can sign in again.

## Platform notes

### POS API

- `StaffController::update` → `StaffService::update`.
- Rules: `userId` required string; `name` required string max 255; `isActive` required boolean (renamed from `status` 2026-11-17).
- Owner-only (`role:owner`), scoped to the caller's own waiters / chefs, with the limit check in a transaction that locks the restaurant row (since 2026-12-02; STAFF-D2, STAFF-D5).

### Data — MySQL

Updates `users.name`, `users.status` and `updated_at` for the given ID.

### POS app

- The `useStatusToggle` dialog; `UpdateStaffProfile` thunk with the payload `{ userId, name, isActive }`.
- The thunk's `condition` skips a repeat for the same person.
- On the switched-off user's device, the axios interceptor signs out on 403 `Your account is inactive.` and Login shows that message (AUTH-D2, since 2026-12-02; [AUTH 06](../auth/06-resume-or-end-session.md)).
- On success the slice applies the change locally, without refetching.
- Since 2026-12-03 (STAFF-D5) the switch checks the limit first: `activationBlocked(staff, takenRoles)` in `staffLimits.ts` — an inactive member whose role is already full — shows the toast `You can have 1 active chef and 1 active waiter.` (`STAFF_LIMIT_MESSAGE`) and opens no dialog. Switching off is never blocked. The server refuses it too since 2026-12-02.

### Super-admin panel

The panel's own status switch does nothing. Its edit dialog can change the status ([04](./04-edit-users-in-panel.md)); the panel is not held to the staff limit.

### Integrations

None.

## Configuration

None.

## Out of scope

- Signing a user out remotely — not offered; X-D2 refuses their next call instead (since 2026-12-02).

## Open questions

- None open. Related decisions: STAFF-D1 (fixed), STAFF-D2 (fixed), STAFF-D5 (fixed: server 2026-12-02, app 2026-12-03), AUTH-D2.
