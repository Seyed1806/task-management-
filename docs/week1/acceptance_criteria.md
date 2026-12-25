# Acceptance Criteria — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 1 — Requirements & Planning |
| **Deadline** | 25 December 2026 |
| **Last Updated** | 22 December 2026 |
| **Document Status** | Draft — Planning Only |
| **Test Execution Status** | **Not Executed** (application has not been built yet) |

> **Beginner Note:** *Acceptance criteria* are measurable pass/fail rules written in **Given / When / Then** format:
> - **Given** = the starting condition
> - **When** = the action the user (or system) performs
> - **Then** = the exact result that must happen for the feature to pass
>
> All criteria below define **planned requirements** for future development and testing. **None of these criteria have been executed or passed yet.**

---

## Summary of Testable Field Rules Used Across Criteria

| Field | Planned Rule |
| --- | --- |
| `task_id` | Auto-generated unique positive integer; read-only |
| `title` | Required; trimmed of leading/trailing spaces; 1–100 characters |
| `description` | Optional; trimmed of leading/trailing spaces; 0–500 characters |
| `priority` | Required; exact values: `High`, `Medium`, `Low` (defaults to `Medium`) |
| `status` | Required; exact values: `Pending`, `In Progress`, `Completed` (new tasks always start as `Pending`) |
| `created_date` | Auto-assigned local date (`YYYY-MM-DD`); read-only |
| `due_date` | Optional; valid `YYYY-MM-DD` calendar date; must be `>= today` when creating or changing to a new value |

---

## AC-01: Task Creation *(Links to FR-01, FR-12)*

**AC-01.1 — Create a valid task with all fields**
- **Given** the user is on the Create Task form and today is `2026-12-22`,
- **When** the user enters a valid `title` (`"Prepare Week 2 wireframes"`), `description` (`"Sketch main task list page"`), `priority` (`High`), and `due_date` (`2026-12-28`), and submits the form,
- **Then** the task is saved in SQLite with a unique auto-generated `task_id`, `created_date` set to `2026-12-22`, `status` set to `Pending`, appears in the task list, and the Progress Summary updates (`Total` and `Pending` each increase by `1`).

**AC-01.2 — Create a valid task with minimum fields (defaults applied)**
- **Given** the user is on the Create Task form,
- **When** the user enters only a valid `title` (`"Review Flask routing basics"`), leaves `description` and `due_date` blank, does not change the priority selector, and submits,
- **Then** the task is saved with `description` empty, `due_date` empty (`null`/blank), `priority` defaulting to `Medium`, `status` set to `Pending`, and no overdue indicator.

**AC-01.3 — Trim leading/trailing whitespace**
- **Given** the user submits a `title` of `"   Buy notebook   "`,
- **When** the task is created,
- **Then** the stored and displayed `title` is `"Buy notebook"` (outer spaces removed).

**AC-01.4 — Reject blank or whitespace-only title**
- **Given** the user is on the Create Task form,
- **When** the user submits an empty `title` (`""`) or spaces only (`"   "`),
- **Then** the submission is rejected, no database row is created, the Progress Summary does not change, and a clear validation message is shown (e.g., `"Title is required."`).

**AC-01.5 — Reject title or description exceeding length limits**
- **Given** the user is on the Create Task form,
- **When** the user submits a `title` longer than `100` characters **or** a `description` longer than `500` characters,
- **Then** the submission is rejected, no task is saved, and a clear error message explains the maximum allowed length.

**AC-01.6 — Reject invalid priority value (server-side check)**
- **Given** a create request is sent with a `priority` outside `High`, `Medium`, or `Low` (for example, `"Urgent"` or `""` when explicitly passed as an invalid value),
- **When** the Flask server validates the request,
- **Then** the request is rejected without saving a task and returns a clear error message.

---

## AC-02: Task Editing *(Links to FR-03, FR-12)*

**AC-02.1 — Edit task details successfully**
- **Given** an existing task with `task_id = 4` and `created_date = 2026-12-20`,
- **When** the user updates its `title`, `description`, `priority`, and sets `due_date` to a valid future date, and clicks Save,
- **Then** the updated values appear in the task list and SQLite, while `task_id` (`4`) and `created_date` (`2026-12-20`) remain unchanged.

**AC-02.2 — Clear an optional due date**
- **Given** an existing task has a `due_date` (including an overdue date),
- **When** the user clears the `due_date` field and saves,
- **Then** the task is saved with no due date, and any `Overdue` indicator is removed.

