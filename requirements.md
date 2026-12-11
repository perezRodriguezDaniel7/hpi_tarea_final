# Requirements: To-Do List Web App

## 1. Intended User

- Individual user managing personal or study tasks through a clean, modern, lightweight web interface in a browser, either locally or inside a Docker container.
- Single-user local environment; no authentication, multi-user accounts, or cloud sync is assumed.

## 2. Interface, Language, and Test Command

- **Interface:** Lightweight Web UI (clean, modern, responsive single-page view served over HTTP, e.g., on `http://localhost:8000`, backed by a small JSON API/form routes).
- **Language:** Python 3.12 (FastAPI or Flask, standard library for JSON/dates, clean HTML/CSS/JS frontend, and `pytest` for automated tests).
- **Actual Test Command:** `pytest`

## 3. Numbered Requirements

1.  **Task Fields:** Each task must have a unique identifier (`id`), `title` (non-empty string), `description` (string, may be empty), `priority` (`low`, `medium`, `high`), `due_date` (ISO date `YYYY-MM-DD` or optional/empty if unspecified), and `status` (`pending`, `completed`).
2.  **Create Task:** The user can create a new task from the web UI or API with a title, optional description, priority, and optional due date, defaulting status to `pending`.
3.  **Edit Task:** The user can edit an existing task by ID, updating its title, description, priority, or due date.
4.  **Mark Task Complete:** The user can mark an existing task by ID as `completed` (and toggle/reopen it as `pending` if needed).
5.  **Filter Tasks:** The user can filter displayed tasks by `status` (`pending` or `completed`), `priority` (`low`, `medium`, `high`), or `due_date` (e.g., due on/before a given date or overdue relative to a reference/current date).
6.  **Sort Tasks:** The user can sort displayed tasks by `status`, `priority` (e.g., `high` -\> `medium` -\> `low`), or `due_date`.
7.  **Modern, Simple Web UI:** The web interface must be visually clean, modern, and easy to use (clear spacing, readable typography, priority/status badges, simple form/modal or inline controls, and responsive layout) without heavy frontend build steps or complex frameworks.
8.  **Local Persistence:** Tasks must be saved automatically to a local JSON file whose path is configurable via an environment variable (e.g., `TODO_DATA_FILE`, defaulting to a local data path) so changes persist across restarts and container replacements when mounted via a Docker volume.
9.  **JSON Import and Export:** The user can export the current task list to JSON and import tasks from a JSON file into the local store.
10. **Error Handling (Missing Tasks and Invalid Data):** The application must reject invalid inputs (empty/whitespace title, invalid priority, malformed date, invalid/corrupted JSON or schema on import) with clear error messages and appropriate HTTP status codes, and return a clear not-found error when referencing a non-existent task ID.

## 4. Valid and Invalid Inputs

- **Valid Inputs:**
  - `title`: `"Finish HPI Docker report"` (non-empty after trimming whitespace).
  - `description`: `"Check volume persistence and Git history"` or `""`.
  - `priority`: `"low"`, `"medium"`, or `"high"` (case-normalized).
  - `due_date`: `"2026-12-20"` (valid `YYYY-MM-DD` calendar date) or omitted/empty/null.
  - `status`: `"pending"` or `"completed"`.
  - Import file: valid JSON array/object matching the expected task schema.
- **Invalid Inputs:**
  - Empty or whitespace-only `title` (`""`, `"   "`).
  - Unknown `priority` (`"urgent"`, `"1"`, `""`).
  - Malformed or impossible `due_date` (`"20-12-2026"`, `"2026-02-30"`, `"tomorrow"`).
  - Unknown task `id` when editing, completing, or deleting.
  - Non-existent file on import, malformed JSON syntax, or JSON records missing required fields or having invalid field types/values.

## 5. Acceptance Examples

- **Example 1 — Create and view in UI:** Creating a task with title `"Buy groceries"`, priority `"medium"`, and due date `"2026-12-15"` assigns an ID and status `"pending"`, and renders it in the web UI with its details.
- **Example 2 — Edit and mark complete:** Editing the task priority to `"high"` and marking its ID as complete updates its status to `"completed"` and persists the change.
- **Example 3 — Filter and sort:** Given tasks with mixed priorities and due dates, filtering by `status=pending` and sorting by `priority` returns only pending tasks ordered from highest to lowest priority.
- **Example 4 — Export and import JSON:** Exporting tasks to JSON and importing a valid task JSON file into the store loads the valid tasks cleanly.
- **Example 5 — Invalid data and missing task:** Attempting to create a task with an empty title, import corrupted JSON, or update a non-existent task ID fails cleanly with a clear error message and error status code without corrupting stored tasks.
- **Example 6 — Container access and persistence:** Running the app in Docker with a mapped port (e.g., `8000:8000`) and a mounted volume (`TODO_DATA_FILE` inside the volume), creating a task in the browser, stopping/removing the container, and starting a new container with the same volume still displays the created task.

## 6. Scope Exclusions

- No user login, authentication, roles, or multi-user sharing.
- No external SQL/NoSQL database server, cloud sync, calendar integration, or push/email notifications.
- No Node.js/React/Webpack build pipeline or browser-automation test suites (like Playwright/Selenium) in the initial release; automated tests focus on backend logic and API/route behavior via `pytest`.
