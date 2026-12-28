# Task Field Specification — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 2 — Task Fields & Page Layouts |
| **Reference Date** | `2026-12-28` |
| **Last Updated** | 28 December 2026 |
| **Document Status** | Draft — Design Specification Only |
| **Implementation Status** | Not Started (no application code or database exists yet) |

> **Beginner Note:** Think of a *task field specification* as the blueprint for every piece of information one task holds—like labels on a form and columns in a spreadsheet. Defining these rules **before** coding ensures the HTML form, Python/Flask server, and SQLite database all agree on what valid data looks like.

---

## 1. Week 1 → Week 2 Field Alignment *(No Contradictions)*

Week 1 defined 7 core fields. Week 2 refines the specification to **8 fields** while keeping all Week 1 behavior intact:

| Week 1 Field | Week 2 Field | Change & Reason |
| --- | --- | --- |
| `task_id` | `task_id` | Unchanged — unique auto-generated integer primary key. |
| `title` | `title` | Unchanged core rule (1–100 chars trimmed); explicitly clarified to require meaningful text (at least one letter or digit). |
| `description` | `description` | Unchanged — optional text (0–500 chars trimmed). |
| `priority` | `priority` | Unchanged — `High`, `Medium` *(default)*, `Low`. |
| `status` | `status` | Unchanged — `Pending` *(default on create)*, `In Progress`, `Completed`. |
| `created_date` (`YYYY-MM-DD`) | **`created_at`** (`YYYY-MM-DD HH:MM:SS`) | **Renamed & upgraded to timestamp** — keeps the creation date and adds time (`HH:MM:SS`) so tasks created on the same day can be tracked accurately. The UI can display just the date portion (`YYYY-MM-DD`) where space is tight. |
| `due_date` (`YYYY-MM-DD`) | `due_date` | Unchanged — optional date-only value (`YYYY-MM-DD`). |
| *(not tracked)* | **`updated_at`** (`YYYY-MM-DD HH:MM:SS`) | **New Week 2 field** — automatically records when a task was last edited or had its status changed, so edits made on the same day are clearly reflected. |

---

## 2. Quick Reference Table (All 8 Task Fields)

| # | Field Name | Data Type *(Conceptual / SQLite)* | Required? | Default Value | User-Editable? | Format / Allowed Values |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | `task_id` | Integer / `INTEGER` | **Yes** *(system)* | Auto-increment (`1, 2, 3...`) | No *(read-only)* | Unique positive integer |
| 2 | `title` | String / `TEXT` | **Yes** | None *(must enter)* | Yes | Trimmed, 1–100 chars, meaningful text |
| 3 | `description` | String / `TEXT` | Optional | `""` *(empty string)* | Yes | Trimmed, 0–500 chars |
| 4 | `priority` | Enum String / `TEXT` | **Yes** | `Medium` | Yes | `High`, `Medium`, `Low` |
| 5 | `status` | Enum String / `TEXT` | **Yes** | `Pending` | On Edit only* | `Pending`, `In Progress`, `Completed` |
| 6 | `created_at` | Timestamp String / `TEXT` | **Yes** *(system)* | Current local date & time | No *(read-only)* | `YYYY-MM-DD HH:MM:SS` |
| 7 | `due_date` | Date String / `TEXT` | Optional | `NULL` *(none)* | Yes | `YYYY-MM-DD` (valid calendar date) |
| 8 | `updated_at` | Timestamp String / `TEXT` | **Yes** *(system)* | Same as `created_at` on create | No *(auto-updated)* | `YYYY-MM-DD HH:MM:SS` |

*\*Add Form rule (aligned with Week 1 `FR-01` / `AC-01.1`): every **new** task starts as `Pending`. On the **Add Task** form, the status field defaults to `Pending` (locked/read-only); on the **Edit Task** form, the user can change status to `Pending`, `In Progress`, or `Completed` (including reopening completed tasks).*

---

## 3. Detailed Field Specifications

### 3.1 `task_id`
- **Field name:** `task_id`
- **Data type:** Positive Integer (`int` in Python / `INTEGER` in SQLite)
- **Required or optional:** Required (generated automatically by SQLite)
- **Default value:** Auto-increment integer (`1`, `2`, `3`, …)
- **Validation rules:**
  - Must be unique across the entire `tasks` table (Primary Key).
  - Must be a positive integer (`>= 1`).
  - Read-only; users cannot type or edit `task_id`.
  - Requests referencing a nonexistent or non-integer `task_id` (e.g., `9999` or `"abc"`) must fail gracefully with a clear `"Task not found"` message instead of crashing.
