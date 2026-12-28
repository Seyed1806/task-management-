# Database Design — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 2 — Task Fields & Page Layouts |
| **Database Engine** | **SQLite** *(local file-based database)* |
| **Proposed File Location** | `instance/tasks.db` *(already excluded by `.gitignore`)* |
| **Last Updated** | 28 December 2026 |
| **Document Status** | Draft — Design Proposal Only |
| **Database Status** | **Not Created** (no `.db` file or table exists yet) |

> **Beginner Note:** Think of a SQLite **database** as a smart local file on your computer, and a **table** as a structured spreadsheet inside it. Each **column** defines one task field, and each **row** stores one task. This document is strictly a **design proposal**—no database file has been created yet.

---

## 1. Quick SQLite Terms for Beginners

| Term | Plain-Language Meaning |
| --- | --- |
| **Table (`tasks`)** | Holds all saved task records (one row per task). |
| **Column** | One piece of information stored for every task (e.g., `title`, `priority`). |
| **Primary Key (`PK`)** | A unique ID column (`task_id`) so the database never confuses two tasks. |
| **`AUTOINCREMENT`** | Automatically gives every new task the next unused number (`1, 2, 3...`) and avoids reusing deleted IDs. |
| **`NOT NULL`** | Blocks saving a row if that column is missing (`NULL`). |
| **`DEFAULT`** | Value SQLite fills in automatically if no value is supplied. |
| **`CHECK` constraint** | A safety rule enforced by SQLite itself to reject invalid values before saving. |

---

## 2. Why a Single Table (`tasks`)?

Because the initial version is a **single-user, local-only application** with no login, user accounts, roles, categories, subtasks, or comments, **one `tasks` table** is the cleanest and most maintainable design.

- No unnecessary `users` table or foreign-key joins.
- Easy for a beginner to inspect, back up, query, and debug.
- Matches Week 1 scope (`project_scope.md`, Sections 8–9) without adding unused columns.

