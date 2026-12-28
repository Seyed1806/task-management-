# Implementation Decisions — Task Management Portal

| Field | Details |
| --- | --- |
| **Project Name** | Task Management Portal |
| **Company** | Anti-Matrix |
| **Project ID** | `AM-WEB-3M-002` |
| **Milestone** | Week 2 — Task Fields & Page Layouts |
| **Last Updated** | 28 December 2026 |
| **Document Status** | Draft — Architecture & Planning Only |
| **Implementation Status** | Not Started (no application code or database exists yet) |

> **Beginner Note:** An *implementation decision record* explains **why** we chose specific tools and **how** the parts of the app will talk to each other *before* we write code. Writing this down prevents messy code and avoids adding unnecessary tools that make a beginner project harder to understand.

---

## 1. High-Level Planned Architecture

```mermaid
flowchart LR
    Browser["Web Browser\n(HTML + CSS + JavaScript)"]
    Flask["Python + Flask Server\n(Routes, Validation, Logic)"]
    DB["Local SQLite File\n(instance/tasks.db)"]

    Browser -- "HTTP GET / POST\n(pages, filters, form data)" --> Flask
    Flask -- "Rendered HTML\n(Jinja2 templates + flash messages)" --> Browser
    Flask -- "Parameterized SQL\n(INSERT / SELECT / UPDATE / DELETE)" --> DB
    DB -- "Saved task rows" --> Flask
```

*(Everything runs locally on one computer—no cloud servers, external APIs, or separate database servers.)*

---

## 2. Technology Choices & Why They Were Selected

Only the **6 approved technologies** are used (plus standard built-in helpers inside Python and Flask—no extra frameworks, frontend libraries, or ORMs):

