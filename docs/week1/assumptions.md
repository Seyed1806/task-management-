# Assumptions — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 1 — Requirements & Planning |
| **Deadline** | 25 December 2026 |
| **Last Updated** | 22 December 2026 |
| **Document Status** | Draft — Planning Only |
| **Implementation Status** | Not Started (no application code or database exists yet) |

> **Beginner Note:** *Assumptions* are the conditions we treat as true while planning so the requirements stay clear and consistent. Writing them down helps avoid hidden misunderstandings and explains what would need to be redesigned if any condition changes in a future version.

---

## 1. Users & Access Assumptions

| ID | Assumption | Reason / Rationale | Impact if It Changes |
| --- | --- | --- | --- |
| **A-01** | **Single-user usage only:** The portal will be used by one individual on one personal computer. | Keeps the first version simple and aligned with the Week 1 objective. | Would require user accounts, data separation, and task ownership fields. |
| **A-02** | **No authentication required:** There is no signup, login, logout, password management, or role-based access control. | Authentication adds security complexity beyond the initial single-user scope. | Would require password hashing, sessions, protected Flask routes, and security testing. |
| **A-03** | **Local trusted environment:** Only the owner of the computer accesses the running Flask server (`localhost`). | Without login, safety depends on local-only access. | Would require authentication, HTTPS, and deployment hardening before exposing over a network. |

---

## 2. Storage & Persistence Assumptions

| ID | Assumption | Reason / Rationale | Impact if It Changes |
| --- | --- | --- | --- |
| **A-04** | **Local SQLite database:** All tasks will be stored in a single local SQLite file on disk. | Built into Python's standard library, requires no separate database server, ideal for beginners and single-user apps. | Switching to PostgreSQL/MySQL would require server setup, connection configs, and migration scripts. |
| **A-05** | **Persistence across restarts:** Tasks created, edited, updated, or deleted must remain saved after browser refreshes and Flask server restarts. | A task manager is not reliable if tasks disappear when the app stops. | In-memory or browser-only storage would be unacceptable for core requirements. |
| **A-06** | **Manual backups only:** Automated cloud sync or scheduled backups are not part of the planned version. | Keeps scope lightweight and local-only (`NFR-07`). | Would require backup scripts, export tools, or cloud storage integration. |
| **A-07** | **SQLite auto-generated integer IDs:** Each task receives a unique, read-only positive integer `task_id`. | Simple, reliable primary key that avoids duplicate IDs and manual numbering. | UUIDs or custom codes would be needed if merging data across multiple devices/databases. |

---

## 3. Task Data & Validation Assumptions