- **Example value:** `4`
- **Purpose:** Uniquely identifies each task so editing, updating status, deleting, and tie-breaking during sorting always target the exact right record.

### 3.2 `title`
- **Field name:** `title`
- **Data type:** String (`str` in Python / `TEXT` in SQLite)
- **Required or optional:** **Required**
- **Default value:** None (user must provide a value)
- **Validation rules:**
  - Leading and trailing spaces are trimmed before checking and saving (e.g., `"  Buy notebook  "` → `"Buy notebook"`).
  - Cannot be empty (`""`) or whitespace-only (`"   "`).
  - Must contain **meaningful text**: at least one letter or number (for example, `"---"` or `"!!!"` is rejected).
  - Length must be **1 to 100 characters** after trimming (aligned with Week 1 `A-08` and `AC-01.5`).
  - Stored safely via parameterized SQLite queries so quotes or SQL-like text cannot break the database (`AC-10.3`).
- **Example value:** `"Finalize Week 2 page wireframes"`
- **Purpose:** Gives each task a short, clear headline shown on the Dashboard, Task List, delete confirmation prompt, and forms.

### 3.3 `description`
- **Field name:** `description`
- **Data type:** String (`str` in Python / `TEXT` in SQLite)
- **Required or optional:** Optional
- **Default value:** `""` (empty string)
- **Validation rules:**
  - Leading and trailing spaces are trimmed before saving.
  - May be left blank (`""`).
  - Maximum length is **500 characters** after trimming (aligned with Week 1 `A-09` and `AC-01.5`).
  - Stored safely as plain text via parameterized SQLite queries; HTML tags entered by the user must be escaped when displayed so they render as text, never executable scripts.
- **Example value:** `"Sketch ASCII layouts for Dashboard, Add/Edit Form, and Task List."`
- **Purpose:** Lets the user add extra context, checklist notes, or reminders without cluttering the short task title.

### 3.4 `priority`
- **Field name:** `priority`
- **Data type:** Controlled String / Enum (`str` in Python / `TEXT` in SQLite)
- **Required or optional:** Required (defaults automatically if unchanged)
- **Default value:** `Medium`
- **Validation rules:**
  - Must match **exact** permitted values (case-sensitive on server storage):
    - `High`
    - `Medium`
    - `Low`
  - Any other value (e.g., `"Urgent"`, `"Critical"`, `"1"`, or `""`) is rejected on the Flask server with a clear error message.
- **Example value:** `"High"`
- **Purpose:** Helps the user focus on urgent/important work first, powers the **Priority Badge**, and drives **Priority Sorting** (`High → Medium → Low`).

### 3.5 `status`
- **Field name:** `status`
- **Data type:** Controlled String / Enum (`str` in Python / `TEXT` in SQLite)
- **Required or optional:** Required (assigned automatically on creation)
- **Default value:** `Pending`
- **Validation rules:**
  - Must match **exact** permitted values (case-sensitive on server storage):
    - `Pending` — saved, work not started yet.
    - `In Progress` — work is currently underway.
    - `Completed` — finished, kept in storage, never marked overdue, can be reopened.
  - On **task creation**, `status` is always set to `Pending` (`FR-01` / `AC-01.1`), even if a tampered request tries to send another value.
  - On **task editing / status update**, any of the three permitted values is allowed (including reopening `Completed` → `Pending` or `In Progress`).
  - Any other value (e.g., `"Overdue"`, `"Done"`, `"Archived"`) is **rejected** by the Flask server.
- **Example value:** `"In Progress"`
- **Purpose:** Tracks where a task sits in the Week 1 task lifecycle, powers **Status Filtering**, and drives **Progress Summary** counts and completion percentage.

### 3.6 `created_at`
- **Field name:** `created_at`
- **Data type:** ISO Timestamp String (`str` in Python / `TEXT` in SQLite)
- **Required or optional:** Required (generated automatically by the server)
- **Default value:** Current local system timestamp (`YYYY-MM-DD HH:MM:SS`)
- **Validation rules:**
  - Format must be valid `YYYY-MM-DD HH:MM:SS` (24-hour local clock).
  - Generated automatically when a new task is created.
  - **Immutable (read-only):** Must never change when a task is edited, reopened, or updated.
  - Cannot be supplied or overwritten by user form input.
