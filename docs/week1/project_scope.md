# Project Scope — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 1 — Requirements & Planning |
| **Deadline** | 25 December 2026 |
| **Last Updated** | 22 December 2026 |
| **Document Status** | Draft — Planning Only |
| **Implementation Status** | Not Started (no application code or database has been built yet) |

> **Beginner Note:** A *project scope* defines exactly what an application **will** do and what it **will not** do. Defining scope before writing code helps prevent confusion, missed requirements, and "scope creep" (trying to add too many extra features at once). Every feature described in this document represents **planned behavior** for future development weeks, not a completed feature.

---

## 1. Project Purpose

The **Task Management Portal** (`AM-WEB-3M-002`) is a planned, single-user web application that enables one individual to create, organize, track, update, and review personal tasks inside a web browser.

Its goals are to:
- Provide one simple, central place to manage daily and upcoming tasks.
- Help the user focus on important work using priority levels (`High`, `Medium`, `Low`).
- Track task progress clearly across three statuses (`Pending`, `In Progress`, `Completed`).
- Highlight missed deadlines using clear overdue indicators.
- Persist all tasks reliably on the user's computer using a local SQLite database.

---

## 2. Problem Statement

When personal tasks are tracked in scattered sticky notes, chat messages, spreadsheets, or memory, it becomes easy to:
- Lose sight of which tasks are most urgent or important.
- Miss deadlines because overdue tasks are not clearly highlighted.
- Forget whether a task has not started, is currently in progress, or is already finished.
- Lose task lists accidentally when closing a browser tab or restarting a computer.

The Task Management Portal is planned to solve these problems with a clean, structured, persistent task list that requires minimal effort to use.

---

## 3. Target User

The initial version targets **one individual user** (such as a student, intern, or working professional) running the application locally on a personal computer to manage their own tasks.

- There is **no** team sharing, manager view, or multi-user account system in this version.
- The user interacts with the application through a standard desktop web browser.

---

## 4. Planned Technology Stack

No code has been written yet. The following technologies are planned for later implementation weeks:

| Layer | Planned Technology | Plain-Language Role |
| --- | --- | --- |
| Structure | **HTML** | Defines the page content (forms, buttons, task lists, headings). |
| Styling | **CSS** | Controls layout, colors, spacing, and visual badges (e.g., overdue highlight). |
| Interactivity | **JavaScript** | Handles smooth browser-side actions such as confirmation prompts, instant UI updates, and basic input checks. |
| Backend Server | **Python** | Main programming language for application logic and validation rules. |
| Web Framework | **Flask** | Connects the browser to Python logic, processes requests, and serves pages/data. |
| Database | **SQLite** | Lightweight local file-based database that stores tasks permanently on disk. |

---

## 5. Main Features (High-Level Overview)

When built in later weeks, the planned application will support:
1. Creating tasks with a title, optional description, priority, and optional due date.
2. Viewing all saved tasks in a clear, readable list.
3. Editing existing task details.
4. Deleting unwanted tasks after a confirmation prompt.
5. Moving tasks between `Pending`, `In Progress`, and `Completed` (including reopening completed tasks).
6. Filtering the task list by status.
7. Sorting tasks by priority (`High`, `Medium`, `Low`).
8. Validating due dates and flagging overdue tasks clearly.
9. Showing a simple progress summary (counts and completion percentage).
10. Saving all tasks in a local SQLite database so data persists across restarts.

---

## 6. Functional Requirements

*Functional requirements* describe the specific actions the planned application must perform. Each requirement has an ID so it can be linked directly to Week 1 acceptance criteria.

