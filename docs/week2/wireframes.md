# Page Wireframes — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 2 — Task Fields & Page Layouts |
| **Reference Date** | `2026-12-28` |
| **Last Updated** | 28 December 2026 |
| **Document Status** | Draft — Wireframes Only |
| **Implementation Status** | Not Started (no HTML/CSS pages exist yet) |

> **Beginner Note:** A *wireframe* is a simple black-and-white sketch of a web page before adding colors, fonts, or code. It focuses purely on **layout**: where the header, buttons, cards, forms, and task rows go. All numbers shown below are illustrative examples matching the planned 12-record dataset in `docs/week2/sample_records.md`.

---

## 1. Page 1 — Main Dashboard *(Desktop View, Route: `/`)*

```text
+----------------------------------------------------------------------------+
| TASK MANAGEMENT PORTAL            [Dashboard*]  [Task List]  [+ Add Task]  |
| Personal Task Tracker (Local)                                              |
+----------------------------------------------------------------------------+
|                                                                            |
|  Dashboard                                                 [+ Add Task]    |
|  Overview of all saved tasks (reference date: 2026-12-28)                  |
|                                                                            |
|  +------------+  +------------+  +------------+  +------------+  +-------+ |
|  | Total      |  | Pending    |  | In Prog.   |  | Completed  |  |Overdue| |
|  |     12     |  |      5     |  |      3     |  |      4     |  |   2   | |
|  +------------+  +------------+  +------------+  +------------+  +-------+ |
|                                                                            |
|  +----------------------------------------------------------------------+  |
|  | Progress Summary                                                     |  |
|  | Completed 4 of 12 tasks (33% complete)                               |  |
|  | [########...................]  33%                                   |  |
|  +----------------------------------------------------------------------+  |
|                                                                            |
|  Recent Tasks (most recently updated)                  [View All Tasks ->] |
|  +----------------------------------------------------------------------+  |
|  | Task Title                  | Priority | Status      | Due        |  |  |
|  |-----------------------------+----------+-------------+------------+--|  |
|  | Draft wireframe sketches    | [Medium] | [In Prog.]  | 2027-01-08 |[E]| |
|  | Document backup notes       | [Low]    | [Pending]   | No date    |[E]| |
|  | Verify Week 2 field rules   | [Medium] | [In Prog.]  | 2026-12-30 |[E]| |
|  | Study HTML form validation  | [Medium] | [In Prog.]  | 2026-12-26*|[E]| |
|  | Finalize task scope notes   | [High]   | [Pending]   | 2026-12-24*|[E]| |
|  +----------------------------------------------------------------------+  |
|  * = [! Overdue] indicator shown next to date/row     [E] = Edit link      |
|                                                                            |
+----------------------------------------------------------------------------+
| Task Management Portal  |  Single-User Local Mode                          |
+----------------------------------------------------------------------------+
```

---

## 2. Page 2 — Add / Edit Task Form *(Desktop View)*

### 2A. Add Task Mode *(Route: `/tasks/new`)*

```text
+----------------------------------------------------------------------------+
| TASK MANAGEMENT PORTAL            [Dashboard]  [Task List]  [+ Add Task*]  |
| Personal Task Tracker (Local)                                              |
+----------------------------------------------------------------------------+
|                                                                            |
|  Add New Task                                                              |
|  Fields marked with * are required.                                        |
|                                                                            |
|  +----------------------------------------------------------------------+  |
|  | Task Title *                                                         |  |
|  | [__________________________________________________________________] |  |
|  | Required, 1-100 characters, must include letters or numbers.         |  |
|  |                                                                      |  |
|  | Description (Optional)                                               |  |
|  | [                                                                  ] |  |
|  | [                                                                  ] |  |
|  | [__________________________________________________________________] |  |
|  | Optional, up to 500 characters. (0 / 500)                            |  |
|  |                                                                      |  |
|  | Priority *                         Status (locked on create)         |  |
|  | [ Medium                      v ]  [ Pending (default)        (lock)]|  |
|  |                                    New tasks always start Pending.   |  |
|  |                                                                      |  |
|  | Due Date (Optional, YYYY-MM-DD)                                      |  |
|  | [ YYYY-MM-DD  [cal] ]   [Clear date]                                 |  |
|  | Must be today (2026-12-28) or a future date.                         |  |
|  |                                                                      |  |
|  |                        [   Cancel   ]   [  Save Task  ]              |  |
|  +----------------------------------------------------------------------+  |
|                                                                            |
+----------------------------------------------------------------------------+
| Task Management Portal  |  Single-User Local Mode                          |
+----------------------------------------------------------------------------+
```

