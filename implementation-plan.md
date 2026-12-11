# Implementation Plan: To-Do List Web App

## 1. Architecture Overview & Responsibilities

The application uses a simple 3-layer architecture in **Python 3.12** with **Flask** and a lightweight HTML/CSS/JS frontend. No heavy frontend build tools or external databases are used.

- **`src/models.py` (Domain & Validation):** Defines the `Task` entity, allowed `Priority` and `Status` values, and input validation rules (title, priority, ISO date `YYYY-MM-DD`, status). Prevents invalid task states from being created.
- **`src/repository.py` (Persistence):** Defines the `TaskRepository` abstract interface and two implementations:
  - `JsonTaskRepository`: Reads and writes tasks to a local JSON file configured via `TODO_DATA_FILE` (default: `data/tasks.json`).
  - `InMemoryTaskRepository`: Stores tasks in memory for fast, isolated unit tests.
- **`src/service.py` (Business Logic):** Defines `TaskService`, which orchestrates creating, editing, completing/reopening, filtering, sorting, and importing/exporting tasks. Depends only on `TaskRepository`.
- **`src/app.py` (Web Layer / Controller):** Thin Flask application exposing HTTP/JSON endpoints and serving the HTML frontend. Translates HTTP requests into `TaskService` calls and maps domain errors to proper HTTP status codes (`400`, `404`, etc.).
- **`src/templates/index.html` & `src/static/` (Web UI):** Clean, modern, responsive single-page interface using plain HTML, CSS, and vanilla JavaScript (`fetch` API) to interact with the Flask backend.

## 2. Interfaces & Dependencies

- **Dependency Direction:** `app.py` -\> `service.py` -\> `TaskRepository` (interface) \<- `JsonTaskRepository` / `InMemoryTaskRepository`.
- **Core Interfaces:**
  - `TaskRepository`: `list_all() -> list[Task]`, `get_by_id(task_id: str) -> Task | None`, `save_all(tasks: list[Task]) -> None`.
  - `TaskService`: `create_task(...)`, `edit_task(...)`, `set_status(...)`, `list_tasks(status=None, priority=None, due_before=None, sort_by=None)`, `export_tasks() -> list[dict]`, `import_tasks(raw_json: str) -> int`.
- **External Dependencies:** `flask`, `pytest` (kept minimal in `requirements.txt`).

## 3. Course Principles (SOLID, Patterns & Clean Code)

### Single Responsibility Principle (SRP)

- **Problem:** Putting validation, JSON file I/O, business rules, and HTTP routing in a single Flask file makes the code hard to test and modify.
- **Participants:** `models.py` (validation), `repository.py` (storage), `service.py` (business rules), `app.py` (HTTP/UI).
- **Benefit:** Each module has one clear reason to change, and business logic can be tested without starting a web server.
- **Simpler Alternative:** A single `app.py` script with global lists and inline JSON reads/writes (simpler at first, but mixes concerns and makes testing harder).

### Dependency Inversion Principle (DIP) & Repository Pattern

- **Problem:** If `TaskService` reads/writes `tasks.json` directly, unit tests become coupled to the filesystem and changing storage later requires modifying business logic.
- **Participants:** `TaskRepository` (abstraction), `TaskService` (high-level module), `JsonTaskRepository` and `InMemoryTaskRepository` (low-level details).
- **Benefit:** Decouples business logic from file persistence and allows fast, clean unit testing with `InMemoryTaskRepository`.
- **Simpler Alternative:** Passing a file path directly into `TaskService` and using `pytest`'s `tmp_path` fixture for all tests.

### Liskov Substitution Principle (LSP)

- **Problem:** If `InMemoryTaskRepository` behaves differently from `JsonTaskRepository` (e.g., returning different types or raising unexpected errors), tests will not reflect real behavior.
- **Participants:** `TaskRepository`, `JsonTaskRepository`, `InMemoryTaskRepository`.
- **Benefit:** Any repository implementation can be swapped into `TaskService` without breaking correctness.
- **Simpler Alternative:** Using only `JsonTaskRepository` with temporary files, removing the need for a second implementation.

### Clean Code Practices

- **Make Invalid States Impossible:** Validate task fields inside `Task` / domain validators so malformed tasks cannot enter the store.
- **KISS & Proportionality (Avoided Complexity):** Patterns such as Abstract Factory, Strategy classes for every filter/sort, Observer, or an ORM/SQL database are **intentionally omitted**. For a small single-user To-Do app, simple functions and Python's built-in `sorted()` are clearer and avoid unnecessary boilerplate that coding agents often overcomplicate or apply poorly.

## 4. Ordered Implementation Steps

### Step 1: Project Structure & Domain Model

- **Tasks:** Create folder layout (`src/`, `tests/`), `requirements.txt`, and `src/models.py` with `Task` and validation logic (empty title, invalid priority, invalid date, invalid status).
- **Linked Requirements:** Req 1, Req 10.
- **Verification:** Run `pytest tests/test_models.py` to verify valid task creation and rejection of invalid inputs.

### Step 2: Persistence Layer (Repository)

- **Tasks:** Implement `TaskRepository`, `InMemoryTaskRepository`, and `JsonTaskRepository` in `src/repository.py`, reading the file path from `TODO_DATA_FILE` and handling missing/corrupted files safely.
- **Linked Requirements:** Req 8, Req 10.
- **Verification:** Run `pytest tests/test_repository.py` using temporary files to verify saving, reloading, and handling corrupted JSON.

### Step 3: Business Logic (Service)

- **Tasks:** Implement `TaskService` in `src/service.py` for creating, editing, marking complete/pending, filtering (status, priority, due date), sorting (status, priority, due date), and JSON import/export.
- **Linked Requirements:** Req 2, Req 3, Req 4, Req 5, Req 6, Req 9, Req 10.
- **Verification:** Run `pytest tests/test_service.py` covering all CRUD operations, filters, sorting, import/export, and missing-ID / invalid-data errors.

### Step 4: Web Backend (Flask Routes)

- **Tasks:** Implement `src/app.py` with REST/JSON endpoints (`/api/tasks`, `/api/tasks/<id>`, `/api/tasks/<id>/status`, `/api/export`, `/api/import`) and the main `/` route serving the UI.
- **Linked Requirements:** Req 2, Req 3, Req 4, Req 5, Req 6, Req 9, Req 10.
- **Verification:** Run `pytest tests/test_api.py` using Flask's `test_client()` to check HTTP status codes, JSON responses, and error handling.

### Step 5: Modern, Simple Web UI

- **Tasks:** Create `src/templates/index.html`, `src/static/style.css`, and `src/static/app.js` with a clean, modern layout: task creation/edit form, priority/status badges, filter & sort controls, complete toggle, import/export buttons, and clear error banners.
- **Linked Requirements:** Req 7 (plus UI access for Req 2–6, 9, 10).
- **Verification:** Start the app locally, open `http://localhost:8000` in the browser, and manually run Acceptance Examples 1–5.

### Step 6: Docker Packaging

- **Tasks:** Write `Dockerfile`, `.dockerignore`, and `README.md` with exact `docker build`, `docker run` (with `-p 8000:8000` and `-v` volume), and `docker run ... pytest` commands.
- **Linked Requirements:** Req 8 (and Acceptance Example 6).
- **Verification:** Build the image, run `pytest` inside Docker, create a task in the browser, stop and remove the container, start a new container with the same volume, and verify the task still appears.
