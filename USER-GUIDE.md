# MODELi Revit Checker – user guide

MODELi Revit Checker audits the open Revit model (and its linked models) and shows the result as a dashboard: a health score, a list of issues, and tools to find each problem in the model.

It only **reads** your model. The one thing it creates is review views and view filters when you use Isolate (see "Finding a problem in the model").

---

## 1. Quick start

1. Open a model in Revit. Click **Model Checker** on the **MODELi** tab. The dashboard opens in its own window.
2. At the top, tick **Include linked files** if you also want the linked Revit models checked.
3. Click **Run audit**. Large models can take a few minutes.
4. Start on **Overview**: the score, the readiness verdict and the biggest problems.
5. Open a page on the left to see the detail. Click any row to find the element in Revit.

Top-bar options:
- **Include linked files**: also audit the Revit links.
- **Isolate**: clicking a row isolates that element in the "MODELi 3D" view.
- **Show in floor plan**: opens the floor plan where the element is, instead of the 3D view.
- **Reset 3D view**: returns the review view to normal.

---

## 2. How the score works

Every check measures something in the model and compares it with a target.

- **Pass / Fail:** a check passes when the measured value meets its target (for example "unplaced rooms ≤ 0").
- **Check score (0–100):**
  - Naming, Parameter and Classification checks: the score is the percentage of items that comply.
  - All other checks: 100 when passing, falling in a straight line to 0 once the value is as far beyond the target as the check's *Tolerance*.
- **Model health score:** the weighted average of the check scores. Checks marked High or Critical count more.

| Score | Band |
|---|---|
| 90–100 | Excellent |
| 80–89 | Good |
| 70–79 | Attention Required |
| 60–69 | Poor |
| below 60 | Critical |

**Submission readiness** is separate from the score. Some checks are **gates** (the important delivery checks). The model is **READY FOR SUBMISSION** only when all enabled gates are checked, the readiness percentage reaches the target (90% by default), and there are no critical blockers. Otherwise it shows **NOT READY**. Click the readiness card to see which gates failed.

**Severity** of each issue is Critical, High, Medium or Low. It sets the target date for fixing the issue.

**The targets are starter values.** The naming patterns in particular are generic placeholders. Change them on **Audit Rules** to match your project standard, and switch off any check your project doesn't need.

---

## 3. The pages

| Page | What it is for |
|---|---|
| Overview | Score, readiness, trend and the top problems |
| Model Health | Rooms, spaces, levels, in-place families, purge, location of elements |
| Information & Classification | Parameter completeness, OmniClass, Uniclass, COBie |
| Parameter Validation | Your own "is this parameter filled in?" checks (on demand) |
| Standards & Delivery | Naming rules, sheets and delivery checks; all gate checks |
| Coordination | Links, shared coordinates, worksets |
| Overlaps & Duplicates | Elements that clash or are duplicated (on demand) |
| Model Inventory | Counts of what is in the model, per model |
| External References | Revit links, CAD files, images |
| Worksets | Worksets and what is on them |
| Families | Families and types in the model |
| File Size | File size and the biggest contributors |
| Issues | Every issue in one register, with owner and target date |
| History & Reports | Past audits, trends, and the HTML report |
| Audit Rules | Edit targets, severity, gates, naming patterns; switch checks on and off |

Every page has summary cards, charts and a table. Click a card or a chart bar to filter the table.

---

## 4. The checks

Each check has an ID such as MH-003. **Gate** means it decides submission readiness. The default target is shown after "target".

### Model Health (MH)

| ID | Check | What it finds | Default target |
|---|---|---|---|
| MH-001 | In-place families | Families modelled in place in the project. They can't be reused and slow the model. | ≤ 5 |
| MH-002 | Generic Model families | Families left in the "Generic Model" category instead of a proper one. | ≤ 10 |
| MH-003 | Unplaced rooms | Rooms that exist in the project but are not placed in a plan (gate). | 0 |
| MH-004 | Rooms not enclosed | Placed rooms with zero area because the boundary isn't closed (gate). | 0 |
| MH-005 | Duplicate room numbers | The same room number used more than once in the same phase (gate). | 0 |
| MH-006 | Rooms without a name | Placed rooms that have no name. | 0 |
| MH-007 | Rooms below minimum area | Rooms smaller than the minimum area (1 m² by default). | 0 |
| MH-008 | Spaces unplaced / not enclosed | MEP spaces that are not placed or have no area. | 0 |
| MH-009 | Spaces without zone | Placed MEP spaces that belong to no zone. Skipped if the model has no spaces. | ≤ 20 |
| MH-010 | Levels too close together | Levels less than 0.5 m above the previous level. | 0 |
| MH-011 | Unused levels | Levels with no elements and no plan view. | 0 |
| MH-012 | Elements far from origin | Elements more than 10 km from the internal origin. Far-away elements cause graphics and accuracy problems (gate, Critical). | 0 |
| MH-013 | Duplicated views | Views named "Copy of …", "… Copy 1" or "… (1)". | ≤ 20 |

### Revit Warnings (RW)