| ID | Assumption | Reason / Rationale | Impact if It Changes |
| --- | --- | --- | --- |
| **A-08** | **Valid task title is mandatory:** Every task must have a non-empty `title` after trimming leading/trailing spaces (proposed limit: **1–100 characters**). | Ensures every task is meaningful and readable in the task list. | Changing max length or allowing blank titles would require updating validation, UI layout, and `AC-01`/`AC-02`. |
| **A-09** | **Description is optional:** `description` may be left empty (proposed limit: **0–500 characters**). | Quick tasks often need only a short title without extra notes. | Making description mandatory or allowing long rich text would change form rules and storage display. |
| **A-10** | **Priority values are fixed:** Only **`High`**, **`Medium`**, and **`Low`** are allowed; default is **`Medium`** if not explicitly selected. | Keeps priority sorting simple, predictable, and consistent. | Adding levels (e.g., `Critical`) would require updating validation, CSS badges, sorting order, and criteria. |
| **A-11** | **Status values are fixed:** Only **`Pending`**, **`In Progress`**, and **`Completed`** are allowed; every new task starts as **`Pending`**. | Matches the Week 1 lifecycle definition cleanly. | Adding statuses (e.g., `Blocked` or `Archived`) would require updating the lifecycle diagram, filters, and summary counts. |
| **A-12** | **Due date is optional:** Users may leave `due_date` blank for tasks without a strict deadline. | Many personal tasks (e.g., reading or backlog notes) do not have a fixed due date. | Making due dates mandatory would block quick undated tasks and change `AC-07`. |
| **A-13** | **Standard date format (`YYYY-MM-DD`):** Dates are stored and validated as ISO calendar dates (`YYYY-MM-DD`). | Unambiguous across regions (unlike `04/05/2026`, which can mean April 5 or May 4) and easy for SQLite/Python sorting. | Accepting other formats would require extra parsing rules and locale handling. |
| **A-14** | **Past due date rule:** New tasks cannot be created with a past `due_date`, and changing a due date to a new past date is rejected; however, an **unchanged existing overdue date** is preserved when editing other fields. | Prevents accidental typos when adding new tasks while still letting users rename or reprioritize overdue tasks. | Allowing backdated creation would require relaxing `AC-07.4` and `AC-07.5` and clarifying user intent. |
| **A-15** | **Completed tasks remain stored and can be reopened:** Completing a task does not delete or hide it permanently, and users may reopen it to `Pending` or `In Progress`. | Preserves progress history and lets users recover from accidental clicks or follow-up work. | Auto-archiving or locking completed tasks would change the lifecycle, Progress Summary, and `AC-04.4`. |
| **A-16** | **Invalid input must be rejected:** Both browser checks and Flask server validation must reject invalid data with clear messages and leave SQLite unchanged. | Protects database integrity and prevents crashes or silently corrupted records. | Skipping server-side checks would allow bad data to enter SQLite whenever client checks are bypassed. |
| **A-17** | **Delete requires confirmation (no Undo):** Deleting a task prompts for confirmation first; once confirmed, removal is permanent. | Prevents accidental deletions without needing soft-delete/recycle-bin complexity. | Adding an Undo or Trash feature would require an extra deleted flag, restore flow, and cleanup rules. |

---

## 4. Technical Environment, Display & Sample Data Assumptions

| ID | Assumption | Reason / Rationale | Impact if It Changes |
| --- | --- | --- | --- |
| **A-18** | **Accurate local system clock:** The computer's local date is accurate when determining `created_date` and checking whether a task is `Overdue`. | No external time server or timezone service is used in a local single-user app. | Incorrect OS clock settings would produce wrong creation dates or overdue flags. |
| **A-19** | **Whole-number completion percentage:** Progress Summary computes `round((Completed / Total) × 100)` and displays `0%` when `Total = 0`. | Easy to read for beginners and avoids division-by-zero errors or long decimals like `33.3333%`. | Changing to one decimal place (e.g., `33.3%`) would require updating `AC-09.1`. |
| **A-20** | **Local development environment available later:** When coding starts in future weeks, Python, Flask, and a modern desktop browser (Chrome, Edge, or Firefox) with JavaScript enabled will be available on the user's computer. | Required to run and view the planned tech stack. | Running with JavaScript disabled would limit browser-side enhancements (server-side validation would still be required). |
| **A-21** | **Non-sensitive realistic sample data:** Week 1 sample tasks are fictional examples created strictly for planning, demonstration, and future testing—containing no personal, confidential, or company-sensitive information. | Keeps documentation safe to share with mentors and store in a repository. | Real user/company data must never be committed inside sample documentation. |

---

## 5. Open Questions to Confirm with Internship Mentor

These items currently use sensible proposed defaults and can be confirmed during the Week 1 review:

1. Are the proposed length limits (**100 characters** for `title`, **500 characters** for `description`) appropriate for Week 2 implementation?
2. Should sample tasks be manually entered during Week 2 testing, or should a small optional seed script be created later for demo resets?
3. Is confirming deletion with a standard browser prompt acceptable, or would a custom styled modal dialog be preferred in the UI design week?
4. For the `Progress Summary`, are whole-number percentages (`25%`, `33%`, `67%`) preferred, and should a visual progress bar be added later?

---

## 6. Current Status

- **Document status:** Planning assumption log only.
- **No implementation claimed:** No database schema, validation code, Flask routes, or HTML forms exist yet.
- **Next document:** `docs/week1/sample_data.md` (12 realistic, non-sensitive sample tasks aligned with these assumptions).
