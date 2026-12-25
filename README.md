# Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Current Milestone** | Week 1 — Requirements & Planning |
| **Week 1 Deadline** | 25 December 2026 |
| **Last Updated** | 22 December 2026 |
| **Current Status** | **Planning Only — Application Not Built Yet** |

---

## Overview

The **Task Management Portal** (`AM-WEB-3M-002`) is a planned, single-user web application that helps one person organize, track, update, and review personal tasks in one place using a web browser.

This repository currently contains **Week 1 planning and requirements documentation only**. The goal of Week 1 is to clearly define the project scope, task lifecycle, measurable acceptance criteria, assumptions, sample tasks, and demonstration plan *before* writing any application code.

---

## Current Project Status

| Area | Status | Notes |
| --- | --- | --- |
| Week 1 planning documentation | **Drafted** | All 6 files under `docs/week1/` and this `README.md` are created and awaiting final review. |
| Frontend (HTML / CSS / JavaScript) | **Not Started** | Planned for future implementation weeks. |
| Backend (Python / Flask) | **Not Started** | Planned for future implementation weeks. |
| Database (SQLite) | **Not Started** | Conceptual columns only are documented in `sample_data.md`. |
| Automated / manual test execution | **Not Executed** | Acceptance criteria are defined in `acceptance_criteria.md` for future testing. |
| Company portal checklist / submission | **Not Submitted** | No portal items have been marked complete or submitted automatically. |

---

## Planned Technology Stack

No code has been implemented yet. The following stack is planned for later weeks:

| Layer | Technology | Role |
| --- | --- | --- |
| Structure | **HTML** | Page layout, forms, headings, and task list content. |
| Styling | **CSS** | Colors, spacing, badges, and overdue highlights. |
| Interactivity | **JavaScript** | Confirmation prompts, smooth UI updates, and basic client-side checks. |
| Backend | **Python** | Application logic, validation, and date/progress calculations. |
| Web Framework | **Flask** | Routes requests between the browser, Python logic, and SQLite. |
| Database | **SQLite** | Local file-based database for persistent task storage. |

---

## Implemented vs. Planned Features

### Currently Completed (Week 1)
- Project scope and functional/non-functional requirements documentation (`docs/week1/project_scope.md`).
- Task lifecycle definition with Mermaid diagram and overdue rules (`docs/week1/task_lifecycle.md`).
- Measurable Given/When/Then acceptance criteria (`docs/week1/acceptance_criteria.md`).
- Planning assumptions and open mentor questions (`docs/week1/assumptions.md`).
- 12 fictional, non-sensitive sample tasks (`docs/week1/sample_data.md`).
- Beginner-friendly mentor demonstration plan (`docs/week1/demonstration_plan.md`).
- Project `.gitignore` to exclude virtual environments, caches, `.env` secrets, local SQLite databases, and temporary files.

### Planned for Future Weeks *(Not Implemented Yet)*
- Creating, viewing, editing, and deleting tasks (with delete confirmation).
- Moving tasks among `Pending`, `In Progress`, and `Completed` (including reopening).
- Status filtering, priority sorting (`High` → `Medium` → `Low`), and due date validation.
- Dynamic `Overdue` indicators and real-time Progress Summary.
- Local SQLite persistence with browser-side and Flask server-side validation.

---

## Key Week 1 Design Decisions

- **Single-user, local-only scope:** No login, registration, user roles, or cloud hosting in the initial version.
- **Three stored statuses:** `Pending`, `In Progress`, and `Completed` (completed tasks stay stored and can be reopened).
- **Overdue is calculated, not stored:** Any `Pending` or `In Progress` task with `due_date < today` displays an `Overdue` indicator; `Completed` and undated tasks are never overdue.
- **Three priority levels:** `High`, `Medium` (default), and `Low`.
- **Optional due date (`YYYY-MM-DD`):** Invalid or past dates are rejected on new task creation or when changing a due date to a new past value; an unchanged existing overdue date is preserved when editing other fields.
- **Safe deletion:** Confirmation prompt required before permanent removal (no Undo / Recycle Bin in this version).
- **Both client and server validation:** Invalid input must be rejected cleanly without corrupting SQLite data.

---

## Project Folder Structure

```text
task management portal/
├── .gitignore
├── README.md
└── docs/
    └── week1/
        ├── project_scope.md
        ├── task_lifecycle.md
        ├── acceptance_criteria.md
        ├── assumptions.md
        ├── sample_data.md
        └── demonstration_plan.md
```

---

## Week 1 Documentation

| Document | Purpose |
| --- | --- |
| [project_scope.md](docs/week1/project_scope.md) | Project purpose, problem statement, target user, functional (`FR-01`–`FR-12`) and non-functional (`NFR-01`–`NFR-07`) requirements, in-scope vs. out-of-scope boundaries, and single-user limitations. |
| [task_lifecycle.md](docs/week1/task_lifecycle.md) | Definitions of `Pending`, `In Progress`, and `Completed`; Mermaid lifecycle diagram; allowed transitions; reopening, edit, delete, and overdue rules. |
| [acceptance_criteria.md](docs/week1/acceptance_criteria.md) | Measurable **Given / When / Then** criteria (`AC-01`–`AC-10`) across all 10 required areas, marked **Not Executed**, with a requirement traceability matrix. |
| [assumptions.md](docs/week1/assumptions.md) | 21 documented planning assumptions (`A-01`–`A-21`), rationale, impact if changed, and 4 open questions for mentor review. |
| [sample_data.md](docs/week1/sample_data.md) | 12 realistic, fictional, non-sensitive sample tasks (`2026-12-22` reference date), expected Progress Summary (`25%`), edge cases, priority-sorted order examples, and conceptual SQLite table mapping. |
| [demonstration_plan.md](docs/week1/demonstration_plan.md) | Beginner-friendly 5–7 minute walkthrough script, preparation checklist, and practice Q&A for the mentor review. |

---

## Installation, Setup & Execution

Because Week 1 is a documentation and planning milestone, **there is no application to install or run yet**, and `requirements.txt` has intentionally not been created yet (no Python packages are installed or imported yet).

### Viewing Week 1 Documentation (Available Now)
1. Open this folder in VS Code (or any Markdown viewer).
2. Review the six files under `docs/week1/` using the links above.
3. For a guided walkthrough of the whole plan, open `docs/week1/demonstration_plan.md`.

### Planned Setup & Execution *(Future Implementation Weeks)*
Once Python/Flask development begins, this section will be updated with exact verified commands for:
1. Creating and activating a local virtual environment (`.venv`).
2. Installing dependencies from `requirements.txt` (including `Flask`).
3. Initializing the local SQLite database file (ignored by `.gitignore`).
4. Starting the local Flask development server and opening the app in a desktop browser.

---

## Week 1 Official Objective Covered

- Define task lifecycle, acceptance criteria, and simple single-user scope.
- Document project scope, acceptance criteria, assumptions, proposed sample data, and how the result will be demonstrated.

*(Final submission and checklist updates on the Anti-Matrix company portal must be completed manually by the intern after review.)*
