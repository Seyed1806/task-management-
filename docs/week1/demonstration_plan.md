# Demonstration Plan — Task Management Portal (Week 1)

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 1 — Requirements & Planning |
| **Deadline** | 25 December 2026 |
| **Last Updated** | 22 December 2026 |
| **Document Status** | Draft — Planning Only |
| **Demo Format** | Documentation walkthrough (no live app yet) |
| **Target Duration** | ~5–7 minutes + Q&A |

> **Beginner Note:** Because Week 1 is a **planning and requirements milestone**, you are **not** demoing a finished website yet. You are walking your mentor through your written plan so they can confirm your thinking before coding begins in later weeks. Be upfront about what is *planned* versus *built*—engineers value honesty and clarity!

---

## 1. Preparation Checklist (Before Meeting Your Mentor)

Open these files in order in your editor or Markdown preview (so the Mermaid diagram in `task_lifecycle.md` renders cleanly if supported):

1. `README.md` *(project overview)*
2. `docs/week1/project_scope.md`
3. `docs/week1/task_lifecycle.md`
4. `docs/week1/acceptance_criteria.md`
5. `docs/week1/assumptions.md`
6. `docs/week1/sample_data.md`

Quick reminders:
- Have a glass of water and read calmly—there is no need to memorize every word.
- If a file does not render Mermaid diagrams visually, use the **Allowed Transitions table** in `docs/week1/task_lifecycle.md` (Section 4).
- Do **not** say *"I built..."* or *"the app already passes..."* — use *"the planned app will..."* and *"these criteria are ready to test once built."*

---

## 2. Timed 6-Part Demonstration Script

### Part 1: Introduction & Project Purpose (~45 seconds)
**Show on screen:** `README.md` or the top of `docs/week1/project_scope.md`.

**What to say (simple example script):**
> "Hi [Mentor Name], today I'm presenting my Week 1 planning milestone for the **Task Management Portal** (`AM-WEB-3M-002`). This week is strictly for requirements and planning—I have **not** written the application code or created the database yet.
>
> The purpose of the project is to build a simple, single-user web app where one person can keep all their personal tasks in one place, track progress, spot overdue deadlines, and keep everything saved locally. The planned tech stack is **HTML, CSS, and JavaScript** for the browser interface, **Python and Flask** for the server logic, and **SQLite** for local storage."

---

### Part 2: Project Scope & Single-User Limits (~1 minute)
**Show on screen:** `docs/week1/project_scope.md` — Sections 6, 8, and 9.

**What to say:**
> "In `project_scope.md`, I separated what is **in scope** from what is **out of scope**.
>
> **In scope** are core single-user features: creating, viewing, editing, and deleting tasks (with a confirmation prompt), three statuses, three priorities, status filtering, priority sorting, due date validation, overdue indicators, a progress summary, and SQLite persistence.
>
> **Out of scope** for this first version are login, registration, multiple user accounts, cloud hosting, email notifications, file attachments, subtasks, and team sharing. Keeping it single-user makes it realistic to build cleanly and safely as a beginner. I also listed the practical limitations—like no login protection and local-device-only storage—so nothing is hidden."

---

### Part 3: Task Lifecycle (~1 minute)
**Show on screen:** `docs/week1/task_lifecycle.md` — Sections 1, 2, 6, and 9.

**What to say:**
> "In `task_lifecycle.md`, every task has exactly one of three stored statuses: **`Pending`**, **`In Progress`**, or **`Completed`**. Every valid new task starts as `Pending`. From there, the user can move it to `In Progress`, mark it `Completed`, pause it back to `Pending`, or **reopen** a completed task if it was closed by mistake or needs more work.
>
> Completed tasks are **not** deleted—they stay stored in SQLite so progress stays accurate. Tasks can be edited in any status, and deleting always asks for confirmation first because there is no Undo bin in this version.
>
> One key design decision: **Overdue is NOT a fourth status.** It's calculated automatically whenever a `Pending` or `In Progress` task has a due date earlier than today. Tasks due today, tasks with no due date, and `Completed` tasks are never marked overdue."

---

### Part 4: Acceptance Criteria (~1 minute)
**Show on screen:** `docs/week1/acceptance_criteria.md` — scroll past `AC-01`–`AC-10` and end on the **Traceability Matrix**.

**What to say:**
> "In `acceptance_criteria.md`, I turned the 12 functional requirements into measurable **Given / When / Then** checks across all 10 required areas—task creation, editing, deletion, status updates, filtering, priority sorting, due date validation, overdue indicators, progress summary, and database persistence.
>
> For example:
> - Under **task creation**, *Given* I leave the title blank, *When* I submit, *Then* no task is saved and a clear error appears.
> - Under **database persistence**, *Given* I add or edit tasks, *When* I stop and restart the Flask server, *Then* all saved changes are still there.
> - Under **priority sorting**, tasks order `High → Medium → Low`, with earliest due date first as a predictable tie-breaker.
>
> At the bottom, I added a **Traceability Matrix** linking every requirement ID (`FR-01`–`FR-12`) to its acceptance criteria. All criteria are currently marked **Not Executed** because the app hasn't been built yet."

