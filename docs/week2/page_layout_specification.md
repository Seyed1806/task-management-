# Page Layout Specification — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 2 — Task Fields & Page Layouts |
| **Last Updated** | 28 December 2026 |
| **Document Status** | Draft — UI/UX Design Only |
| **Implementation Status** | Not Started (no HTML, CSS, or JavaScript pages exist yet) |

> **Beginner Note:** A *page layout specification* describes **what appears on each screen**, **where it sits**, and **how the screen behaves** in different situations (empty list, errors, saved message, delete confirmation, and phone screens). Designing layouts on paper/Markdown first makes writing HTML and CSS much faster and cleaner later.

---

## 1. Shared Site Shell (Consistent Across All 3 Pages)

Every page shares a simple, clean frame so a beginner user never feels lost:

| Region | Planned Content | Behavior / Notes |
| --- | --- | --- |
| **Application Header** | Portal logo/title (**Task Management Portal**) and short subtitle (*Personal Task Tracker*) | Clicking the title navigates back to the **Dashboard** (`/`). |
| **Primary Navigation** | **`Dashboard`** (`/`), **`Task List`** (`/tasks`), and primary action button **`+ Add Task`** (`/tasks/new`) | Active page link is visually highlighted (bold + underline/accent color). |
| **Feedback Banner Area** | Optional flash/status banner right under the header | Shows **Success** (e.g., task saved/deleted) or **Error** messages (e.g., `"Task not found"`). Hidden when no message exists. |
| **Main Content Area** | Page-specific content inside a centered container (`max-width: ~1100px`) | Comfortable padding on desktop; shrinks cleanly on tablet and mobile. |
| **Simple Footer** | Project name + single-user local mode label (*Task Management Portal · Local Single-User Mode*) | Subtle, uncluttered, no fake links. |

---

## 2. Page 1 — Main Dashboard *(Planned Route: `/`)*

**Purpose:** Give the user an instant "at a glance" overview of all tasks and quick access to recent work.

