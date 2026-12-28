# Representative Sample Records — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 2 — Task Fields & Page Layouts |
| **Reference Date / Time** | **`2026-12-28 13:30:00`** (`today = 2026-12-28`) |
| **Last Updated** | 28 December 2026 |
| **Document Status** | Draft — Proposed Sample Data Only |
| **Database Status** | **Not Loaded** (no SQLite database exists yet) |

> **Beginner Note:** These **12 fictional, non-sensitive sample records** use all **8 Week 2 fields** (`task_id`, `title`, `description`, `priority`, `status`, `created_at`, `due_date`, `updated_at`) plus the calculated `Overdue?` indicator. They align directly with the counts and Recent Tasks shown in `docs/week2/wireframes.md`.
>
> **Note on Past Due Dates:** Records `#4` and `#5` have `due_date` earlier than `2026-12-28` because they were originally created earlier (`2026-12-19` and `2026-12-20`) when those deadlines were still in the future. All records satisfy `date(created_at) <= due_date` (when set) and `created_at <= updated_at <= 2026-12-28 13:30:00`.
>
> **Relationship to Week 1:** This dataset updates the Week 1 planning sample (`docs/week1/sample_data.md`, reference date `2026-12-22`, 7 fields) to the Week 2 8-field structure (`created_at` + `updated_at`) and current reference date (`2026-12-28`). Week 1's original file is preserved untouched.

---

## 1. Sample Task Records Table (12 Records)

| `task_id` | `title` | `description` | `priority` | `status` | `created_at` | `due_date` | `updated_at` | Overdue? *(calc.)* |
| ---: | --- | --- | --- | --- | --- | --- | --- | --- |
| `1` | Install Python setup | Install Python 3 and set up a local virtual environment for future Flask work. | `High` | `Completed` | `2026-12-10 09:30:00` | `2026-12-14` | `2026-12-13 16:45:00` | No *(Completed)* |
| `2` | Read Week 1 project brief | Review Anti-Matrix brief for AM-WEB-3M-002 and summarize the core goals. | `High` | `Completed` | `2026-12-15 10:00:00` | `2026-12-18` | `2026-12-17 15:20:00` | No *(Completed)* |
| `3` | Organize Week 1 doc folders | Create docs/week1 files and confirm README links resolve properly. | `Low` | `Completed` | `2026-12-16 11:15:00` | `2026-12-21` | `2026-12-20 17:00:00` | No *(Completed)* |
| `4` | Finalize scope notes | Double-check Week 2 boundaries and single-user limits before mentor review. | `High` | `Pending` | `2026-12-19 09:45:00` | `2026-12-24` | `2026-12-26 16:00:00` | **Yes — Overdue** |
| `5` | Study form validation | Check HTML labels, required checks, and clear inline error message wording. | `Medium` | `In Progress` | `2026-12-20 14:10:00` | `2026-12-26` | `2026-12-27 11:30:00` | **Yes — Overdue** |
| `6` | Prepare mentor Q&A list | Write down questions about Flask routing, validation, and SQLite backups. | `High` | `Pending` | `2026-12-22 10:20:00` | `2026-12-28` | `2026-12-22 10:20:00` | No *(Due today)* |
| `7` | Verify Week 2 field rules | Walk through valid and invalid sample inputs for all 8 task fields. | `Medium` | `In Progress` | `2026-12-23 09:00:00` | `2026-12-30` | `2026-12-28 09:15:00` | No *(Future)* |
| `8` | Review Week 2 SQL schema | Double-check CHECK constraints and ISO date columns in database_design.md. | `High` | `Pending` | `2026-12-23 13:05:00` | `2027-01-02` | `2026-12-23 13:05:00` | No *(Future)* |
| `9` | Test responsive card design | Review mobile stacked card breakpoints against Week 2 layout guidelines. | `Medium` | `Pending` | `2026-12-24 15:40:00` | `2027-01-05` | `2026-12-24 15:40:00` | No *(Future)* |
| `10` | Review Git ignore rules | Verify .gitignore blocks virtual environments, .env secrets, and SQLite files. | `Low` | `Completed` | `2026-12-18 12:00:00` | `NULL` | `2026-12-22 18:10:00` | No *(Completed, no date)* |
| `11` | Document backup notes | Explain how to copy the local SQLite file safely for manual backups. | `Low` | `Pending` | `2026-12-28 10:00:00` | `NULL` | `2026-12-28 10:00:00` | No *(No due date)* |
| `12` | Draft wireframe sketches | Create ASCII wireframes for Dashboard, Add/Edit Form, and Task List screens. | `Medium` | `In Progress` | `2026-12-28 11:30:00` | `2027-01-08` | `2026-12-28 12:45:00` | No *(Future)* |