---

### Part 5: Sample Data (~1 minute)
**Show on screen:** `docs/week1/sample_data.md` — Sections 1, 2, and 4.

**What to say:**
> "In `sample_data.md`, I prepared **12 fictional, non-sensitive sample tasks** using `2026-12-22` as the reference date. None of these are loaded into a database yet—they're just realistic examples to prove our rules work.
>
> A few examples I included to cover edge cases:
> - **Task `#4`** (*Pending*, due `2026-12-20`) and **Task `#5`** (*In Progress*, due `2026-12-21`) are **Overdue**.
> - **Task `#6`** is due **today** (`2026-12-22`), so it is **not** overdue yet.
> - **Task `#11`** has **no due date**, so it is **not** overdue.
> - **Tasks `#1`, `#2`, and `#3`** are `Completed` with past due dates, showing they are **not** flagged overdue.
>
> Together, the expected Progress Summary is **12 total: 5 Pending, 4 In Progress, 3 Completed, 2 Overdue, and 25% complete**."

---

### Part 6: Expected Application Behaviour & Closing (~1 minute)
**Show on screen:** `docs/week1/assumptions.md` — Section 5 (*Open Questions*).

**What to say:**
> "Putting it all together, here is how the **planned application will behave** for a typical user:
> 1. They open the app in a local browser and see their tasks and Progress Summary.
> 2. They create a new task—invalid inputs like blank titles or past due dates are blocked with a friendly message, while valid tasks start as `Pending`.
> 3. They filter by status (for example, `Pending`) and sort by priority (`High → Medium → Low`), while the Progress Summary still reflects *all* tasks.
> 4. They move a task to `In Progress` and later `Completed`, watching the completion percentage rise and any overdue badge clear.
> 5. If they delete a task, they confirm first so nothing is lost accidentally.
> 6. When they close the browser or restart the Flask server and come back later, every saved task is still there in SQLite.
>
> Before I start Week 2, I have four quick defaults I'd love your feedback on from `assumptions.md`: the **100/500 character limits**, whether to add an optional **demo seed script** later, using a standard **confirm prompt vs. custom modal** for delete, and showing **whole-number percentages** with or without a progress bar. Thank you—I'm ready for any questions or feedback!"

---

## 3. Practice Q&A (Common Mentor Questions)

| Possible Mentor Question | Simple, Honest Answer |
| --- | --- |
| **"Did you build any part of the app yet?"** | "No. Week 1 is strictly planning and documentation. I intentionally didn't write code yet so we can confirm the scope and rules first." |
| **"Why is there no login or registration?"** | "The Week 1 scope is intentionally a simple single-user local app. Adding login and multi-user roles would add security complexity before the core task features are built." |
| **"Why isn't `Overdue` one of the task statuses?"** | "Because a task can still be `Pending` *or* `In Progress` while being late. Keeping `Overdue` as a calculated flag avoids losing track of whether work has started, and ensures completed tasks never look overdue." |
| **"If new tasks can't have past due dates, how do overdue tasks exist?"** | "They are created when their due date is today or in the future, and then calendar time moves past that date. For example, Sample Task `#4` was created on `2026-12-17` with due date `2026-12-20`, so by `2026-12-22` it's overdue." |
| **"What happens if someone tries to edit the title of an overdue task?"** | "They're allowed to edit the title, description, or priority as long as they leave the existing past due date unchanged. They're only blocked if they try to pick a *new* past due date." |
| **"What happens if someone sends invalid data by bypassing the HTML form?"** | "Validation is planned on **both** the browser side (HTML/JavaScript) and the Python/Flask server side, using parameterized SQLite queries, so invalid or unsafe input is rejected before reaching the database." |
| **"What if someone deletes a task by mistake?"** | "A confirmation prompt appears before deletion. If they confirm, it is permanently removed because there is no Undo bin in this initial version." |
| **"Why did you choose SQLite?"** | "It comes built into Python, stores everything in one local file without needing a separate database server, and is ideal for a single-user beginner project." |
| **"Will the overdue flag automatically change at midnight?"** | "Yes—because it is calculated dynamically against the computer's local date whenever tasks are loaded, no manual database update is needed." |

---

## 4. Current Status & Post-Demo Action

- **Document status:** Ready for rehearsal and mentor walkthrough.
- **No portal action taken:** Do not mark the Week 1 milestone complete or submit anything automatically.
- **After the demo:** Write down any feedback from your mentor and update the affected Week 1 docs before beginning implementation in later weeks.