| Layout Section | Components Included | Planned Data / Behavior |
| --- | --- | --- |
| **1. Header & Navigation** | Shared site shell (`Dashboard` active, `Task List`, `+ Add Task`) | Same across all pages. |
| **2. Page Heading Row** | Heading: **Dashboard** + quick button **`+ Add Task`** | Welcomes the user directly into action. |
| **3. Summary Metric Cards (5 Cards)** | **Total Tasks**, **Pending**, **In Progress**, **Completed**, **Overdue** | Calculated from **all** stored tasks in SQLite (never affected by filters). Clicking a status card can optionally jump to `/tasks` with that filter active. Overdue card uses both a warning accent color and clear **`Overdue`** text label. |
| **4. Progress Summary Panel** | Text summary (`Completed X of Y tasks — Z% complete`) + simple horizontal CSS progress bar | Formula: `round((Completed / Total) × 100)`, safely showing `0%` when `Total = 0`. *(Note: visual progress bar is paired with exact text percentage—matching open mentor question #4 in `docs/week1/assumptions.md`.)* |
| **5. Recent Tasks Section** | Compact list of up to **5 most recent tasks** ordered by `updated_at DESC, task_id DESC`, plus **`View All Tasks →`** link | Each row shows `title`, **Priority badge**, **Status badge**, `due_date` *(or `"No due date"`)*, **Overdue** indicator if applicable, and quick **Edit** link. Shows the Empty State if `0` tasks exist. |

> **Week 1 Alignment:** Dashboard counts (`Total`, `Pending`, `In Progress`, `Completed`, `Overdue`, `Completion %`) implement `FR-10` / `AC-09`.

---

## 3. Page 2 — Add / Edit Task Form *(Planned Routes: `/tasks/new` & `/tasks/<task_id>/edit`)*

**Purpose:** Provide one familiar, uncluttered form for both **creating a new task** and **editing an existing task**. Reusing one layout keeps the code simple and consistent for beginners.

### Form Mode Differences

| Aspect | Add Task Mode (`/tasks/new`) | Edit Task Mode (`/tasks/<task_id>/edit`) |
| --- | --- | --- |
| **Page Heading** | `Add New Task` | `Edit Task #ID` |
| **Read-Only Metadata** | Hidden (assigned after save) | Shows `Task ID`, `Created` (`created_at`), and `Last Updated` (`updated_at`) |
| **Status Dropdown** | Defaulted and **locked/read-only** to **`Pending`** *(helper text: "New tasks always start as Pending.")* | **Editable:** `Pending`, `In Progress`, or `Completed` (allows reopening) |
| **Primary Submit Button** | `Save Task` | `Save Changes` |

### Form Fields & Controls

| Field / Control | Planned HTML Element | Required? | Default / Pre-filled Value | Helper Text & Validation Message Area |
| --- | --- | --- | --- | --- |
| **Task Title** | `<input type="text" maxlength="100">` | **Yes** *(marked `*`)* | Blank (Add) / existing `title` (Edit) | Inline note: *"Required, 1–100 characters, meaningful text."* Error slot directly below field. |
| **Description** | `<textarea maxlength="500" rows="4">` | Optional | Blank (Add) / existing `description` (Edit) | Inline note: *"Optional, up to 500 characters."* Optional live counter (e.g., `0 / 500`). |
| **Priority Dropdown** | `<select>` (`High`, `Medium`, `Low`) | **Yes** | `Medium` (Add) / existing `priority` (Edit) | Error slot below if tampered/invalid value is sent to server. |
| **Status Dropdown** | `<select>` (`Pending`, `In Progress`, `Completed`) | **Yes** | Locked `Pending` (Add) / existing `status` (Edit) | Helper text explains new tasks start as `Pending`; on Edit, reopening a completed task reminds user that past-due tasks become Overdue again. |
| **Due Date Input** | `<input type="date">` *(YYYY-MM-DD)* | Optional | Blank (Add) / existing `due_date` (Edit) | Helper note: *"Optional. Must be today or later when adding or changing."* On Edit, an existing past due date stays intact if unchanged, with a small note explaining why. Includes a simple **`Clear date`** option/helper. |
| **Save Button** | `<button type="submit">` *(Primary style)* | Action | `Save Task` / `Save Changes` | Submits form; browser checks run first, Flask server checks run second. |
| **Cancel Button** | `<a href="...">` *(Secondary style)* | Action | Returns to `/tasks` (or Dashboard if came from there) | Leaves database completely untouched—no save occurs. |
| **Validation Error Summary** | Alert box at top of form *(shown only on error)* | Conditional | Hidden normally | Summarizes rejected fields in plain English (e.g., *"Please fix the highlighted fields below."*) while preserving all typed values. |

> **Accessibility Note:** Every input has an explicit `<label for="...">` (never relying only on placeholder text), error messages are displayed with clear text and an icon/prefix (e.g., `[Error]`), not color alone.

---

## 4. Page 3 — Task List *(Planned Route: `/tasks`)*

**Purpose:** Let the user inspect, filter, sort, update, edit, and delete all saved tasks efficiently.

| Layout Section | Components Included | Planned Behavior |
| --- | --- | --- |
| **1. Header & Navigation** | Shared site shell (`Task List` active, `Dashboard`, `+ Add Task`) | Same across all pages. |
| **2. Page Heading & Compact Summary Bar** | Heading: **All Tasks** + **`+ Add Task`** button + compact inline totals (`Total`, `Pending`, `In Progress`, `Completed`, `Overdue`, `Completion %`) | Compact summary always reflects **ALL** stored tasks, even while filtered (`AC-09.3`). |
| **3. Filter & Sort Toolbar** | **Status Filter buttons/tabs:** `All` · `Pending` · `In Progress` · `Completed`<br>**Priority Sort control:** Toggle/dropdown (`Default: Recently Updated` / `Priority: High → Low`) | Filtering never deletes or modifies tasks (`AC-05.1`). Sorting by priority uses `High → Medium → Low`, then earliest `due_date` (`NULL` last), then lowest `task_id` (`AC-06.2`). Filter and sort work together (`AC-06.3`). |
| **4. Task Items (Table on Desktop / Cards on Mobile)** | Each task displays:<br>• **Task Title** (bold heading, plain text)<br>• **Task Description** (muted body text; cleanly omitted or `"—"` if empty)<br>• **Priority Badge** (`High`, `Medium`, `Low`)<br>• **Status Badge** (`Pending`, `In Progress`, `Completed`)<br>• **Created Date** (`YYYY-MM-DD` portion of `created_at`; full timestamp in Edit screen / tooltip)<br>• **Due Date** (`YYYY-MM-DD`, or `"No due date"` if `NULL`)<br>• **Overdue Indicator** (distinct left border/tint **+** explicit **`Overdue`** text badge when `is_overdue` is true)<br>• **Edit Button** → links to `/tasks/<task_id>/edit`<br>• **Delete Button** → opens Delete Confirmation State | Every item shows all required Week 2 details cleanly without horizontal clutter. User text is HTML-escaped so special characters display safely (`AC-10.3`). |

### Badge & Indicator Visual Plan *(Accessible — Color + Text Always)*

| Badge / Indicator | Text Shown | Planned Visual Cue *(CSS)* |
| --- | --- | --- |
| Priority: High | `High` | High-contrast dark red text on soft red pill |
| Priority: Medium | `Medium` | Dark amber/brown text on soft yellow pill |
| Priority: Low | `Low` | Dark slate/green text on soft neutral/green pill |
| Status: Pending | `Pending` | Dark gray/slate text on light gray pill |
| Status: In Progress | `In Progress` | Dark blue text on soft blue pill |
| Status: Completed | `Completed` | Dark green text on soft green pill |
| Overdue Flag *(calculated)* | **`Overdue`** *(with `!` prefix)* | Crisp crimson border accent + bold red/white badge *(never shown on `Completed` or undated tasks)* |

---

## 5. Required UI States (All 5 Covered)

### 5.1 Empty State
Two distinct, friendly messages instead of a blank screen:
- **No tasks exist at all (Dashboard or Task List `All`):**
  - Message: *"You have no tasks yet. Add your first task to start tracking your progress."*
  - Action button: **`+ Add Task`**.
  - Progress Summary safely shows `0` for every count and **`0%`** (`AC-09.2`).
- **No tasks match the active status filter (e.g., `In Progress` = 0):**
  - Message: *"No `In Progress` tasks found."*
  - Action link/button: **`Show All Tasks`** (resets filter to `All`).

### 5.2 Invalid Input State *(Add / Edit Form)*
- Shown whenever browser or Flask server validation fails (blank title, `"---"` punctuation-only title, >100 char title, >500 char description, invalid priority/status, malformed/impossible date, or new past due date).
- Top summary banner lists the issue(s); each offending field gets a clear red border **and** specific plain-English inline error text directly underneath (e.g., *"Title is required and must include letters or numbers."*, *"Due date cannot be in the past for a new task."*).
- **Crucial UX rule:** Previously typed valid fields stay filled in so the user does not have to retype the whole form.
- SQLite remains **completely unchanged** (`AC-10.4`).

### 5.3 Successful Save State
- After creating, editing, updating status, or deleting a task, the user is redirected smoothly (e.g., back to `/tasks` or `/` — Post/Redirect/Get pattern so refreshing doesn't duplicate submissions!).
- A dismissible green confirmation banner appears beneath the header with a specific message:
  - Create: *"Task added successfully."*
  - Edit / status change: *"Task updated successfully."*
  - Delete: *"Task deleted permanently."*
- Summary counts and percentage immediately reflect the saved SQLite state (`AC-09.4`).

### 5.4 Delete Confirmation State
- Clicking **Delete** never removes a task right away.
- Displays a confirmation step naming the exact task:
  - Title/prompt: **"Delete task?"**
  - Body: *"Are you sure you want to delete **`<Task Title>`**? This action cannot be undone."*
  - Buttons: **`Cancel`** *(keeps task completely unchanged)* and **`Confirm Delete`** *(permanently removes from SQLite)*.
- *(Design choice note carried from Week 1 `assumptions.md` Q3: simple styled HTML/JS modal dialog is recommended for clarity, with native browser `confirm()` as a beginner fallback if preferred by mentor.)*

### 5.5 Responsive Mobile Layout *(Desktop · Tablet · Mobile)*

| Breakpoint | Screen Example | Planned Layout Adaptation |
| --- | --- | --- |
| **Desktop (`≥ 1024px`)** | Laptop / Monitor | Horizontal header nav; **5** Dashboard summary cards in one row; Task List renders as a clean multi-column table with comfortable spacing; Add/Edit Form centered at `max-width: 640px`. |
| **Tablet (`768px – 1023px`)** | iPad / Small window | Dashboard summary cards wrap into **2–3 cards per row**; Filter & Sort controls wrap cleanly onto two lines if needed; Task table remains readable without clipping. |
| **Mobile (`< 768px`)** | Phone screen | Header stacks title + navigation cleanly (wrapping links with full tap height); Dashboard cards stack **1–2 per row**; **Task List switches from table rows to vertical stacked task cards** (no awkward sideways scrolling!); Form inputs and Save/Cancel buttons span **full width (`100%`)** with generous touch targets (`≥ 44px` height). |

---

## 6. Current Status

- **Completed in this phase:** Detailed layout specs for Dashboard, Add/Edit Task Form, Task List, accessible badge plan, and all 5 UI states.
- **Not yet completed:** No HTML templates, CSS stylesheets, JavaScript code, or Flask routes have been built yet.
- **Next phase:** Phase 5 — `docs/week2/wireframes.md` (clear ASCII/Markdown wireframes for all three pages).