### 2B. Edit Task Mode *(Route: `/tasks/<task_id>/edit`)*

*(Uses the same form box above, with 3 additions: read-only metadata bar, unlocked Status dropdown, and `Save Changes` button.)*

```text
+----------------------------------------------------------------------------+
|  Edit Task #4                                                              |
|  +----------------------------------------------------------------------+  |
|  | Read-Only Info:  ID: #4 | Created: 2026-12-19 09:45:00               |  |
|  |                  Last Updated: 2026-12-19 09:45:00                   |  |
|  +----------------------------------------------------------------------+  |
|  | Task Title *                                                         |  |
|  | [Finalize Week 2 scope notes_______________________________________] |  |
|  |                                                                      |  |
|  | Priority *                         Status * (editable on edit)       |  |
|  | [ High                        v ]  [ Pending                     v ] |  |
|  |                                    Options: Pending / In Progress /  |  |
|  |                                             Completed                |  |
|  |                                                                      |  |
|  | Due Date (Optional, YYYY-MM-DD)                                      |  |
|  | [ 2026-12-24  [cal] ]   [Clear date]                                 |  |
|  | Note: Existing overdue date may stay unchanged while editing others. |  |
|  |                                                                      |  |
|  |                       [   Cancel   ]   [ Save Changes ]              |  |
|  +----------------------------------------------------------------------+  |
+----------------------------------------------------------------------------+
```

### 2C. Invalid Input State *(Example Validation Feedback)*

```text
+----------------------------------------------------------------------------+
|  +----------------------------------------------------------------------+  |
|  | [!] Could not save task. Please fix the 2 highlighted fields below.  |  |
|  +----------------------------------------------------------------------+  |
|                                                                            |
|  Task Title *                                                              |
|  [ ---                                                                ] |  |
|  [Error] Title must contain meaningful text (letters or numbers).          |
|                                                                            |
|  Description (Optional)                                                    |
|  [Check spacing on buttons and mobile cards.                          ] |  |
|  (Typed valid values stay filled in so you do not have to retype them.)    |
|                                                                            |
|  Due Date (Optional, YYYY-MM-DD)                                           |
|  [ 2026-12-20  [cal] ]                                                     |
|  [Error] Due date cannot be in the past for a new task.                    |
+----------------------------------------------------------------------------+
```

---

## 3. Page 3 — Task List *(Desktop View, Route: `/tasks`)*

```text
+----------------------------------------------------------------------------+
| TASK MANAGEMENT PORTAL            [Dashboard]  [Task List*]  [+ Add Task]  |
| Personal Task Tracker (Local)                                              |
+----------------------------------------------------------------------------+
|  [OK] Task added successfully.                                       [x]   |
+----------------------------------------------------------------------------+
|                                                                            |
|  All Tasks                                                 [+ Add Task]    |
|  Summary (all tasks): Total 12 | Pending 5 | In Prog. 3 | Done 4 |         |
|                       Overdue 2 | 33% Complete                             |
|                                                                            |
|  Filter by Status:  [All*] [Pending] [In Progress] [Completed]             |
|  Sort Order:        [Priority: High -> Low v]                              |
|                                                                            |
|  +----------------------------------------------------------------------+  |
|  | Task Details           | Priority | Status     | Dates      | Actions|  |
|  |------------------------+----------+------------+------------+--------|  |
|  | Finalize scope notes   | [High]   | [Pending]  | Cr: 12-19  | [Edit] |  |
|  | Double-check Week 2    |          | [!Overdue] | Due: 12-24 | [Del]  |  |
|  | boundaries.            |          |            |            |        |  |
|  |------------------------+----------+------------+------------+--------|  |
|  | Study form validation  | [Medium] | [In Prog.] | Cr: 12-20  | [Edit] |  |
|  | Check labels and       |          | [!Overdue] | Due: 12-26 | [Del]  |  |
|  | error messages.        |          |            |            |        |  |
|  |------------------------+----------+------------+------------+--------|  |
|  | Document backup notes  | [Low]    | [Pending]  | Cr: 12-28  | [Edit] |  |
|  | Explain copying local  |          |            | Due: None  | [Del]  |  |
|  | SQLite file safely.    |          |            |            |        |  |
|  |------------------------+----------+------------+------------+--------|  |
|  | Install Python setup   | [High]   | [Completed]| Cr: 12-10  | [Edit] |  |
|  | Virtual env ready.     |          |            | Due: 12-14 | [Del]  |  |
|  +----------------------------------------------------------------------+  |
|  (Full date YYYY-MM-DD displayed in UI; shortened above to fit box width.) |
|                                                                            |
+----------------------------------------------------------------------------+
| Task Management Portal  |  Single-User Local Mode                          |
+----------------------------------------------------------------------------+
```

