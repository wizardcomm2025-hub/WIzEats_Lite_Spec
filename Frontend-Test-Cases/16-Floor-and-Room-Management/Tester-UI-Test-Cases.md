# 16 — Floor & Room Management: tester UI test cases

**Screens:** Floor Management, Room Management. · **Spec:** [16-Floor-and-Room-Management](../../Frontend-Specifications/16-Floor-and-Room-Management/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **17 cases**

> Copied from `features/*/test-cases/` at spec commit `4188505`, re-synced 2026-12-02 for the AUTH-D2 app fix (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## ROOM-01 — Manage floors

Use case: [01-manage-floors.md](../../features/rooms/01-manage-floors.md) · Source of these rows: [01-manage-floors.tester.md](../../features/rooms/test-cases/01-manage-floors.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-manage-floors.md](../../features/rooms/01-manage-floors.md). Screen text: [ui-ux.md §1](../../features/rooms/ui-ux.md#1-floor-management). Fixtures: [README.md](../../features/rooms/test-cases/README.md#fixtures).
> Signed in as OWN-A. Unless stated, RS-ON is set and Floor Management is open (menu → `Floor Management`).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ROOM-01-T01 | ROOM-01 | Floor & Room Management | AC1 | As in the shared setup above | Fixtures in the shared setup | Panel: switch Room Service off; app refresh; open the menu. Then switch it on; refresh; open the menu. | Off: no `Floor Management` / `Room Management`. On: both shown. | High |
| ROOM-01-T02 | ROOM-01 | Floor & Room Management | AC2 | As in the shared setup above | Fixtures in the shared setup | No floors exist; open Floor Management. | `FLOOR MANAGEMENT` / `Rest A` / `Manage hotel floors`; `No Floors Found` / `Start by adding your first floor to organize your restaurant layout.` | High |
| ROOM-01-T03 | ROOM-01 | Floor & Room Management | AC3 | As in the shared setup above | `＋`, `Upper Floor`, `Add Floor` | `＋`; `Upper Floor`; `Add Floor`. | Sheet closes; `Upper Floor` first, `Rooms: 0`. | High |
| ROOM-01-T04 | ROOM-01 | Floor & Room Management | AC4 | As in the shared setup above | `＋`, `Add Floor` | `＋`; leave empty; `Add Floor`. | `Floor name is required`; nothing added. | High |
| ROOM-01-T05 | ROOM-01 | Floor & Room Management | AC5 (ROOM-D1 fixed) | As in the shared setup above | `Ground Floor`, `Level 0`, `Save Changes` | Edit `Ground Floor`; `Level 0`; `Save Changes`. | Sheet closes; the list shows `Level 0`. | High |
| ROOM-01-T06 | ROOM-01 | Floor & Room Management | AC6 (ROOM-D1 fixed) | As in the shared setup above | `Ground Floor`, `Deactivate`, `Activate` | Switch `Ground Floor` off; `Deactivate`. Open Room Management on Ground Floor. Back here, switch it on; `Activate`. | Dialog `Deactivate floor?` / `Are you sure you want to deactivate "Ground Floor"?`; toast `Floor "Ground Floor" deactivated`; card faded. Room Management shows no active rooms on Ground Floor. Switching on: `Floor "Ground Floor" activated`; `101`, `102` and `103` are all active again. | High |
| ROOM-01-T07 | ROOM-01 | Floor & Room Management | AC7 | As in the shared setup above | Fixtures in the shared setup | FLOOR-G with ROOMS-IMP; open the screen. | `Ground Floor` shows `Rooms: 3` (inactive room `103` counted). | High |
| ROOM-01-T08 | ROOM-01 | Floor & Room Management | Alt: add fails | As in the shared setup above<br>**Fails until ROOM-D6 is fixed** — expected result is the target | `＋`, `Upper Floor`, `Add Floor` | Airplane mode on; `＋`; `Upper Floor`; `Add Floor`. | The sheet stays open with `Upper Floor`; red `Something went wrong. Please try again.` (or the server's message) under the field; not added. (Today: the sheet closes; no message.) | Medium |
| ROOM-01-T09 | ROOM-01 | Floor & Room Management | AC8 | As in the shared setup above<br>**Fails until ROOM-D3 is fixed** — expected result is the target<br>**Fails until ROOM-D6 is fixed** — expected result is the target | `ground floor` | Add `ground floor`. | Red `Floor name already exists.` under the field; the sheet stays open; one Ground Floor. (Today: added; two Ground Floor cards.) | High |

## ROOM-02 — Manage rooms

Use case: [02-manage-rooms.md](../../features/rooms/02-manage-rooms.md) · Source of these rows: [02-manage-rooms.tester.md](../../features/rooms/test-cases/02-manage-rooms.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-manage-rooms.md](../../features/rooms/02-manage-rooms.md). Screen text: [ui-ux.md §2](../../features/rooms/ui-ux.md#2-room-management). Fixtures: [README.md](../../features/rooms/test-cases/README.md#fixtures).
> Signed in as OWN-A with RS-ON; Room Management open (menu → `Room Management`).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| ROOM-02-T01 | ROOM-02 | Floor & Room Management | AC1 (ROOM-D1 fixed); `103` part | As in the shared setup above<br>**Fails until ROOM-D5 is fixed** — expected result is the target | Fixtures in the shared setup | FLOOR-G with ROOMS-IMP; open the screen. | `ROOM MANAGEMENT` / `Rest A` / `Manage hotel rooms`; picker `Ground Floor`; cards `101`, `102` with `Capacity: 2`, and `103` faded with its switch off. (Today: `103` is not shown.) | High |
| ROOM-02-T02 | ROOM-02 | Floor & Room Management | AC4 | As in the shared setup above | Fixtures in the shared setup | No floors; open the screen. | No picker, no `+`; `No Floors Found`. | High |
| ROOM-02-T03 | ROOM-02 | Floor & Room Management | AC2 (ROOM-D1 fixed) | As in the shared setup above | `+`, `201`, `2`, `Save Room` | `+`; `201`, capacity `2`; `Save Room`. Leave and reopen. | Sheet closes; `201` first in the list; still there after reopening. | High |
| ROOM-02-T04 | ROOM-02 | Floor & Room Management | AC3; `0` part | As in the shared setup above<br>**Fails until ROOM-D3 is fixed** — expected result is the target | `+`, `abc`, `0` | `+`; save empty; then capacity `abc` (if the keypad allows); then `0`. | `Room name is required` and `Capacity is required`; `Must be a number`; `0`: `Capacity must be at least 1`, nothing sent. (Today `0` passes the form and the room is created with capacity 0.) | High |
| ROOM-02-T05 | ROOM-02 | Floor & Room Management | AC1 | As in the shared setup above | `First Floor`, `Ground Floor` | Pick `First Floor` in the picker; then `Ground Floor` again. | `Loading rooms...`; First Floor: `No Rooms Found`; Ground Floor: its rooms again. | High |
| ROOM-02-T06 | ROOM-02 | Floor & Room Management | AC5 (ROOM-D1 fixed) | As in the shared setup above | `102`, `4`, `Update Room` | Edit `102`; capacity `4`; `Update Room`. | Sheet closes; the card shows `Capacity: 4`. | High |
| ROOM-02-T07 | ROOM-02 | Floor & Room Management | AC6; reopen part | As in the shared setup above<br>**Fails until ROOM-D5 is fixed** — expected result is the target | `102`, `Deactivate`, `Activate` | Switch `102` off; `Deactivate`. Leave the screen and come back. Switch `102` on; `Activate`. | Dialog `Deactivate room?`; toast `Room "102" deactivated`; card faded. After coming back `102` is still listed, faded; switching on gives `Room "102" activated`. (Today: after coming back `102` is gone and can't be switched on in the app.) | High |
| ROOM-02-T08 | ROOM-02 | Floor & Room Management | AC7 | As in the shared setup above<br>**Fails until ROOM-D3 is fixed** — expected result is the target<br>**Fails until ROOM-D6 is fixed** — expected result is the target | `+`, `101`, `2`, `Save Room` | `+`; `101`, capacity `2`; `Save Room`. | Red `Room name already exists.` under the name; the sheet stays open; one `101`. (Today: the sheet closes and a second `101` is added.) | High |