- **Example value:** `"2026-12-28 10:15:00"`
- **Purpose:** Records exactly when the task entered the system (evolves Week 1's `created_date`). The Task List may display the date portion (`2026-12-28`) for cleanliness while keeping the full timestamp in storage.

### 3.7 `due_date`
- **Field name:** `due_date`
- **Data type:** ISO Date String or Empty/Null (`str | None` in Python / `TEXT NULL` in SQLite)
- **Required or optional:** **Optional**
- **Default value:** `NULL` (no due date)
- **Validation rules:**
  - If left blank (`""` or omitted), store as `NULL`.
  - When provided, must be a real calendar date strictly in **`YYYY-MM-DD`** format (reject `"28-12-2026"`, `"next Monday"`, `"2026-02-30"`, `"2026-13-01"`).
  - **On new task creation:** `due_date` must be **today or in the future** (`due_date >= today`, matching `AC-07.4`).
  - **On editing an existing task:**
    - Clearing `due_date` is allowed (sets it to `NULL`, removing any overdue indicator).
    - Changing `due_date` to a **new** value requires `due_date >= today` (`AC-07.5`).
    - Keeping an **existing past `due_date` unchanged** is allowed so users can edit title, description, priority, or status on an overdue task without being blocked (`AC-02.3`).
- **Example value:** `"2027-01-04"` *(or `NULL` when no deadline is set)*
- **Purpose:** Tracks optional deadlines and powers **Overdue Indicators** and tie-breaking during **Priority Sorting** (earliest due date first, `NULL` last).

### 3.8 `updated_at`
- **Field name:** `updated_at`
- **Data type:** ISO Timestamp String (`str` in Python / `TEXT` in SQLite)
- **Required or optional:** Required (managed automatically by the server)
- **Default value:** Equal to `created_at` when the task is first created
- **Validation rules:**
  - Format must be valid `YYYY-MM-DD HH:MM:SS` (24-hour local clock).
  - Automatically refreshed to the current local timestamp whenever a task's `title`, `description`, `priority`, `status`, or `due_date` is successfully modified.
  - Must **not** change when an edit fails validation or when a user simply views, filters, or sorts tasks.
  - Must always satisfy `updated_at >= created_at`.
  - Read-only; cannot be manually entered by the user.
- **Example value:** `"2026-12-28 14:40:22"`
- **Purpose:** Lets the user see when a task was last modified and supports displaying "Recent tasks" accurately on the Dashboard.

---

## 4. Permitted Values Summary

| Field | Permitted Values | Default |
| --- | --- | --- |
| `priority` | `High`, `Medium`, `Low` | `Medium` |
| `status` | `Pending`, `In Progress`, `Completed` | `Pending` |

---

## 5. How Overdue Tasks Are Identified *(Calculated Indicator)*

**`Overdue` is NOT a task status and NOT a database column.** It is a **dynamic calculated indicator** computed whenever tasks are loaded or summarized, using the computer's current local date (`today`):

```text
is_overdue = (due_date IS NOT NULL)
             AND (due_date < today)
             AND (status IN ("Pending", "In Progress"))
```

### Worked Examples *(Assuming Reference Date `today = 2026-12-28`)*

| Task Status | `due_date` | `is_overdue` | Explanation |
| --- | --- | --- | --- |
| `Pending` | `2026-12-24` | **`True` (Overdue)** | Open task and due date is before `2026-12-28`. |
| `In Progress` | `2026-12-27` | **`True` (Overdue)** | Still open and due date passed yesterday. |
| `Pending` | `2026-12-28` | `False` | Due **today** is still on time until `2026-12-29`. |
| `In Progress` | `2027-01-04` | `False` | Due date is in the future. |
| `Pending` | `NULL` *(none)* | `False` | Tasks without a due date cannot be overdue. |
| `Completed` | `2026-12-20` | `False` | Completed tasks are **never** marked overdue. |

> **Why calculate `is_overdue` instead of storing it?** If you stored an `is_overdue` column in SQLite, it would go stale every midnight unless a background job updated every row. Calculating it live from `due_date`, `status`, and `today` guarantees it is always accurate—even right after reopening a `Completed` past-due task!

---

## 6. Validation Execution Layers *(Planned)*

When implemented in future weeks, validation will run in **two places**:
1. **Browser (HTML5 + JavaScript):** Instant beginner-friendly feedback (e.g., `required`, `maxlength`, date picker, clear inline message).
2. **Server (Python + Flask):** The **source of truth** — re-checks every rule above (trimming, meaningful text, lengths, allowed enums, calendar date validity, past-date rule, read-only fields) because browser checks can always be bypassed.

*(SQLite `CHECK` and `NOT NULL` constraints documented in `docs/week2/database_design.md` provide a final safety net at the database layer.)*

---

## 7. Current Status

- **Completed in this phase:** Complete specification of all 8 task fields, permitted values, validation rules, Week 1 alignment, and dynamic overdue rule.
- **Not yet completed:** SQLite database creation, Flask backend code, HTML forms, or runtime validation tests.
- **Next phase:** Phase 3 — `docs/week2/database_design.md`.
