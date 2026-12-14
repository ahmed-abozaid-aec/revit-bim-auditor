# BIM Auditor

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API 2024](https://img.shields.io/badge/Revit%20API-2024-186BFF?style=flat-square)
![TaskDialog](https://img.shields.io/badge/UI-TaskDialog-5C2D91?style=flat-square)
![CSV](https://img.shields.io/badge/output-CSV-217346?style=flat-square)

Checks every wall in a Revit model for missing data, fills the safe gaps on request, and writes one CSV row per wall.

*Individual project. Final task of the ITI Revit API course exercises. Built for Revit 2024.*

![One click in Revit: the issue counts, the report, and the flagged walls selected in the model](evidence/screenshots/auditor-demo.gif)

**[▶ Watch the demo clip](evidence/demo/auditor-demo.mp4)** (22 seconds, silent): the issue counts, report-only mode, and the flagged walls selected and isolated.

**[Read the full case study](https://ahmed20abozaid24-sudo.github.io/bim-auditor/)** on the portfolio website.

**[Watch the full walkthrough on YouTube](https://youtu.be/mRUvMwLQIA8)** (1:54, 4K, silent, with on-screen notes).

## The problem

Walls often reach a model check with an empty Mark, empty Comments or an unconnected height nobody meant to leave. Finding them means opening schedules or clicking wall by wall, and the result is not written down anywhere.

## What it does

- Checks every wall in the model against 3 rules: Mark empty, Comments empty, unconnected height above 4 m.
- Shows how many issues of each type it found, then lets you choose **Fix missing Mark and Comments** or **Report only**. Closing the dialog cancels the run.
- In fix mode, fills only the missing Marks and Comments, in one transaction that is one Undo step. Height issues are reported, never changed.
- Shows a report with the model overview, the issue counts and up to 10 walls with their issues.
- Writes one CSV row per wall, with the size, the current values and one Yes/No column per issue.
- Selects the walls with issues in Revit when it finishes, so Isolate shows them at once.

![The choice dialog: issue counts by type and the two options](evidence/screenshots/auditor-choice.png)

## The 3 checks

| Check | Rule | Fix mode |
|---|---|---|
| Mark | Empty or only spaces | Filled with `AUDIT-FIX-###` |
| Comments | Empty or only spaces | Filled with `Audit Checked: yyyy-MM-dd` |
| Height | Unconnected Height greater than 4 m | Reported only |

One wall can have 0 to 3 issues. The report counts both: issues found and walls with issues.

## Result

In the recorded demo the tool checked 1,155 walls in Autodesk's Snowdon Towers sample model:

| Run | Walls | Walls with issues | Missing Mark | Missing Comments | Height over 4 m | Fixes applied |
|---|---|---|---|---|---|---|
| Report only | 1,155 | 1,154 | 1,154 | 1,154 | 215 | 0 |
| Fix | 1,155 | 1,154 | 1,154 | 1,154 | 215 | 2,308 |
| Fix again, one new wall added | 1,156 | 216 | 1 | 1 | 215 | 2 |

Issues are counted before the fixes. After the first Fix, no Mark or Comments was empty and every Mark was different. The counts are high because none of the sample model's own walls had a Mark or Comments in this copy. It is a sample model, not a real project.

![The report: model overview, issue counts and the list of walls with issues](evidence/screenshots/auditor-report.png)

![The flagged walls selected and isolated in Revit](evidence/screenshots/auditor-isolated.png)

## Worked example: three test walls

Three walls were drawn for the demo, each 13 ft (3.96 m) long:

| Wall | Height | Mark | Comments | Issues | In the CSV |
|---|---|---|---|---|---|
| W1 | 10 ft (3.05 m) | empty | empty | 2 | `MissingMark` Yes, `MissingComments` Yes, `IssueCount` 2 |
| W2 | 17 ft (5.18 m) | empty | empty | 3 | all three Yes, `HeightM` 5.18, `IssueCount` 3 |
| W3 | 10 ft (3.05 m) | `W-03` | `Checked by hand` | 0 | all three No, `IssueCount` 0 |

After **Fix missing Mark and Comments**, W1 gets `AUDIT-FIX-1153`, W2 gets `AUDIT-FIX-1154`, and both get `Audit Checked: 2026-12-14`. W2 is still 17 ft high: the height is a design decision, so the tool reports it and leaves it alone. W3 is not touched.

![W1, W2 and W3 before and after the fix](evidence/screenshots/auditor-before-after.png)

## Safe-fix mode

- Fills a value only when it is empty, so existing Marks and Comments are never overwritten.
- New Marks continue after the highest `AUDIT-FIX-` number already on a wall, so a second run never repeats a Mark.
- Skips a parameter that is missing, read-only or not text, and counts only the values it really wrote.
- All fixes run in one transaction named `BIM Auditor Safe Fixes`, so one Undo removes them all.
- If Revit does not commit the transaction, the report says `Fixes applied: 0` and the model is unchanged.

![The Undo list with one step: BIM Auditor Safe Fixes](evidence/screenshots/auditor-undo.png)

## The CSV file

Saved as `Documents\RevitAPI_Exports\BIM_Auditor_yyyyMMdd_HHmmss_fff.csv`, UTF-8 with BOM so Excel opens it correctly. One row per wall:

| Column | Content |
|---|---|
| WallId | Revit element ID |
| Type | Wall type name |
| Level | Base level |
| LengthM, AreaM2, HeightM | Length (m), area (m²), unconnected height (m), 2 decimals |
| Mark, Comments | Values after any fixes |
| MissingMark, MissingComments, HeightOver4m | `Yes` / `No`, before any fixes |
| IssueCount | Issues found before any fixes |
| FixAttempted | `True` when fix mode was chosen |

The last rows after the second run: W1 to W3 in orange and the new wall in green (colored by hand in Excel).

![The CSV in Excel with the 13 columns](evidence/screenshots/auditor-csv.png)

## Cases it handles

| Case | What happens |
|---|---|
| No issues in the model | The report opens directly, with no choice to make |
| The choice dialog is closed | The run is cancelled: no fixes, no CSV, no report |
| A Mark or Comments parameter is read-only or missing | It is skipped and not counted as a fix |
| A second run on the same model | Marks continue the numbering: in the demo the next wall got `AUDIT-FIX-1155` |
| Some walls are inside Groups | Revit stops the fix and asks for `Ungroup` or `Cancel` (see Limits) |
| No document open | A clear error message instead of a crash |

![Revit's own message when a fix touches walls inside Groups](evidence/screenshots/auditor-groups.png)

## How it works

![How it works: read all walls, run the 3 checks, choose Fix or Report only, safe fix in one transaction, then the report, the CSV and the selection](evidence/screenshots/bim-auditor-diagram.png)

## How it is built

- One `IExternalCommand` with manual transactions. The UI is Revit's own `TaskDialog`, with two command links for the choice.
- The checks run before anything is changed, and the counts in the report and the CSV are always the state before the fixes.
- The fix transaction's commit status is checked, so the report never claims fixes that Revit did not keep.
- Selecting the flagged walls uses the selection only. It does not change the model.

## Revit API used

`FilteredElementCollector` by class and category, built-in parameters (`ALL_MODEL_MARK`, `ALL_MODEL_INSTANCE_COMMENTS`, `WALL_USER_HEIGHT_PARAM`, `WALL_BASE_CONSTRAINT`, `CURVE_ELEM_LENGTH`, `HOST_AREA_COMPUTED`), `Parameter.Set` with read-only and storage-type checks, `UnitUtils` with `UnitTypeId`, `Transaction` with `TransactionStatus`, `TaskDialog` command links, `Selection.SetElementIds`.

## Limits

- The 3 rules and the 4 m limit are fixed in the code. There is no settings window.
- Walls only, in the whole model. There is no selection or view filter.
- The height check reads the Unconnected Height value of each wall.
- The comment it writes, `Audit Checked: <date>`, marks the wall as audited by the tool. It is not a person's review.
- Walls inside Groups are not skipped. In fix mode Revit stops and asks: `Ungroup` (the changed Groups are ungrouped and the fixes are kept) or `Cancel`. This happened in the demo run, and `Ungroup` was chosen.
- Stacked walls get no special handling and were not tested.
- The report lists the first 10 walls with issues. The CSV has them all.
- The Rooms count in the overview includes unplaced rooms.
- Built for and tested in Revit 2024 only. The command runs from Add-Ins › External Tools; there is no ribbon tab.
- There are no automated tests. It was checked by a recorded run in Revit 2024 on 14 December 2026. The run did not cover a model with no issues, a read-only parameter, a change that Revit refuses to commit, no open document, `Cancel` in the Groups message, or stacked walls.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · BIM Developer · [Portfolio](https://ahmed20abozaid24-sudo.github.io/) · Project documentation only. Source code is not included.
