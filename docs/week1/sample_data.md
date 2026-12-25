# Sample Data — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 1 — Requirements & Planning |
| **Deadline** | 25 December 2026 |
| **Reference Date ("Today")** | **`2026-12-22`** |
| **Last Updated** | 22 December 2026 |
| **Document Status** | Draft — Planning Only |
| **Database Status** | **Not Loaded** (no SQLite database has been created yet) |

> **Beginner Note:** This file provides **12 realistic, fictional, non-sensitive sample tasks** to illustrate how the planned portal will look and behave. Because the overdue rule depends on "today's date," all overdue checks below use **`2026-12-22`** as the reference date. On later dates, additional open sample tasks will naturally become overdue as calendar time passes.
>
> **Note on Past Due Dates:** Tasks `#4` and `#5` have due dates before `2026-12-22` because they were created *earlier* (`2026-12-17` and `2026-12-18`) when their due dates were still in the future. That matches the rule in `AC-07.4` (new tasks cannot be created with past due dates, but existing tasks can become overdue over time).

---

## 1. Proposed Sample Tasks (12 Records)

| Task ID | Title | Description | Priority | Status | Created Date | Due Date | Overdue on `2026-12-22`? |
| ---: | --- | --- | --- | --- | --- | --- | --- |
| `1` | Set up Python virtual environment | Install Python 3 and create an isolated virtual environment for the upcoming Flask build. | `High` | `Completed` | `2026-12-10` | `2026-12-14` | No *(Completed)* |
| `2` | Read Week 1 project brief | Review Anti-Matrix requirements for AM-WEB-3M-002 and note the key deliverables. | `High` | `Completed` | `2026-12-15` | `2026-12-17` | No *(Completed)* |
| `3` | Explore Flask and SQLite basics | Read introductory tutorials covering basic Flask routes and local SQLite tables. | `Medium` | `Completed` | `2026-12-16` | `2026-12-20` | No *(Completed)* |
| `4` | Finalize Week 1 project scope notes | Double-check in-scope and out-of-scope boundaries before the mentor review. | `High` | `Pending` | `2026-12-17` | `2026-12-20` | **Yes — Overdue** |
| `5` | Review HTML form accessibility basics | Study labels, required inputs, and clear error message placement for task forms. | `Medium` | `In Progress` | `2026-12-18` | `2026-12-21` | **Yes — Overdue** |
| `6` | Prepare mentor Q&A notes | List questions about Week 2 database schema design and Flask project folder layout. | `High` | `In Progress` | `2026-12-20` | `2026-12-22` | No *(Due today)* |
| `7` | Proofread acceptance criteria scenarios | Check that every Given/When/Then test matches the functional requirements table. | `High` | `In Progress` | `2026-12-20` | `2026-12-24` | No *(Future)* |
| `8` | Rehearse Week 1 demonstration script | Practice explaining scope, lifecycle, and sample tasks clearly in about five minutes. | `Medium` | `Pending` | `2026-12-21` | `2026-12-25` | No *(Future — Deadline)* |
| `9` | Organize project documentation folders | Verify that all six Week 1 Markdown files and README are stored in the expected paths. | `Low` | `Pending` | `2026-12-21` | `2026-12-24` | No *(Future)* |
| `10` | Sketch homepage layout on paper | Draw a rough wireframe showing the progress summary, status filters, and task list. | `Medium` | `Pending` | `2026-12-22` | `2026-12-28` | No *(Future)* |
| `11` | Plan local SQLite backup routine | Write a short note explaining how to copy the local database file for manual backups. | `Low` | `Pending` | `2026-12-22` | *(None)* | No *(No due date)* |
| `12` | Explore CSS badges and color contrast | Compare readable badge styles for High, Medium, and Low priorities and overdue alerts. | `Low` | `In Progress` | `2026-12-21` | `2026-12-29` | No *(Future)* |

*(Safety check: All 12 entries are fictional planning/learning examples containing no personal, confidential, or sensitive information. Every title is under 100 characters, and every description is under 500 characters.)*

---

## 2. Expected Progress Summary *(Reference Date: `2026-12-22`)*

If these 12 sample tasks were loaded into the planned application, the Progress Summary (`FR-10` / `AC-09`) would display:

| Summary Metric | Expected Value | Tasks Included |
| --- | --- | --- |
| **Total Tasks** | **`12`** | `#1` – `#12` |
| **Pending** | **`5`** | `#4`, `#8`, `#9`, `#10`, `#11` |
| **In Progress** | **`4`** | `#5`, `#6`, `#7`, `#12` |
| **Completed** | **`3`** | `#1`, `#2`, `#3` |
| **Overdue** *(open & past due)* | **`2`** | `#4` (`Pending`), `#5` (`In Progress`) |
| **Completion Percentage** | **`25%`** | `round((3 / 12) × 100) = 25%` |