| ID | Check | What it finds | Default target |
|---|---|---|---|
| RW-001 | Total Revit warnings | The number of warnings in Revit's warning list (gate). | ≤ 100 |
| RW-002 | Warnings per 1,000 elements | The warning count relative to model size, so big and small models compare fairly. | ≤ 10 |
| RW-003 | Critical warnings | Errors, plus warnings such as identical instances, rooms not enclosed, multiple rooms, overlaps (gate, Critical). | 0 |
| RW-004 | Duplicate / identical instances | Two identical elements in the same place. | 0 |
| RW-005 | Room / space enclosure warnings | Room or space not enclosed, bounded wrongly or overlapping. | 0 |
| RW-006 | Overlapping elements | Revit's own "elements overlap" warnings. | 0 |
| RW-007 | Elements slightly off axis | Walls or other elements a tiny angle away from a clean horizontal or vertical. | 0 |

Each Revit warning becomes one issue. A warning that a more specific check already reports isn't counted twice.

### Information Quality (IQ)

These check that a parameter is **filled in** on every element of a category. The score is the percentage that have a value.

| ID | Check | Target |
|---|---|---|
| IQ-001 | Doors – Mark | ≥ 95% |
| IQ-002 | Doors – Fire Rating | ≥ 90% |
| IQ-003 | Windows – Mark | ≥ 95% |
| IQ-004 | Rooms – Department | ≥ 90% |
| IQ-005 | Mechanical Equipment – Manufacturer | ≥ 90% |
| IQ-006 | Mechanical Equipment – Model | ≥ 90% |
| IQ-007 | Electrical Equipment – Manufacturer | ≥ 90% |
| IQ-008 | Plumbing Fixtures – Manufacturer | ≥ 90% |
| IQ-009 | Walls – Assembly Code | ≥ 80% |
| IQ-010 | Floors – Assembly Code | ≥ 80% |

### Classification & COBie (CL)

The score is the percentage of types, elements or rooms with a complete and valid value. A missing, invalid or inconsistent value fails the item. Switch a rule off if your project doesn't require that system. The required parameters are set in `audit-config.json` under "Classification".

| ID | Check | Applies to | Target |
|---|---|---|---|
| CL-001 | OmniClass Table 23 | Product types | ≥ 95% |
| CL-002 | Uniclass Pr | Product types | ≥ 95% |
| CL-003 | Uniclass Ss | Wall, floor, roof… types (systems) | ≥ 95% |
| CL-004 | Uniclass SL | Rooms | ≥ 95% |
| CL-005 | COBie Type data | Types (gate) | ≥ 95% |
| CL-006 | COBie Component data | Elements (gate) | ≥ 95% |
| CL-007 | COBie Space data | Rooms (gate) | ≥ 95% |

### Naming (NC)

Each name is tested against a pattern. The score is the percentage that match. **The patterns are placeholders**: edit them on Audit Rules to your project standard.

| ID | Check | Default rule | Target |
|---|---|---|---|
| NC-001 | View naming | Discipline-Level-ViewType-Description | ≥ 80% |
| NC-002 | Sheet number format | Letters then digits, e.g. A-1001 (gate) | ≥ 95% |
| NC-003 | Sheet name format | No leading, trailing or double spaces (gate) | 100% |
| NC-004 | Family naming | e.g. ARC_Door_Single-Flush | ≥ 80% |
| NC-005 | Family type naming | No leading or trailing spaces | ≥ 95% |
| NC-006 | Workset naming | e.g. ARC-Internal Walls | 100% |
| NC-007 | Level naming | Starts with a capital letter or number | 100% |
| NC-008 | Grid naming | A, B, AA or 1, 2, 1.1 | 100% |
| NC-009 | Room names | Upper case | ≥ 90% |
| NC-010 | Room numbering | e.g. L01-001 | ≥ 95% |
| NC-011 | Model file naming | e.g. PRJ-ORG-ZZ-M3-A-0001 (gate) | 100% |
| NC-012 | Space names | Not empty | ≥ 95% |

### Coordination (CO)

| ID | Check | What it finds | Default target |
|---|---|---|---|
| CO-001 | Unloaded Revit links | Links that are present but not loaded (gate, Critical). | 0 |
| CO-002 | Missing / broken link files | Links whose file can't be found (gate, Critical). | 0 |
| CO-003 | Unpinned links | Revit and CAD links that are not pinned, so they can be moved by accident. | 0 |
| CO-004 | Survey point matches approved coordinates | Distance between the model's survey point and the approved coordinates (gate, Critical). Skipped unless approved coordinates are set in `audit-config.json`. | ≤ 0.01 m |
| CO-005 | True north matches approved angle | Difference between the model's true north and the approved angle (gate, Critical). Skipped unless set. | ≤ 0.01° |
| CO-006 | Links on link worksets | Revit links that are not on a workset whose name contains "Link". | 0 |
| CO-007 | Empty worksets | Worksets with nothing on them. | 0 |
| CO-008 | Default workset in use | Elements still on "Workset1". | 0 |
| CO-009 | Levels without plan views | Levels with no plan view (unused levels are reported by MH-011 instead). | 0 |

### Performance (PF)