**AC-02.3 — Edit non-date fields on an existing overdue task**
- **Given** an existing `Pending` task already has a past `due_date` (`2026-12-20`) while today is `2026-12-22`,
- **When** the user updates only its `title` or `priority` and leaves `due_date` unchanged as `2026-12-20`,
- **Then** the edit succeeds, the new `title`/`priority` is saved, the existing `due_date` (`2026-12-20`) is preserved, and the task remains marked `Overdue`.

**AC-02.4 — Reject invalid edit and keep previous data intact**
- **Given** an existing task has `title = "Draft project scope"` and `priority = "High"`,
- **When** the user attempts to save an empty `title`, a `title` over `100` characters, a `description` over `500` characters, or an invalid `due_date`/`priority`,
- **Then** the update is rejected, a clear error message is shown, and the stored task still keeps `"Draft project scope"` and `"High"` unchanged.

**AC-02.5 — Edit a nonexistent task ID gracefully**
- **Given** no task exists with `task_id = 9999`,
- **When** an edit request targets `task_id = 9999`,
- **Then** the app does not crash or modify other tasks, and displays a clear `"Task not found"` error message.

---

## AC-03: Task Deletion *(Links to FR-04)*

**AC-03.1 — Confirm deletion removes task**
- **Given** an existing task appears in the task list (in any status),
- **When** the user clicks **Delete** and confirms in the confirmation prompt,
- **Then** the task is permanently removed from SQLite and the task list, and the Progress Summary updates immediately (`Total` decreases by `1`, and the task's status count — plus `Overdue` if applicable — decreases by `1`).

**AC-03.2 — Cancel deletion keeps task unchanged**
- **Given** an existing task appears in the task list,
- **When** the user clicks **Delete** and clicks **Cancel** in the confirmation prompt,
- **Then** the task remains completely unchanged in both the UI and SQLite, and the Progress Summary does not change.

**AC-03.3 — Delete nonexistent task ID gracefully**
- **Given** no task exists with `task_id = 9999`,
- **When** a delete request targets `task_id = 9999`,
- **Then** no other task is affected, the app does not crash, and a clear `"Task not found"` message is shown.

---

## AC-04: Status Updates *(Links to FR-05, FR-12)*

**AC-04.1 — Move task from `Pending` to `In Progress`**
- **Given** a task has `status = Pending`,
- **When** the user changes its status to `In Progress`,
- **Then** the status updates to `In Progress` in both the UI and SQLite, `Pending` count decreases by `1`, and `In Progress` count increases by `1`.

**AC-04.2 — Complete a task from `Pending` or `In Progress`**
- **Given** a task has `status = Pending` or `status = In Progress` (even if currently overdue),
- **When** the user changes its status to `Completed`,
- **Then** the status saves as `Completed`, the task remains visible in `All` and `Completed` views, its `Overdue` indicator is removed, and the Progress Summary updates (`Completed` increases by `1`, completion `%` recalculates, and `Overdue` decreases by `1` if it was overdue).

**AC-04.3 — Pause a task (`In Progress` → `Pending`)**
- **Given** a task has `status = In Progress`,
- **When** the user changes its status back to `Pending`,
- **Then** the status updates to `Pending` in the UI and SQLite, and the Progress Summary counts adjust immediately.

**AC-04.4 — Reopen a `Completed` task**
- **Given** a task has `status = Completed`,
- **When** the user changes its status back to `Pending` or `In Progress`,
- **Then** the task reopens in the selected status, stays in SQLite with the same `task_id` and `created_date`, `Completed` count decreases by `1`, and if its `due_date` is earlier than today, the `Overdue` indicator immediately reappears and `Overdue` count increases by `1`.

**AC-04.5 — Reject invalid status value (server-side check)**
- **Given** a status update request contains a value outside `Pending`, `In Progress`, or `Completed` (for example, `"Overdue"` or `"Archived"`),
- **When** the Flask server processes the request,
- **Then** the update is rejected, the task's stored status remains unchanged, and a clear error message is returned.

---

## AC-05: Status Filtering *(Links to FR-06)*

**AC-05.1 — Filter to a single status**
- **Given** tasks exist across `Pending`, `In Progress`, and `Completed`,
- **When** the user selects the `Pending`, `In Progress`, or `Completed` filter,
- **Then** only tasks with that exact status are displayed in the list, and **no** tasks are deleted or modified in SQLite.

**AC-05.2 — Clear filter (`All`)**
- **Given** a status filter (e.g., `Completed`) is currently active,
- **When** the user selects `All`,
- **Then** all stored tasks across all three statuses are displayed again.

**AC-05.3 — Empty filter result message**
- **Given** there are zero tasks with `status = In Progress`,
- **When** the user selects the `In Progress` filter,
- **Then** a clear empty-state message is shown (e.g., `"No In Progress tasks found."`) instead of a blank screen or error.

**AC-05.4 — Filtered task disappears when status changes**
- **Given** the user is viewing only `Pending` tasks,
- **When** the user changes one visible task's status to `Completed`,
- **Then** that task leaves the `Pending` filtered view immediately, remains stored in SQLite, and appears when switching to `Completed` or `All`.

---

## AC-06: Priority Sorting *(Links to FR-07)*

**AC-06.1 — Sort tasks `High` → `Medium` → `Low`**
- **Given** tasks exist with `Low`, `High`, and `Medium` priorities,
- **When** the user enables priority sorting (`High` to `Low`),
- **Then** all `High` tasks appear before all `Medium` tasks, and all `Medium` tasks appear before all `Low` tasks.

**AC-06.2 — Deterministic tie-breaking within the same priority**
- **Given** three `High` priority tasks exist: Task A (`due_date = 2026-12-28`), Task B (`due_date = 2026-12-24`), and Task C (no `due_date`),
- **When** priority sorting is active,
- **Then** they appear in the predictable order: **Task B**, then **Task A**, then **Task C** (earliest due date first, tasks without a due date last; if two tasks also share the same due date or both have none, lowest `task_id` comes first).

**AC-06.3 — Priority sorting works together with status filtering**
- **Given** the user filters by `Pending` **and** sorts by priority (`High` to `Low`),
- **When** the list renders,
- **Then** only `Pending` tasks are shown, ordered from `High` to `Medium` to `Low` using the tie-break rule above.

---

## AC-07: Due Date Validation *(Links to FR-08, FR-12)*

**AC-07.1 — Accept optional empty due date**
- **Given** the user leaves `due_date` blank when creating or editing a task,
- **When** the form is submitted with valid remaining fields,
- **Then** the task is saved with no due date.

**AC-07.2 — Accept today or future valid calendar date**
- **Given** today is `2026-12-22`,
- **When** the user enters `2026-12-22` (today) or `2027-01-10` (future date) in `YYYY-MM-DD` format,
- **Then** the due date is accepted and saved accurately.

**AC-07.3 — Reject malformed or impossible dates**
- **Given** the user submits a `due_date` such as `"22-12-2026"`, `"next friday"`, `"2026-02-30"`, or `"2026-13-01"`,
- **When** the browser or Flask server validates the input,
- **Then** the submission is rejected, no bad value enters SQLite, and a clear message prompts for a valid `YYYY-MM-DD` date.

**AC-07.4 — Reject past due date on new task creation**
- **Given** today is `2026-12-22`,
- **When** the user tries to create a new task with `due_date = 2026-12-21`,
- **Then** the creation is rejected, no task is saved, and a clear error message explains that a new task's due date cannot be in the past.

**AC-07.5 — Reject changing an existing due date to a new past date**
- **Given** today is `2026-12-22` and an existing task has `due_date = 2026-12-28` (or no due date),
- **When** the user edits `due_date` to `2026-12-20`,
- **Then** the edit is rejected and the previous `due_date` remains unchanged in SQLite.

---

## AC-08: Overdue Indicators *(Links to FR-09)*

**AC-08.1 — Flag open task with past due date**
- **Given** today is `2026-12-22` and a task has `due_date = 2026-12-20` and `status = Pending` or `In Progress`,
- **When** the task list is displayed,
- **Then** the task shows both a distinct visual highlight **and** a clear text label **`Overdue`**.

**AC-08.2 — Do NOT flag task due today or in the future**
- **Given** today is `2026-12-22` and a task has `due_date = 2026-12-22` (today) or `2026-12-25` (future),
- **When** the task list is displayed,
- **Then** no `Overdue` badge or highlight appears on that task.

**AC-08.3 — Do NOT flag task with no due date**
- **Given** a `Pending` or `In Progress` task has no `due_date`,
- **When** the task list is displayed,
- **Then** no `Overdue` badge or highlight appears on that task.

**AC-08.4 — Do NOT flag `Completed` task with past due date**
- **Given** today is `2026-12-22` and a task has `due_date = 2026-12-18` and `status = Completed`,
- **When** the task list is displayed,
- **Then** no `Overdue` badge appears on that task, and it is **not** counted in the `Overdue` total.

**AC-08.5 — Overdue status recalculated dynamically**
- **Given** a `Pending` task with `due_date = 2026-12-22` is not overdue on `2026-12-22`,
- **When** the local date becomes `2026-12-23` and the user loads the app,
- **Then** the task automatically displays as `Overdue` without needing any manual database update.

---

## AC-09: Progress Summary *(Links to FR-10)*

**AC-09.1 — Accurate counts and rounded completion percentage**
- **Given** SQLite stores `3` tasks: `1 Pending` (overdue), `1 In Progress` (on time), and `1 Completed`,
- **When** the Progress Summary renders,
- **Then** it displays: `Total: 3`, `Pending: 1`, `In Progress: 1`, `Completed: 1`, `Overdue: 1`, and `Completion: 33%` (formula: `round((Completed / Total) × 100)` — e.g., `1/3 → 33%`, `2/3 → 67%`).

**AC-09.2 — Safe handling when zero tasks exist**
- **Given** the SQLite database contains `0` tasks,
- **When** the Progress Summary renders,
- **Then** it displays `0` for all counts and `0%` for completion, with **no** division-by-zero error.

**AC-09.3 — Summary reflects ALL tasks regardless of active filter**
- **Given** SQLite stores `3` tasks (`1 Pending`, `1 In Progress`, `1 Completed`) and the user activates the `Completed` filter (showing only `1` row in the list),
- **When** the page renders,
- **Then** the Progress Summary still shows `Total: 3`, `Pending: 1`, `In Progress: 1`, `Completed: 1`, and `Completion: 33%`.

**AC-09.4 — Real-time recalculation after every change**
- **Given** a user creates, deletes, changes status, or clears/changes a due date on a task,
- **When** the action succeeds,
- **Then** every affected figure in the Progress Summary matches the updated SQLite state immediately (without requiring manual refresh of a separate page).

---

## AC-10: Database Persistence *(Links to FR-11, NFR-02, NFR-03)*

**AC-10.1 — Data survives browser refresh**
- **Given** the user creates a task, edits another task, updates a status, and deletes a task,
- **When** the user refreshes the browser page,
- **Then** all exact changes remain displayed.

**AC-10.2 — Data survives Flask server restart**
- **Given** the user makes task changes saved in SQLite,
- **When** the Flask server is stopped completely and started again, and the user reopens the app in the browser,
- **Then** every saved task, field value, status, `task_id`, `created_date`, and deletion matches the state before the restart.

**AC-10.3 — Safe parameterized SQLite storage**
- **Given** a user enters text containing quotes or SQL-like characters (e.g., `"Fix user's form; DROP TABLE tasks;--"`),
- **When** the task is created or edited,
- **Then** the text is stored safely as plain text via parameterized SQLite queries, no SQL error occurs, and existing tasks remain intact.

**AC-10.4 — Rejected actions leave SQLite unchanged**
- **Given** a create, edit, or status-update request fails validation,
- **When** the user refreshes the page or restarts the server,
- **Then** no invalid, partial, or corrupted record exists in SQLite.

---

## Traceability Matrix (Scope → Acceptance Criteria)

| Functional / Non-Functional Requirement | Covered By |
| --- | --- |
| `FR-01` Create Task | `AC-01.1` – `AC-01.6` |
| `FR-02` View Tasks | `AC-01.1`, `AC-05.3`, `AC-08.1` |
| `FR-03` Edit Task | `AC-02.1` – `AC-02.5` |
| `FR-04` Delete Task | `AC-03.1` – `AC-03.3` |
| `FR-05` Update Task Status | `AC-04.1` – `AC-04.5` |
| `FR-06` Filter by Status | `AC-05.1` – `AC-05.4` |
| `FR-07` Sort by Priority | `AC-06.1` – `AC-06.3` |
| `FR-08` Validate Due Dates | `AC-07.1` – `AC-07.5` |
| `FR-09` Overdue Indicators | `AC-08.1` – `AC-08.5` |
| `FR-10` Progress Summary | `AC-09.1` – `AC-09.4` |
| `FR-11` Database Persistence | `AC-10.1`, `AC-10.2` |
| `FR-12` Input Validation & Error Handling | `AC-01.4`–`AC-01.6`, `AC-02.4`–`AC-02.5`, `AC-04.5`, `AC-07.3`–`AC-07.5`, `AC-10.4` |
| `NFR-02` Reliability & Persistence | `AC-10.1`, `AC-10.2` |
| `NFR-03` Data Integrity | `AC-10.3`, `AC-10.4` |

> **Current Status:** Planning specification only. These checks will be executed manually (and/or via automated tests if added later) once the application is implemented in future weeks.
