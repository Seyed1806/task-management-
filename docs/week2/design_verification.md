# Design Verification — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 2 — Task Fields & Page Layouts |
| **Reference Date** | **`2026-12-28`** |
| **Last Updated** | 28 December 2026 |
| **Document Status** | Draft — **Design Review Only** |
| **Runtime Test Status** | **NOT EXECUTED** (no application code or SQLite database exists yet) |

> **Important Distinction (Design Verification vs. Runtime Testing):**
> - **Design Verification** *(done here)*: Checking our written rules, SQLite `CHECK` constraints, page layouts, and sample records **on paper** to catch logic gaps or contradictions *before* writing code.
> - **Runtime Application Testing** *(not done yet)*: Running actual Python, Flask, HTML/JS, and SQLite code in a browser to prove the finished app behaves correctly. **Zero runtime tests have been executed or passed.**

---

## 1. Verification of Representative Inputs (10 Required Cases + 4 Extra Edge Cases)

*Reference date assumed for date checks: **`today = 2026-12-28`**.*

| ID | Scenario | Input | Rule Checked *(Week 1 & 2)* | Expected Result *(When Built)* | Actual Verification Status |
| --- | --- | --- | --- | --- | --- |
| **DV-01** | **Valid task title** | `title = "  Draft wireframe sketches  "` *(on Create)* | `title` required, trimmed, 1–100 chars, meaningful text (`AC-01.1`, `AC-01.3`) | **Accepted.** Outer spaces trimmed to `"Draft wireframe sketches"`. Saved as `Pending` with auto `task_id`, `created_at`, and matching `updated_at`. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-02** | **Empty task title** *(plus whitespace & punctuation-only)* | Case A: `""`<br>Case B: `"   "`<br>Case C: `"---"` | `title` non-empty & meaningful (`AC-01.4`; `task_field_specification.md` §3.2) | **Rejected.** No row inserted; inline error shown (*"Title is required and must contain letters or numbers."*). Note: SQLite `CHECK` blocks Cases A & B; Flask server validation blocks all three including Case C. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-03** | **Valid priority** | `priority = "High"` *(also `"Medium"`, `"Low"`, or omitted on Create)* | Exact enum `High` / `Medium` / `Low`; default `Medium` (`AC-01.2`) | **Accepted.** Stored verbatim; omitted selector defaults to `"Medium"`. Badge displays matching text + style. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-04** | **Invalid priority** | `priority = "Urgent"` *(or `"high"` / `""` sent directly to server)* | Server enum check + SQLite `CHECK` (`AC-01.6`) | **Rejected.** Blocked by Flask server and SQLite `CHECK` constraint; no row inserted/updated; clear error returned. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-05** | **Valid status** | Create: default/locked `"Pending"`<br>Edit: `"In Progress"` or `"Completed"` *(or reopen to `"Pending"`)* | Lifecycle & enum rules (`FR-01`, `FR-05`, `AC-04.1`–`AC-04.4`) | **Accepted.** New tasks start as `"Pending"`; edits update `status` and refresh `updated_at`. Summary counts & completion `%` recalculate. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-06** | **Invalid status** | `status = "Overdue"` *(or `"Archived"` / `"Done"` sent to server)* | Server enum check + SQLite `CHECK` (`AC-04.5`) | **Rejected.** `Overdue` is a calculated indicator, **not** a stored status. Stored value stays unchanged; error returned. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-07** | **Valid due date** | Case A: `due_date = "2026-12-28"` *(today)*<br>Case B: `due_date = "2027-01-08"` *(future)* | Valid `YYYY-MM-DD`, `>= today` on Create/change (`AC-07.2`) | **Accepted.** Stored as ISO `TEXT`. Neither case is flagged `Overdue` on `2026-12-28` (see sample `#6`, `#12`). | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-08** | **Invalid due date** | Case A: `"28-12-2026"` *(wrong format)*<br>Case B: `"2026-02-30"` *(impossible date)*<br>Case C: `"2026-12-20"` *(past date on Create or new Edit)* | Format + real calendar check + past-date rule (`AC-07.3`–`AC-07.5`) | **Rejected.** Blocked by Flask `datetime.strptime` (and SQLite `date()` check for A & B; Flask checks past-date rule for C). Database unchanged; clear error shown. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-09** | **Missing optional due date** | `due_date = ""` *(left blank on Create or cleared on Edit)* | Optional `due_date` (`AC-07.1`, `AC-02.2`, `AC-08.3`) | **Accepted.** Stored as `NULL` in SQLite; UI displays `"No due date"`; **never** marked `Overdue` (see sample `#10`, `#11`). | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-10** | **Overdue task example** | Sample `#4`: `status = "Pending"`, `due_date = "2026-12-24"`<br>Sample `#5`: `status = "In Progress"`, `due_date = "2026-12-26"`<br>Contrast `#3`: `status = "Completed"`, `due_date = "2026-12-21"` | Dynamic overdue formula (`due_date < today` AND open status) (`AC-08.1`, `AC-08.4`) | **Flagged `Overdue` for `#4` & `#5` only** (`2` overdue total). `#3` (`Completed`) and `#6` (due today `2026-12-28`) are **NOT** flagged `Overdue`. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-11** *(Extra)* | **Length limit overflow** | `title` = 101 chars **or** `description` = 501 chars | Length limits (`A-08`, `A-09`, `AC-01.5`) | **Rejected.** Blocked by `maxlength` (browser), Flask server length check, and SQLite `CHECK`. Clear message states max length. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-12** *(Extra)* | **Edit non-date field on overdue task** | On `#4` (`due_date = "2026-12-24"`), edit `title` only, keep `due_date = "2026-12-24"` | Unchanged overdue date rule (`AC-02.3`) | **Accepted.** New `title` saves, `updated_at` refreshes, `created_at` and `due_date` stay unchanged, `Overdue` remains active. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-13** *(Extra)* | **Tampered read-only fields** | Edit request attempts to change `task_id` or `created_at` | Read-only system fields (`AC-02.1`; `task_field_specification.md` §3.1, §3.6) | **Ignored / Protected.** Flask `UPDATE` query never sets `task_id` or `created_at`; only editable fields + auto `updated_at` change. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |
| **DV-14** *(Extra)* | **Quotes / HTML / SQL-like input** | `title = "Fix user's <tag>; DROP TABLE tasks;--"` | Parameterized SQL + Jinja2 escaping (`AC-10.3`) | **Stored & displayed safely as plain text.** No SQL error, no script execution, existing rows unaffected. | **Design Reviewed** *(Consistent)* · Runtime: *Not Executed* |