| Technology | Role in This Project | Why It Was Selected | What We Intentionally Avoided |
| --- | --- | --- | --- |
| **HTML** | Page structure, semantic headings, navigation, accessible forms, tables/cards. | Core building block of every web page; simple, fast, works in all browsers. | Complex single-page app (SPA) bundlers. |
| **CSS** | Colors, spacing, badges, overdue highlights, and responsive desktop/tablet/mobile layouts (Flexbox & Grid + media queries). | Clean control over styling with zero extra downloads; teaches real CSS fundamentals. | Heavy CSS frameworks or build tools. |
| **JavaScript** | Helpful frontend interactions: delete confirmation modal/prompt, character counter (`0 / 500`), clearing due date button, dismissing banners, and basic instant input checks. | Light progressive enhancement keeps the UI smooth and beginner-friendly without complicating architecture. | React, Vue, Angular, or Node.js build pipelines. |
| **Python + Flask** | Backend web server: URL routing, input validation, dynamic overdue calculation, Progress Summary math, flash messages, and rendering HTML templates via Flask's built-in **Jinja2** engine. | Beginner-friendly Python syntax, minimal boilerplate, explicit routes, easy to debug locally. | Heavy frameworks (e.g., Django) or unnecessary REST API complexity. |
| **SQLite** *(via Python's built-in `sqlite3`)* | Local file-based persistent database (`instance/tasks.db`) storing the single `tasks` table. | Zero setup (ships inside Python), reliable disk persistence, ideal for single-user workloads. | External DB servers (PostgreSQL/MySQL) or complex ORMs (SQLAlchemy). |

---

## 3. How the Frontend Communicates with Flask

We will use **server-rendered HTML with standard HTTP `GET` and `POST` requests** (the classic, beginner-friendly Flask pattern):

- **Loading pages & filtering/sorting (`GET`):**
  - Example: clicking the **Pending** filter and sorting by priority opens `/tasks?status=Pending&sort=priority`.
  - Query parameters are clean, bookmarkable, and read safely by Flask with fallback defaults (`All` / `recent`).
- **Submitting forms & making changes (`POST`):**
  - Creating, editing, and deleting tasks use `POST` requests so sensitive actions never happen accidentally by visiting a URL or refreshing a link.
  - On **Delete**, a button inside a `<form method="POST">` sends the delete request only **after** the user confirms in the prompt/modal.
- **Post / Redirect / Get (PRG) pattern:**
  - After a successful `POST` (create, edit, or delete), Flask stores a short one-time **flash message** (e.g., *"Task added successfully."*), redirects (`302`) to a `GET` page (such as `/tasks`), and renders the updated data from SQLite.
  - *Why this matters:* If the user hits **Refresh**, the browser refreshes the safe `GET` page instead of accidentally creating a duplicate task!
- **Validation error response:**
  - If a `POST` fails validation, Flask **re-renders the form directly** with the error banner, field-level error messages, and the user's previously typed valid values still filled in.

### Planned Flask Routes Table *(Not Implemented Yet)*

| Method | Planned URL | Purpose |
| --- | --- | --- |
| `GET` | `/` | **Main Dashboard:** 5 summary counts, Progress Summary, recent 5 tasks. |
| `GET` | `/tasks` | **Task List:** all tasks with optional `?status=...&sort=...` query filters. |
| `GET`, `POST` | `/tasks/new` | **Add Task Form:** display empty form (`GET`); validate & insert task (`POST`). |
| `GET`, `POST` | `/tasks/<int:task_id>/edit` | **Edit Task Form:** display pre-filled task (`GET`); validate & update task (`POST`). |
| `POST` | `/tasks/<int:task_id>/delete` | **Delete Task:** permanently delete task after confirmation and redirect with flash message. |

*(Using `<int:task_id>` tells Flask to accept only valid integer IDs; invalid IDs or missing rows return a clean `"Task not found"` message instead of crashing.)*

---

## 4. How Flask Communicates with SQLite

- **Module:** Python's standard-library **`sqlite3`** module (no extra `pip` package needed).
- **Database file path:** `instance/tasks.db` (created inside Flask's standard `instance/` folder, which is already ignored by `.gitignore`).
- **Simple helper functions** (e.g., in a planned `database.py` file) keep SQL neatly separated from route logic:
  - Opening a connection with `row_factory = sqlite3.Row` so templates can read readable column names like `task["title"]` instead of confusing index numbers like `task[1]`.
  - Initializing the `tasks` table safely using `CREATE TABLE IF NOT EXISTS ...`.
  - Always using **parameterized queries (`?` placeholders)** — never Python f-strings or string concatenation — to prevent SQL syntax errors and SQL injection (`AC-10.3`).
  - Committing (`conn.commit()`) only after valid writes and always closing the connection properly (`with` block or `finally`).

---

## 5. How Input Validation Works (3-Layer Defense)

| Layer | Technology | What It Checks | Why It Exists |
| --- | --- | --- | --- |
| **Layer 1: Browser** | HTML5 attributes (`required`, `maxlength`, `type="date"`) + lightweight JavaScript | Empty title, max length, valid picker date, clear button, delete confirmation. | Instant, friendly feedback before sending a request. |
| **Layer 2: Server *(Source of Truth)*** | Python / Flask validation helper | Trims whitespace; checks meaningful title (1–100 chars, ≥1 letter/digit); description ≤500 chars; exact enum values (`High`/`Medium`/`Low` and `Pending`/`In Progress`/`Completed`); calendar date validity (`datetime.strptime`); `due_date >= today` on create or changed date (while preserving unchanged overdue dates on edit); locks `status='Pending'` on create and keeps `task_id`/`created_at` read-only. | Browser checks can always be bypassed; the server protects the database every single time. |
| **Layer 3: Database *(Safety Net)*** | SQLite `NOT NULL`, `PRIMARY KEY`, and `CHECK` constraints | Prevents bad types, invalid enums, out-of-range lengths, malformed date text, or `updated_at < created_at`. | Last line of defense so corrupted rows can never enter `tasks`. |

**On any validation failure:** No `INSERT`, `UPDATE`, or `DELETE` runs, SQLite remains unchanged (`AC-10.4`), and the user sees plain-English messages explaining what to fix.

---

## 6. How Data Is Stored & Retrieved (End-to-End Flows)

- **Create (`POST /tasks/new`):**
  1. Flask reads form fields, trims `title`/`description`, defaults `priority` to `'Medium'` if omitted, and forces `status = 'Pending'`.
  2. Validation helper checks every rule. If valid, Flask generates one local timestamp `now = YYYY-MM-DD HH:MM:SS` for **both** `created_at` and `updated_at`, converts blank `due_date` to `None` (`NULL`).
  3. Runs parameterized `INSERT INTO tasks ...`, commits, flashes *"Task added successfully."*, and redirects to `/tasks`.
- **Read / Dashboard / Task List (`GET /`, `GET /tasks`):**
  1. Fetches **all** rows (or computes SQL aggregate counts) to build the **Progress Summary** (`Total`, `Pending`, `In Progress`, `Completed`, `Overdue`, `Completion %`)—ensuring summary counts always reflect every stored task even when filtered (`AC-09.3`).
  2. Computes `is_overdue` dynamically in Python against `date.today()` (`due_date IS NOT NULL AND due_date < today AND status IN ('Pending', 'In Progress')`).
  3. **Dashboard** selects up to 5 recent tasks ordered by `updated_at DESC, task_id DESC`.
  4. **Task List** applies optional `status` filter and optional priority sort (`CASE priority WHEN 'High' THEN 1 WHEN 'Medium' THEN 2 WHEN 'Low' THEN 3 END, due_date IS NULL, due_date ASC, task_id ASC` — avoiding the alphabetical `High, Low, Medium` pitfall!).
- **Update (`POST /tasks/<id>/edit`):**
  1. Loads existing row first (returns `"Task not found"` if missing).
  2. Validates all editable fields, allowing unchanged past `due_date` (`AC-02.3`) while blocking any *new* past `due_date` (`AC-07.5`).
  3. Leaves `task_id` and `created_at` untouched; refreshes `updated_at` to current local timestamp.
  4. Runs parameterized `UPDATE`, commits, flashes *"Task updated successfully."*, redirects to `/tasks`.
- **Delete (`POST /tasks/<id>/delete`):**
  1. After user confirmation in the UI, Flask runs parameterized `DELETE FROM tasks WHERE task_id = ?`.
  2. If zero rows were affected, flashes *"Task not found."* instead of crashing. Otherwise commits, flashes *"Task deleted permanently."*, and redirects to `/tasks`.

---

## 7. Security & Reliability Notes *(Planned)*

- **XSS Protection:** Flask's Jinja2 templates auto-escape HTML characters (`<`, `>`, `&`, quotes) by default, so task titles/descriptions render safely as plain text.
- **SQL Injection Protection:** Every query uses `?` placeholders (`AC-10.3`).
- **Delete via `POST` only:** Prevents accidental deletions caused by links or browser prefetching.
- **Secret / Session Key Note:** Flask flash messages require a `SECRET_KEY`; when implementation starts, it should be loaded from an environment variable (with a safe local dev fallback clearly documented, never hardcoding real production secrets into Git).
- **Local-only privacy:** Binds to `localhost` (`127.0.0.1`) during local single-user development; no external analytics or cloud requests.

---

## 8. Planned Future Project Structure *(Not Created Yet)*

```text
task management portal/
├── .gitignore                 # Already created (Week 1 Git prep)
├── README.md                  # Already created (updated in Week 2 Phase 9)
├── docs/
│   ├── week1/                 # Completed Week 1 planning docs
│   └── week2/                 # Week 2 design docs
├── app.py                     # Planned: Flask app & routes
├── database.py                # Planned: SQLite connection & query helpers
├── validators.py              # Planned: Server-side input validation helpers
├── requirements.txt           # Planned: Created once Flask is installed
├── instance/
│   └── tasks.db               # Planned: Local SQLite DB (gitignored!)
├── templates/                 # Planned: base.html, dashboard.html, task_form.html, task_list.html
└── static/                    # Planned: style.css, script.js
```

---

## 9. Current Status

- **Completed in this phase:** Implementation decisions, architecture diagram, route table, 3-layer validation strategy, CRUD data flows, and planned folder structure.
- **Not yet completed:** None of the `.py`, `.html`, `.css`, `.js`, `requirements.txt`, or `.db` files above exist yet.
- **Next phase:** Phase 7 — `docs/week2/sample_records.md`.