---

## 4. Key State Wireframes

### 4A. Empty State *(No Tasks Match Filter / Zero Tasks)*

```text
+----------------------------------------------------------------------------+
|  No tasks yet:                                                             |
|  +----------------------------------------------------------------------+  |
|  |               You have no tasks yet.                                 |  |
|  |      Add your first task to start tracking progress.                 |  |
|  |                                                                      |  |
|  |                        [ + Add Task ]                                |  |
|  +----------------------------------------------------------------------+  |
|                                                                            |
|  Empty filter result (e.g., In Progress = 0):                              |
|  +----------------------------------------------------------------------+  |
|  |            No "In Progress" tasks found.                             |  |
|  |                                                                      |  |
|  |                      [ Show All Tasks ]                              |  |
|  +----------------------------------------------------------------------+  |
+----------------------------------------------------------------------------+
```

### 4B. Delete Confirmation State *(Modal / Prompt)*

```text
        +------------------------------------------------------+
        | Delete Task?                                     [x] |
        |------------------------------------------------------|
        | Are you sure you want to delete:                     |
        |   "Finalize scope notes"                             |
        |                                                      |
        | This action permanently removes the task and         |
        | cannot be undone.                                    |
        |                                                      |
        |             [   Cancel   ]   [ Confirm Delete ]      |
        +------------------------------------------------------+
```

---

## 5. Responsive Mobile Wireframes *(`< 768px` Width)*

On phone screens, multi-column tables turn into **stacked vertical cards**, navigation wraps cleanly, and buttons expand to full width for easy tapping.

### 5A. Mobile Dashboard *(Stacked)*

```text
+--------------------------------------+
| TASK MANAGEMENT PORTAL               |
| [Dashboard*] [Task List] [+ Add]     |
+--------------------------------------+
| Dashboard                            |
|                                      |
| +---------------+  +---------------+ |
| | Total:   12   |  | Pending:  5   | |
| +---------------+  +---------------+ |
| +---------------+  +---------------+ |
| | In Prog:  3   |  | Completed: 4  | |
| +---------------+  +---------------+ |
| +----------------------------------+ |
| | Overdue:  2                      | |
| +----------------------------------+ |
|                                      |
| +----------------------------------+ |
| | Progress: 4 of 12 (33%)          | |
| | [######..............]           | |
| +----------------------------------+ |
|                                      |
| [       + Add New Task             ] |
| [       View All Tasks ->          ] |
+--------------------------------------+
```

### 5B. Mobile Task List Card *(Replaces Table Row)*

```text
+--------------------------------------+
| Filter: [All*] [Pending]             |
|         [In Progress] [Completed]    |
| Sort:   [Priority: High -> Low   v ] |
+--------------------------------------+
| +----------------------------------+ |
| | Finalize scope notes             | |
| | Double-check Week 2 boundaries.  | |
| |                                  | |
| | [High] [Pending] [! Overdue]     | |
| | Created: 2026-12-19              | |
| | Due:     2026-12-24              | |
| |                                  | |
| | [    Edit    ] [    Delete     ] | |
| +----------------------------------+ |
| +----------------------------------+ |
| | Document backup notes            | |
| | Explain copying SQLite file.     | |
| |                                  | |
| | [Low] [Pending]                  | |
| | Created: 2026-12-28              | |
| | Due:     No due date             | |
| |                                  | |
| | [    Edit    ] [    Delete     ] | |
| +----------------------------------+ |
+--------------------------------------+
```

---

## 6. Current Status

- **Completed in this phase:** Plain-text ASCII wireframes for Dashboard, Add/Edit Form (plus Invalid Input state), Task List (plus Success banner), Empty State, Delete Confirmation, and Mobile stacked views.
- **Not yet completed:** Visual CSS styling, HTML templates, JavaScript behavior, or Flask routes.
- **Next phase:** Phase 6 — `docs/week2/implementation_decisions.md`.