*(If multi-user accounts or categories are ever added in a future version beyond this project's scope, new tables like `users` or `categories` could be linked to `tasks` later.)*

---

## 3. Proposed `tasks` Table Specification

| Column Name | SQLite Data Type | Primary Key | `NOT NULL` | Default Value | Allowed Values / Constraints | Date Storage Format |
| --- | --- | --- | --- | --- | --- | --- |
| `task_id` | `INTEGER` | **Yes** *(Auto-increment)* | Yes *(implicit PK)* | Auto-generated (`1, 2, 3...`) | Unique positive integer; read-only | N/A |
| `title` | `TEXT` | No | **Yes** | None *(must supply)* | Trimmed length `1–100` chars; meaningful text* | N/A |
| `description` | `TEXT` | No | **Yes** | `''` *(empty string)* | Trimmed length `0–500` chars | N/A |
| `priority` | `TEXT` | No | **Yes** | `'Medium'` | `'High'`, `'Medium'`, `'Low'` | N/A |
| `status` | `TEXT` | No | **Yes** | `'Pending'` | `'Pending'`, `'In Progress'`, `'Completed'` | N/A |
| `created_at` | `TEXT` | No | **Yes** | Local `strftime` timestamp | Valid timestamp; read-only after insert | `YYYY-MM-DD HH:MM:SS` |
| `due_date` | `TEXT` | No | **No** *(Nullable)* | `NULL` | `NULL` or valid `YYYY-MM-DD` calendar date** | `YYYY-MM-DD` |
| `updated_at` | `TEXT` | No | **Yes** | Local `strftime` timestamp | Valid timestamp; `updated_at >= created_at` | `YYYY-MM-DD HH:MM:SS` |

*\*SQLite's built-in `CHECK` handles length and non-blank checks; Python/Flask additionally checks that `title` contains at least one letter or digit (meaningful text).*
*\*\*Python/Flask additionally enforces the Week 1/2 past-date rule (`due_date >= today` on create or when changing to a new due date, while allowing an unchanged existing overdue date to remain on edit).*

> **Important:** There is **no `is_overdue` column** in the `tasks` table. Overdue status is **calculated dynamically** when reading tasks (`due_date IS NOT NULL AND due_date < today AND status IN ('Pending', 'In Progress')`), preventing stale values after midnight.

---

## 4. Why Each Column Is Required

| Column | Why It Is Needed |
| --- | --- |
| `task_id` | Provides a permanent, unique identifier for editing, updating status, deleting the exact intended task, and tie-breaking sort order (`AC-06.2`). |
| `title` | Gives every task a mandatory, readable label across the Dashboard, Task List, forms, and delete confirmation dialog. |
| `description` | Stores optional details, steps, or notes without crowding the task headline. Using `DEFAULT ''` avoids handling both `NULL` and `""` in Python/HTML. |
| `priority` | Drives priority badges and priority sorting (`High → Medium → Low`) so urgent tasks stand out immediately. |
| `status` | Records the task's current lifecycle stage (`Pending`, `In Progress`, `Completed`) for status filters and progress summary calculations. |
| `created_at` | Preserves an immutable audit timestamp of when the task was created (evolves Week 1's `created_date`). |
| `due_date` | Supports optional deadlines, overdue detection, and earliest-due-first tie-breaking when sorting by priority. `NULL` cleanly distinguishes "no due date" from any real date. |
| `updated_at` | Tracks when a task was last modified (edits or status changes), powering the Dashboard's "Recent tasks" view and helping confirm edits saved properly. |

---

## 5. Date & Timestamp Storage Explained (Beginner-Friendly)

SQLite does **not** have separate built-in `DATE` or `DATETIME` storage classes. Instead, the recommended SQLite standard is **ISO-8601 `TEXT`**:
- **`due_date`:** `YYYY-MM-DD` (e.g., `'2027-01-04'`) — date only, because deadlines here do not require a specific hour/minute.
- **`created_at` & `updated_at`:** `YYYY-MM-DD HH:MM:SS` (e.g., `'2026-12-28 10:15:00'`) — 24-hour local clock so edits on the same day update visibly.

**Why ISO-8601 `TEXT` works so well:**
1. **Sorts correctly alphabetically:** `'2026-12-28' < '2027-01-04'` matches chronological order automatically.
2. **Unambiguous worldwide:** Unlike `04/05/2026` (April 5 or May 4?), `2026-04-05` always means April 5.
3. **Works natively with Python & HTML:** Matches Python's `datetime` formatting and the HTML `<input type="date">` value format directly.

---

## 6. Example SQL `CREATE TABLE` Proposal *(Not Executed)*

The SQL statement below is a **documented design proposal** for future implementation weeks. **No database file has been created or run.**

```sql
CREATE TABLE IF NOT EXISTS tasks (
    task_id     INTEGER PRIMARY KEY AUTOINCREMENT,
    title       TEXT    NOT NULL
                        CHECK (length(trim(title)) BETWEEN 1 AND 100),
    description TEXT    NOT NULL DEFAULT ''
                        CHECK (length(description) <= 500),
    priority    TEXT    NOT NULL DEFAULT 'Medium'
                        CHECK (priority IN ('High', 'Medium', 'Low')),
    status      TEXT    NOT NULL DEFAULT 'Pending'
                        CHECK (status IN ('Pending', 'In Progress', 'Completed')),
    created_at  TEXT    NOT NULL
                        DEFAULT (strftime('%Y-%m-%d %H:%M:%S', 'now', 'localtime')),
    due_date    TEXT    DEFAULT NULL
                        CHECK (
                            due_date IS NULL
                            OR (length(due_date) = 10 AND date(due_date) = due_date)
                        ),
    updated_at  TEXT    NOT NULL
                        DEFAULT (strftime('%Y-%m-%d %H:%M:%S', 'now', 'localtime')),
    CHECK (updated_at >= created_at)
);
```

### Design Note on `created_at` / `updated_at` on Insert & Update
- Even though SQLite has `DEFAULT` expressions as a backup, the future Flask backend will **explicitly generate one local timestamp** (e.g., `now`) and pass it to both `created_at` and `updated_at` on `INSERT` so they match identically when a task is first created.
- On every successful `UPDATE`, Flask will **leave `created_at` untouched** and set `updated_at` to the current local timestamp.

### Optional Future Indexes *(Not Required Immediately)*
For a single-user list of dozens or a few hundred tasks, SQLite queries are already nearly instant without extra indexes. If desired later, lightweight indexes could be added on `status`, `priority`, or `due_date`:

```sql
-- Optional optimization proposal (not executed)
CREATE INDEX IF NOT EXISTS idx_tasks_status ON tasks (status);
CREATE INDEX IF NOT EXISTS idx_tasks_due_date ON tasks (due_date);
```

---

## 7. Planned Query Safety & Data Persistence Practices

- **Parameterized queries only:** Future Flask code will use `?` placeholders (never string concatenation) so titles containing quotes or SQL-like characters (e.g., `"Fix user's form; DROP TABLE tasks;--"`) are stored safely as plain text (`AC-10.3`).
- **Conceptual safe pattern (for explanation only):**
  ```sql
  INSERT INTO tasks (title, description, priority, status, created_at, due_date, updated_at)
  VALUES (?, ?, ?, 'Pending', ?, ?, ?);
  ```
- **Local storage path:** Planned file `instance/tasks.db` lives outside static public folders and is already ignored by `.gitignore`, preventing accidental upload of personal task records to GitHub.
- **Manual backup:** Because SQLite stores everything in one file, backing up tasks later simply means copying `instance/tasks.db` to a safe folder while the Flask server is stopped.
- **Priority sorting note:** Alphabetical sorting would wrongly put `High`, `Low`, `Medium`. Future SQL/Python queries will map priorities explicitly (`High = 1`, `Medium = 2`, `Low = 3`), then sort by `due_date IS NULL, due_date ASC, task_id ASC` (`AC-06.2`).

---

## 8. Current Status

- **Completed in this phase:** Complete `tasks` table design, column constraints, date format rationale, and documented `CREATE TABLE` SQL proposal.
- **Not yet completed:** No `instance/tasks.db` file, initialization script, Flask database helper, or SQL tests have been created or executed.
- **Next phase:** Phase 4 — `docs/week2/page_layout_specification.md`.
