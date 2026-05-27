# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A tiny Flask web application used as the practice playground for the
**Code2College Applied AI Cohort**. It's intentionally incomplete — each
task in `tasks/` walks the student through fixing or adding one piece.

## Stack

- Python 3.10+, Flask 3.x, pytest, Jinja2 templates, vanilla HTML/CSS

## Commands

```bash
# Run the app
python app.py          # → http://localhost:5000

# Run all tests
pytest

# Run tests for a single task
pytest tests/test_task_01.py

# Run with verbose output (matches CI)
pytest -v
```

`pyproject.toml` sets `pythonpath = ["."]` so `pytest` can import `app.py` from the repo root without `python -m pytest`.

## Architecture

### App factory pattern

`app.py` exposes a single `create_app()` factory that builds and returns the Flask instance. `tests/conftest.py` calls `create_app()` directly, sets `TESTING = True`, and exposes a `test_client()` fixture. Never call `app.run()` outside the `if __name__ == "__main__"` guard.

### In-memory state

Notes are stored as `app.notes: list[dict]` — a plain Python list attached directly to the Flask app instance inside `create_app()`. Each note is `{"title": str, "body": str}`. Because the list lives on the app object, test fixtures that do `app.notes.clear()` affect only that test's isolated instance. There is no database; state resets on every `create_app()` call.

### Template variable contract

| Template | Variables the view must pass |
|---|---|
| `home.html` | `notes` (list of dicts) |
| `new_note.html` | `title`, `body` (strings, for repopulating the form on validation failure); error messages rendered inline with `{% if %}` blocks |

### Extending the app (task pattern)

Every task follows the same pattern:
1. Add or modify a route inside `create_app()` in `app.py`.
2. Add or update a template in `templates/`.
3. The corresponding `tests/test_task_NN.py` is the spec — read it first.

## Conventions

- **Tests are the spec.** A task is done when `pytest tests/test_task_NN.py` passes. Never edit test files — change `app.py` / `templates/` instead.
- Keep changes scoped to the current task. Don't refactor unrelated code.
- Read `tasks/TASK_NN.md` and the test file before writing any code. Plan before implementing.
- If Claude proposes editing a test to "make it pass," push back.

## CI

GitHub Actions (`.github/workflows/test.yml`) runs `pytest -v` on every push and pull request using Python 3.11. PRs go against `main`; never merge directly to `main`.