*(Safety check: All 12 records are fictional learning/project examples with no personal or confidential information. Every `title` is 20–27 characters, and every `description` is 66–78 characters—well within the 100/500 limits.)*

---

## 2. Expected Summary Metrics *(Matches Dashboard Wireframe)*

| Metric | Expected Count / Value | Included `task_id`(s) |
| --- | --- | --- |
| **Total Tasks** | **`12`** | `1` – `12` |
| **Pending** | **`5`** | `4`, `6`, `8`, `9`, `11` |
| **In Progress** | **`3`** | `5`, `7`, `12` |
| **Completed** | **`4`** | `1`, `2`, `3`, `10` |
| **Overdue** *(open & past due)* | **`2`** | `4` (`Pending`), `5` (`In Progress`) |
| **Completion Percentage** | **`33%`** | `round((4 / 12) × 100) = 33%` |

**Priority Breakdown:**
- **`High`:** `5` tasks (`1`, `2`, `4`, `6`, `8`)
- **`Medium`:** `4` tasks (`5`, `7`, `9`, `12`)
- **`Low`:** `3` tasks (`3`, `10`, `11`)

---

## 3. Required Category Coverage Check

| Category Required | Example `task_id`(s) | Notes |
| --- | --- | --- |
| **High-priority `Pending` tasks** | `#4` *(overdue)*, `#6` *(due today)*, `#8` *(future)* | Covers all 3 date cases for `High` + `Pending`. |
| **Medium-priority `In Progress` tasks** | `#5` *(overdue)*, `#7` *(future)*, `#12` *(future)* | Shows active edits via `updated_at > created_at`. |
| **Low-priority `Completed` tasks** | `#3` *(past due date)*, `#10` *(no due date)* | Confirms neither is flagged `Overdue`. |
| **Overdue tasks** | `#4` (`Pending`), `#5` (`In Progress`) | Covers both open statuses with `due_date < 2026-12-28`. |
| **Tasks without due dates (`NULL`)** | `#10` (`Completed`), `#11` (`Pending`) | Demonstrates optional `due_date` handling and `task_id` tie-breaking. |
| **Same-day edit (`updated_at > created_at`)** | `#7`, `#12` | Shows why `YYYY-MM-DD HH:MM:SS` captures same-day edits clearly. |

---

## 4. Expected View Previews

### A. Dashboard — Recent 5 Tasks (`updated_at DESC, task_id DESC`)
Matches `docs/week2/wireframes.md` Section 1:
1. `#12` — **Draft wireframe sketches** (`Medium`, `In Progress`, `2027-01-08`) — `updated_at: 2026-12-28 12:45:00`
2. `#11` — **Document backup notes** (`Low`, `Pending`, `No date`) — `updated_at: 2026-12-28 10:00:00`
3. `#7` — **Verify Week 2 field rules** (`Medium`, `In Progress`, `2026-12-30`) — `updated_at: 2026-12-28 09:15:00`
4. `#5` — **Study form validation** (`Medium`, `In Progress`, `2026-12-26`, **`Overdue`**) — `updated_at: 2026-12-27 11:30:00`
5. `#4` — **Finalize scope notes** (`High`, `Pending`, `2026-12-24`, **`Overdue`**) — `updated_at: 2026-12-26 16:00:00`

### B. Task List — Filter: `All` + Sort: Priority (`High → Medium → Low`)
Tie-breaker: earliest `due_date` first, `NULL` last, then lowest `task_id`:
1. `#1` — `High` (`2026-12-14`, `Completed`)
2. `#2` — `High` (`2026-12-18`, `Completed`)
3. `#4` — `High` (`2026-12-24`, `Pending`, **`Overdue`**)
4. `#6` — `High` (`2026-12-28`, `Pending`, due today)
5. `#8` — `High` (`2027-01-02`, `Pending`)
6. `#5` — `Medium` (`2026-12-26`, `In Progress`, **`Overdue`**)
7. `#7` — `Medium` (`2026-12-30`, `In Progress`)
8. `#9` — `Medium` (`2027-01-05`, `Pending`)
9. `#12` — `Medium` (`2027-01-08`, `In Progress`)
10. `#3` — `Low` (`2026-12-21`, `Completed`)
11. `#10` — `Low` (`NULL`, `Completed` — *comes before `#11` because `10 < 11`*)
12. `#11` — `Low` (`NULL`, `Pending`)

---

## 5. Current Status

- **Document status:** Proposed representative records only — **not** inserted into any database yet.
- **Next phase:** Phase 8 — `docs/week2/design_verification.md`.