| ID | Check | What it finds | Default target |
|---|---|---|---|
| PF-001 | Model file size | Size of the saved file, measured on a temporary copy. | ≤ 300 MB |
| PF-002 | Imported CAD files | CAD files imported into the model instead of linked (gate). | 0 |
| PF-003 | Linked CAD files | Number of CAD links. | ≤ 20 |
| PF-004 | Model groups | Number of model groups. | ≤ 200 |
| PF-005 | Views not on sheets | Percentage of views that aren't on a sheet. Parent views placed through their dependent views don't count. | ≤ 40% |
| PF-006 | Working / temporary views | Views whose name contains working, wip, temp, test or copy. | ≤ 20 |
| PF-008 | Families with excessive types | Families with more than 50 types. | 0 |
| PF-009 | Design options | Number of design options. | ≤ 10 |
| PF-010 | Raster images | Number of raster images in the model. | ≤ 20 |
| PF-011 | Model element count | Total number of elements. | ≤ 300,000 |
| PF-012 | Purgeable elements | What Revit's **Purge Unused** would remove. One issue for the whole model; the full list is on Model Health. | ≤ 50 |

### Digital Delivery (DD)

| ID | Check | What it finds | Default target |
|---|---|---|---|
| DD-001 | Revit version as required | The model isn't in the required Revit version (set in `audit-config.json`) (gate). | match |
| DD-002 | Empty sheets | Sheets with no views on them (gate). | 0 |
| DD-003 | Duplicate sheet names | Two sheets with the same name (gate). | 0 |
| DD-004 | Sheets without revision | Sheets that have no revision (gate). | 0 |
| DD-005 | Sheets – Drawn By | "Drawn By" filled on every sheet (gate). | 100% |
| DD-006 | Sheets – Checked By | "Checked By" filled on every sheet (gate). | 100% |

---

## 5. On-demand checks

These two pages run only when you press their button. They are **not** part of the health score or the issue register.

### Overlaps & Duplicates

Looks for elements that occupy the same space.

- **Structural / architectural overlap:** for example an architectural floor overlapping a structural floor.
- **Duplicate across models:** the same element modelled in two files (for example host and a link).
- **Duplicate within model:** two identical elements in the same file.
- **Wall over structural column:** a wall running through a column.
- **Other overlap:** any other overlap.
- **Duplicate link placement:** the same Revit link placed twice.

The table shows the files involved (Host / Linked badges), element A and element B, the overlapping volume, and what share of the smaller element overlaps. Findings below a minimum overlap (5% and a small volume) are ignored. These settings are in `audit-config.json` under "Overlaps". Click a row to isolate both elements; the host element is drawn as an orange outline and the linked one solid inside it.

This check has not been run on a large range of real models yet, so check the findings by eye before acting on them.

### Parameter Validation

Your own "is this filled in?" checks.

1. Add a check and give it a name.
2. Choose a **category** (for example Doors), then optionally a **family** and **family types**.
3. Choose the **parameters** to check.
4. Run it. Each element is one row, with a column per parameter showing the value, **EMPTY** or **MISSING** (the parameter doesn't exist on that element).

It checks only whether a value is present, not whether it is correct. Elements can also come from your current Revit selection. Tick **Include linked files** to check the links too. Your checks are saved and reused.

---

## 6. Finding a problem in the model

Click a row on any page.

- **Isolate** (ticked): the element is isolated in the **MODELi 3D** view with a section box around it. Other elements are hidden. In linked models, elements can be isolated down to their category and type, not as a single element.
- **Show in floor plan** (ticked): opens the floor plan on the level with most of the affected elements. The add-in creates a plan called "MODELi Plan – <level>" if none exists.
- **Reset 3D view** puts the view back to normal.

The add-in creates only the review views ("MODELi 3D", "MODELi Plan – …") and view filters starting with "MODELi Isolate". You can delete them at any time.

---

## 7. Issues, history and reports

- **Issues** lists every failed item with its severity, owner (Responsible) and target date. Filter it, search it and export to CSV.
- **History & Reports** keeps a record of each audit on this PC. It shows how the score, warnings and file size change. Issues are marked **New** the first time they appear.
- **HTML report:** the add-in can write `<project>_MODELi-Model-Checker-Report.html` next to the Revit file each time you save. It uses the latest dashboard results and never re-runs the audit. Switch it on or off, or click **Save report now**, on History & Reports.

---

## 8. Changing the rules

Open **Audit Rules**. For each check you can change the target, severity, weight and gate, and switch it on or off. Edit the naming patterns here so they match your project standard.

Project settings that don't have a screen yet, such as approved survey coordinates, the required Revit version and the minimum room area, are in:

`%AppData%\MODELi\RevitChecker\audit-config.json`

Your rules and history are kept when you update or uninstall the add-in.

---

## 9. Tips

- Run the first audit on a **copy** of the model and compare a few findings by hand.
- Fix **gate** checks first. They decide readiness.
- If a naming check scores very low, the placeholder pattern probably doesn't match your standard. Edit the pattern before fixing the model.
- A check shown as **Not checked** couldn't run, for example no rooms, no spaces, or a setting that hasn't been filled in.