| ID | Requirement | Planned Behavior |
| --- | --- | --- |
| **FR-01** | **Create Task** | Allow the user to create a task with a mandatory non-empty `title`, optional `description`, `priority` (`High`, `Medium`, or `Low`; default `Medium`), and optional `due_date`. Automatically assign a unique `task_id`, set `created_date` to the current local date, and set initial `status` to `Pending`. |
| **FR-02** | **View Tasks** | Display saved tasks with their `task_id`, `title`, `description` (if present), `priority`, `status`, `created_date`, `due_date` (if set), and overdue indicator (if applicable). Show a clear empty-state message when no tasks exist or match a filter. |
| **FR-03** | **Edit Task** | Allow the user to edit a task's `title`, `description`, `priority`, and `due_date`. Apply the same validation rules as creation, except an existing unchanged past `due_date` may be kept so other fields can still be edited. |
| **FR-04** | **Delete Task** | Ask the user for confirmation before deleting a task. If confirmed, permanently remove the task from the UI and SQLite database; if cancelled, keep the task unchanged. |
| **FR-05** | **Update Task Status** | Allow the user to change a task's status among `Pending`, `In Progress`, and `Completed`, including reopening a `Completed` task back to `Pending` or `In Progress`. |
| **FR-06** | **Filter by Status** | Allow the user to view `All` tasks or filter the list to only `Pending`, `In Progress`, or `Completed` tasks. Filtering must not delete or modify stored tasks. |
| **FR-07** | **Sort by Priority** | Allow the user to sort tasks by priority (`High` → `Medium` → `Low`, with optional reverse ordering if added later). Tasks with the same priority should appear in a predictable order (e.g., earliest due date first, tasks without a due date last). |
| **FR-08** | **Validate Due Dates** | Accept optional due dates in valid `YYYY-MM-DD` calendar format. Reject malformed or impossible dates (e.g., `2026-02-30`). Reject past dates when creating a new task or when changing a due date to a new past date. |
| **FR-09** | **Overdue Indicators** | Visually and textually mark any task as **Overdue** when its `status` is `Pending` or `In Progress` and its `due_date` is earlier than the current local date. Never mark `Completed` tasks or tasks with no `due_date` as overdue. |
| **FR-10** | **Progress Summary** | Display a summary computed from all stored tasks (not just the currently filtered view), including total tasks, `Pending` count, `In Progress` count, `Completed` count, `Overdue` count, and completion percentage (`Completed / Total × 100`, or `0%` when total is `0`). |
| **FR-11** | **Database Persistence** | Store all tasks in a local SQLite database file so that creating, editing, updating status, or deleting a task persists across page refreshes and Flask server restarts. |
| **FR-12** | **Input Validation & Error Handling** | Reject invalid inputs (such as blank titles, whitespace-only titles, invalid priority values, invalid status values, invalid dates, or inputs exceeding planned length limits) on both the browser and Python/Flask server, showing clear error messages without crashing or saving bad records. |

> **Proposed Defaults Note:** Suggested length limits (e.g., `title` max 100 characters, `description` max 500 characters) and additional rules are documented formally in `docs/week1/assumptions.md` and checked in `docs/week1/acceptance_criteria.md`.

---

## 7. Non-Functional Requirements

*Non-functional requirements* describe how well the planned application should operate (its quality characteristics).

| ID | Category | Planned Standard | How It Can Be Checked Later |
| --- | --- | --- | --- |
| **NFR-01** | **Usability** | Clean, beginner-friendly interface with clear labels, readable text, obvious buttons, and helpful error/empty-state messages. | Manual walkthrough with a first-time user or mentor. |
| **NFR-02** | **Reliability & Persistence** | Saved changes must not be lost after refreshing the browser or stopping and restarting the Flask server. | Create/edit/delete tasks, restart server, confirm data matches. |
| **NFR-03** | **Data Integrity** | Invalid inputs must be blocked on both client (JavaScript/HTML) and server (Python/Flask) before reaching SQLite. SQLite queries must use parameterized statements to prevent malformed queries or SQL injection. | Submit empty/invalid forms and inspect database contents. |
| **NFR-04** | **Performance** | Typical personal task lists (e.g., up to a few hundred tasks) should load, filter, sort, and update quickly on a standard laptop with no noticeable delay (target: under ~1–2 seconds locally). | Manual testing with a populated local SQLite database. |
| **NFR-05** | **Maintainability** | Simple, modular, readable code using only the planned stack (HTML, CSS, JavaScript, Python, Flask, SQLite), with clear folder structure and documentation. | Code review of project structure and readability. |
| **NFR-06** | **Browser Compatibility** | Planned to work properly in current desktop versions of Google Chrome, Microsoft Edge, and Mozilla Firefox. | Open and test core flows in available modern browsers. |
| **NFR-07** | **Local Privacy** | All task data remains inside a local SQLite file on the user's machine; no external analytics, cloud storage, or third-party APIs are required. | Verify app runs locally with no external data transmission. |

