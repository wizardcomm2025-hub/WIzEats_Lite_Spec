# 15 — Zone & Table Management: tester UI test cases

**Screens:** Zone Management, Table Management. · **Spec:** [15-Zone-and-Table-Management](../../Frontend-Specifications/15-Zone-and-Table-Management/README.md) · **Other set:** [developer cases](./Developer-Test-Cases.md) · **21 cases**

> Copied from `features/*/test-cases/` at spec commit `4188505`, re-synced 2026-12-02 for the AUTH-D2 app fix (feature files win if they differ); `FE-…` cases are new and live only here. Columns, statuses, the priority rule and where to record results: [README.md](../README.md).

## TBL-01 — Manage zones in the app

Use case: [01-manage-zones.md](../../features/tables/01-manage-zones.md) · Source of these rows: [01-manage-zones.tester.md](../../features/tables/test-cases/01-manage-zones.tester.md)

**Shared setup (copied from the source file):**

> Use case: [01-manage-zones.md](../../features/tables/01-manage-zones.md). Screen text: [ui-ux.md §1](../../features/tables/ui-ux.md#1-zone-management-app). Fixtures: [README.md](../../features/tables/test-cases/README.md#fixtures).
> Signed in as OWN-A; Zone Management open (phone: menu → `Zone Management`; tablet: Setup).

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| TBL-01-T01 | TBL-01 | Zone & Table Management | AC1 | As in the shared setup above | Fixtures in the shared setup | Look at the list. | Header `ZONE MANAGEMENT` / `Rest A` / `Manage restaurant seating areas`. `Main Hall` with `Tables: 4`; `Patio` faded with `Tables: 1`. | High |
| TBL-01-T02 | TBL-01 | Zone & Table Management | AC2 | As in the shared setup above | `+`, `Garden`, `Add Zone` | `+`; type `Garden`; `Add Zone`. Then open Table Management and its zone picker. | Brief `Loading zones...`; `Garden` first in the list with `Tables: 0`. The picker lists `Garden`. | High |
| TBL-01-T03 | TBL-01 | Zone & Table Management | AC3 | As in the shared setup above | `Main Hall`, `Hall A`, `Save Changes` | Edit `Main Hall`; change to `Hall A`; `Save Changes`. Open Home. | List shows `Hall A` with `Tables: 4`; Home shows `Hall A` with its four tables. | High |
| TBL-01-T04 | TBL-01 | Zone & Table Management | AC4 | As in the shared setup above | `Main Hall`, `Deactivate` | Switch `Main Hall` off; read the dialog; `Deactivate`. Open Home. | Dialog `Deactivate zone?` / `Are you sure you want to deactivate "Main Hall"?`. Toast `Zone "Main Hall" deactivated`; card faded. Home shows no Main Hall and none of its tables. | High |
| TBL-01-T05 | TBL-01 | Zone & Table Management | AC5 | As in the shared setup above | `Table 2`, `Main Hall`, `Activate` | After T04, a developer sets `Table 2` inactive on its own. Switch `Main Hall` on; `Activate`. Open Home. | Toast `Zone "Main Hall" activated`. Home shows all four tables, including `Table 2`. | High |
| TBL-01-T06 | TBL-01 | Zone & Table Management | AC6 | As in the shared setup above | `+`, `Add Zone` | `+`; leave the name empty; `Add Zone`. | `Zone name is required`; the sheet stays open; nothing added. | High |
| TBL-01-T07 | TBL-01 | Zone & Table Management | Alt: add fails | As in the shared setup above<br>**Fails until TBL-D5 is fixed** — expected result is the target | `+`, `Garden`, `Add Zone` | `+`; `Garden`; airplane mode on; `Add Zone`. | The sheet stays open with `Garden`; red text `Something went wrong. Please try again.` under the field (or the server's message); `Garden` is not in the list. (Today: the sheet closes; no message.) | Medium |
| TBL-01-T08 | TBL-01 | Zone & Table Management | Alt: count after switch | As in the shared setup above | `Patio` | Switch `Patio` on; then leave the screen and come back. | Right after the switch the card shows `Tables: 0`; after coming back, `Tables: 1`. | Medium |
| TBL-01-T09 | TBL-01 | Zone & Table Management | Alt: duplicate | As in the shared setup above<br>**Fails until TBL-D2 is fixed** — expected result is the target<br>**Fails until TBL-D5 is fixed** — expected result is the target | `main hall` | Add `main hall`. | Red `Zone name already exists.` under the field; the sheet stays open; one `Main Hall` in the list. (Today: added; two `Main Hall` zones.) | Medium |
| TBL-01-T10 | TBL-01 | Zone & Table Management | Alt: rename to a used name | As in the shared setup above<br>**Fails until TBL-D2 is fixed** — expected result is the target<br>**Fails until TBL-D5 is fixed** — expected result is the target | `Patio`, `Main Hall`, `Save Changes` | Edit `Patio`; change to `Main Hall`; `Save Changes`. | Red `Zone name already exists.` under the field; the sheet stays open; `Patio` keeps its name. (Today: the sheet closes and `Patio` is renamed.) | Medium |

## TBL-02 — Manage tables in the app

Use case: [02-manage-tables.md](../../features/tables/02-manage-tables.md) · Source of these rows: [02-manage-tables.tester.md](../../features/tables/test-cases/02-manage-tables.tester.md)

**Shared setup (copied from the source file):**

> Use case: [02-manage-tables.md](../../features/tables/02-manage-tables.md). Screen text: [ui-ux.md §2](../../features/tables/ui-ux.md#2-table-management-app). Fixtures: [README.md](../../features/tables/test-cases/README.md#fixtures).
> Signed in as OWN-A; Table Management open (phone: menu → `Table Management`; tablet: Setup). A developer helps where a case needs an API call.

| Test Case ID | Use Case ID | Module | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|---|---|
| TBL-02-T01 | TBL-02 | Zone & Table Management | AC1 (TBL-D1 fixed) | As in the shared setup above | Fixtures in the shared setup | Look at the screen. | Header `TABLE MANAGEMENT` / `Rest A` / `Manage restaurant tables`; picker shows `Main Hall`; cards `Table 1`–`Table 4`, each `Capacity: 4`, switch on. | High |
| TBL-02-T02 | TBL-02 | Zone & Table Management | AC1 | As in the shared setup above | `Patio` | Open the picker; choose `Patio`. | List `SELECT ZONE` with `Main Hall` and `Patio` (inactive zones included); `Patio` shows `P1` faded, switch off. | High |
| TBL-02-T03 | TBL-02 | Zone & Table Management | AC2 | As in the shared setup above | `+`, `Table 5`, `4`, `Save Table` | `+`; `Table 5`, capacity `4`; `Save Table`. Go Home. | `Saving...`; sheet closes; toast `Table created`; `Table 5` in the list. Home's Main Hall shows `Table 5`. | High |
| TBL-02-T04 | TBL-02 | Zone & Table Management | AC3 | As in the shared setup above | `+`, `table 1`, `2`, `Save Table`, `Table 6` | `+`; `table 1`, capacity `2`; `Save Table`. Then edit the name to `Table 6`. | `Table name already exists.` in red under the name; sheet stays open with the values. Typing clears the message; saving `Table 6` works. | High |
| TBL-02-T05 | TBL-02 | Zone & Table Management | AC4 | As in the shared setup above | `+`, `abc`, `0` | `+`; save empty. Then capacity `abc` (if the keypad allows), `0`. | `Table name is required`, `Capacity is required`; `Must be a number`; `Capacity must be at least 1`. Nothing created. | High |
| TBL-02-T06 | TBL-02 | Zone & Table Management | Alt: no zones | As in the shared setup above | Fixtures in the shared setup | Signed in as an owner whose zones were all deleted (developer). | No picker, no `+`; `No Zones Found`. | Medium |
| TBL-02-T07 | TBL-02 | Zone & Table Management | AC5 | As in the shared setup above | `Table 2`, `Deactivate` | Tap `Table 2`'s switch; read the dialog; `Deactivate`. Open Home. Back on the screen, switch it on again. | Dialog `Deactivate table?` / `Are you sure you want to deactivate "Table 2"?`; toast `Table "Table 2" deactivated`; card faded. Home doesn't show `Table 2`. Switching on: `Table "Table 2" activated`; Home shows it again. | High |
| TBL-02-T08 | TBL-02 | Zone & Table Management | AC6 | As in the shared setup above<br>**Fails until TBL-D2 is fixed** — expected result is the target | `Table 2`, `Table 1`, `Update Table` | Edit `Table 2`; name `Table 1`; `Update Table`. | Red `Table name already exists.` under the name; the sheet stays open; `Table 2` unchanged. (Today: saved, and Home shows two `Table 1`.) | High |
| TBL-02-T09 | TBL-02 | Zone & Table Management | Alt: inactive zone | As in the shared setup above | `Patio`, `+`, `P2`, `2` | Choose `Patio`; `+`; `P2`, capacity `2`; save. Open Home. | Toast `Table created`; Home shows nothing of Patio. | Medium |
| TBL-02-T10 | TBL-02 | Zone & Table Management | AC7 | As in the shared setup above<br>**Fails until TBL-D4 is fixed** — expected result is the target | `Table 1` | A developer adds a second running order on `Table 1`. Reopen Table Management. | `Table 1` is listed once. (Today: twice.) | High |
| TBL-02-T11 | TBL-02 | Zone & Table Management | Main flow: edit | As in the shared setup above | `Table 3`, `6`, `Update Table` | Edit `Table 3`; capacity `6`; `Update Table`. Go Home. | `Updating...`; sheet closes; toast `Table updated`; the card shows `Capacity: 6`. | Medium |