---

## 2. Design Audit of the 12 Sample Records (`docs/week2/sample_records.md`)

Manual paper review verifying every record against the proposed `tasks` table constraints:

| Constraint / Rule | Checked Against Sample Records `#1`–`#12` | Result |
| --- | --- | --- |
| Unique positive integer `task_id` | IDs are `1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12` (no duplicates, all `>= 1`) | **Consistent (design review)** |
| `title` non-empty, meaningful, `1–100` chars | All 12 titles contain letters/digits and are 20–27 chars long | **Consistent (design review)** |
| `description` optional, `0–500` chars | All 12 descriptions are 66–78 chars long | **Consistent (design review)** |
| `priority` in `('High', 'Medium', 'Low')` | `5 High`, `4 Medium`, `3 Low` (total `12`) | **Consistent (design review)** |
| `status` in `('Pending', 'In Progress', 'Completed')` | `5 Pending`, `3 In Progress`, `4 Completed` (total `12`) | **Consistent (design review)** |
| `created_at` & `updated_at` valid `YYYY-MM-DD HH:MM:SS` | All 12 match exact format and are `<= 2026-12-28 13:30:00` | **Consistent (design review)** |
| `updated_at >= created_at` | Verified across all 12 rows (`#6`, `#8`, `#9`, `#11` equal; `#1`–`#5`, `#7`, `#10`, `#12` strictly later) | **Consistent (design review)** |
| `due_date` is `NULL` or valid `YYYY-MM-DD` | `#10` & `#11` are `NULL`; other 10 are valid real calendar dates (`date(created_at) <= due_date`) | **Consistent (design review)** |
| `Overdue` count & `Completion %` match wireframes | `Overdue = 2` (`#4`, `#5`); `Completion = round((4 / 12) × 100) = 33%` | **Consistent (design review)** |

---

## 3. Small Design Gaps Noted for Future Coding *(Honest Review)*

Checking the design caught **3 tiny implementation details** to keep in mind when coding begins in future weeks:
1. **`title` meaningful-text rule:** SQLite's built-in `CHECK (length(trim(title)) BETWEEN 1 AND 100)` cannot check "at least one letter or digit" on its own—so **Flask server validation** (`validators.py`) *must* enforce that rule (e.g., `any(ch.isalnum() for ch in trimmed_title)`).
2. **Same-day `due_date` on Edit vs. Create:** `datetime.strptime` + date comparison handles `"past date"` strictly using local `date.today()`, matching the computer's clock (`A-18`).
3. **Browser vs. server message consistency:** Because native HTML5 validation bubbles look different across browsers, keeping inline server-rendered error messages ensures every user sees clear, consistent plain-English guidance even if client checks are bypassed.

---

## 4. Current Status

- **Completed in this phase:** Paper/design verification of 14 scenarios (`DV-01`–`DV-14`) and full constraint audit of all 12 sample records.
- **Not yet executed:** **No** Python, Flask, HTML/JS, or SQLite runtime tests exist or have been executed yet.
- **Next phase:** Phase 9 — Update `README.md` with Week 2 progress (preserving all Week 1 content intact).