**Priority Breakdown (for verification):**
- **`High`:** `5` tasks (`#1`, `#2`, `#4`, `#6`, `#7`)
- **`Medium`:** `4` tasks (`#3`, `#5`, `#8`, `#10`)
- **`Low`:** `3` tasks (`#9`, `#11`, `#12`)

---

## 3. Edge Cases Demonstrated by This Dataset

| Edge Case | Sample Task ID(s) | Why It Matters |
| --- | --- | --- |
| **Overdue `Pending` task** | `#4` | Verifies `AC-08.1` (not started + past due → `Overdue`). |
| **Overdue `In Progress` task** | `#5` | Verifies `AC-08.1` (started + past due → `Overdue`). |
| **Task due today** | `#6` (`2026-12-22`) | Verifies `AC-08.2` (due today is **not** overdue). |
| **Task with future due date** | `#7`, `#8`, `#9`, `#10`, `#12` | Verifies `AC-08.2` (future dates are **not** overdue). |
| **Task with no due date** | `#11` | Verifies `AC-07.1` & `AC-08.3` (optional date, never overdue). |
| **`Completed` task with past due date** | `#1`, `#2`, `#3` | Verifies `AC-08.4` (`Completed` tasks are **never** overdue). |
| **All three priorities & statuses represented** | `#1` – `#12` | Verifies filtering (`AC-05`) and sorting (`AC-06`). |

---

## 4. Expected Ordering Examples

### A. Filter: `All` + Sort: Priority (`High` → `Medium` → `Low`)
Using the tie-breaker from `AC-06.2` *(earliest `due_date` first, no `due_date` last, then lowest `task_id`)*:

1. `#1` — `High` (`2026-12-14`, `Completed`)
2. `#2` — `High` (`2026-12-17`, `Completed`)
3. `#4` — `High` (`2026-12-20`, `Pending`, **Overdue**)
4. `#6` — `High` (`2026-12-22`, `In Progress`)
5. `#7` — `High` (`2026-12-24`, `In Progress`)
6. `#3` — `Medium` (`2026-12-20`, `Completed`)
7. `#5` — `Medium` (`2026-12-21`, `In Progress`, **Overdue**)
8. `#8` — `Medium` (`2026-12-25`, `Pending`)
9. `#10` — `Medium` (`2026-12-28`, `Pending`)
10. `#9` — `Low` (`2026-12-24`, `Pending`)
11. `#12` — `Low` (`2026-12-29`, `In Progress`)
12. `#11` — `Low` *(No due date, `Pending`)*

### B. Filter: `Pending` + Sort: Priority (`High` → `Medium` → `Low`)
1. `#4` — `High` (`2026-12-20`, **Overdue**)
2. `#8` — `Medium` (`2026-12-25`)
3. `#10` — `Medium` (`2026-12-28`)
4. `#9` — `Low` (`2026-12-24`)
5. `#11` — `Low` *(No due date)*

*(Meanwhile, the Progress Summary still shows `Total: 12`, `Pending: 5`, `In Progress: 4`, `Completed: 3`, `Overdue: 2`, `Completion: 25%` per `AC-09.3`.)*

---

## 5. Conceptual SQLite Table Mapping *(Planning Preview Only)*

No SQLite database file or schema script has been created yet. This table simply previews how each sample task field is planned to map to a future `tasks` table:

| Column Name | Planned Type | Planned Constraint / Rule | Example (`#4`) |
| --- | --- | --- | --- |
| `task_id` | `INTEGER` | Primary key, auto-increment | `4` |
| `title` | `TEXT` | `NOT NULL`, trimmed, 1–100 chars | `Finalize Week 1 project scope notes` |
| `description` | `TEXT` | Optional (default empty), 0–500 chars | `Double-check in-scope...` |
| `priority` | `TEXT` | `NOT NULL`, check in (`High`, `Medium`, `Low`), default `Medium` | `High` |
| `status` | `TEXT` | `NOT NULL`, check in (`Pending`, `In Progress`, `Completed`), default `Pending` | `Pending` |
| `created_date` | `TEXT` | `NOT NULL`, `YYYY-MM-DD` | `2026-12-17` |
| `due_date` | `TEXT` | Nullable (`NULL` if empty), `YYYY-MM-DD` | `2026-12-20` |

> **Remember:** `Overdue` is **not** stored as a database column—it is calculated dynamically whenever tasks are read, using today's date (`task_lifecycle.md`, Section 9).

---

## 6. Current Status

- **Document status:** Proposed sample data only (not loaded into any app or database).
- **Next document:** `docs/week1/demonstration_plan.md` (a beginner-friendly walkthrough script to present Week 1 to your internship mentor).