---

## 8. In-Scope vs. Out-of-Scope

Defining both lists clearly keeps this project realistic for a single-user beginner build.

| In-Scope (Planned for This Project) | Out-of-Scope (Excluded from Current Version) |
| --- | --- |
| Single-user local web application | User registration, login, logout, or password reset |
| Full task CRUD (Create, Read, Update, Delete with confirmation) | Multiple user accounts, user roles, or admin panels |
| Three statuses: `Pending`, `In Progress`, `Completed` (reopening allowed) | Task assignment, team sharing, or real-time collaboration |
| Three priorities: `High`, `Medium`, `Low` | Cloud deployment, public hosting, or mobile native apps |
| Status filtering and priority sorting | Email, SMS, desktop, or mobile push notifications |
| Due date validation and overdue indicators (badge + text) | File attachments, comments, subtasks, tags, or categories |
| Simple progress summary across all tasks | Recurring tasks, calendar views, or Gantt/chart dashboards |
| Local SQLite persistence and clear validation errors | External API integrations or automatic cloud sync/backup |

> **Why keep Out-of-Scope items out?** Features like authentication, notifications, and cloud hosting add significant security and infrastructure complexity. Completing a reliable single-user core first is standard engineering practice; extra features can always be considered in a future version.

---

## 9. Single-User Application Limitations

Because the application is intentionally designed for one local user without accounts, the following limitations apply:

| Limitation | Reason | Practical Impact |
| --- | --- | --- |
| **No login or access control** | Authentication is out of scope for the initial version. | Anyone with access to the computer while the app is running can view, edit, or delete all tasks. |
| **No multi-user separation** | No user accounts or ownership fields exist. | All tasks live in one shared list; tasks cannot be assigned to different people. |
| **Single local device only** | SQLite stores data in a local file on one computer. | Opening a different computer or phone will not automatically display these tasks. |
| **Limited concurrent writes** | SQLite is ideal for one user, not heavy simultaneous traffic. | The app is not intended to serve many people editing tasks at the same time over the internet. |
| **Manual backups only** | No cloud sync or automated backup service is planned. | If the local SQLite database file is deleted or corrupted, tasks are lost unless backed up manually. |
| **Relies on local system clock** | Overdue checks compare `due_date` to the computer's current local date. | If the computer's date/time is set incorrectly, overdue indicators will be inaccurate. |

---

## 10. Current Status & Planning Boundary

- **Completed in this step:** Project scope definition (`docs/week1/project_scope.md`).
- **Not yet completed:** Remaining Week 1 planning documents, application source code, SQLite database creation, automated/manual testing, and deployment.
- **No portal actions taken:** Nothing has been marked complete or submitted on the Anti-Matrix portal.

---

## 11. Week 1 Documentation Plan

The complete Week 1 documentation set will consist of:
- `docs/week1/project_scope.md` *(this document)*
- `docs/week1/task_lifecycle.md` *(next)*
- `docs/week1/acceptance_criteria.md`
- `docs/week1/assumptions.md`
- `docs/week1/sample_data.md`
- `docs/week1/demonstration_plan.md`
- `README.md`
