# Project instructions

Mergington High School Activities: a small FastAPI app (Python 3.13 in the devcontainer) that lists extracurricular activities and signs students up. It serves a static HTML/CSS/JS frontend from `src/static/`. All data is in memory and resets on restart.

## Layout

- `src/app.py`: the whole backend (FastAPI app, in-memory `activities` dict, routes).
- `src/static/`: `index.html`, `app.js`, `styles.css`. Plain JavaScript, no build step or framework.
- `requirements.txt`: runtime dependencies (fastapi, uvicorn, httpx, watchfiles).
- `pytest.ini`: sets `pythonpath = .` so tests can import `src.app`.
- `.github/steps/` and `.github/workflows/`: GitHub Skills exercise scaffolding. Don't edit these unless the user asks.

## Commands

- Install: `pip install -r requirements.txt`
- Run the app: `uvicorn src.app:app --reload --reload-include "src/static/*"`. Run from the repository root. `python app.py` does not work because `app.py` lives in `src/` and has no `__main__` block. The README's `python app.py` line is outdated.
- Open `http://localhost:8000/` (redirects to the UI), `/docs` for Swagger UI.
- Tests: `python -m pytest`. There are currently no tests; `pytest` is not in `requirements.txt`, so install it with `pip install pytest` if needed.

## API conventions

- Activities are keyed by name (e.g. `"Chess Club"`). Students are identified by email. Both are plain strings, not IDs.
- Keep response shapes as they are: `GET /activities` returns the dict directly; signup returns `{"message": ...}`.
- Errors use `HTTPException`, which produces `{"detail": ...}`. The frontend reads `result.detail`, so keep that key.
- Signup takes `email` as a query parameter (`POST /activities/{activity_name}/signup?email=...`), not a request body.

## Frontend conventions

- `app.js` runs inside `DOMContentLoaded`, uses `fetch` with `encodeURIComponent` for path and query values, and builds DOM text with `textContent` or `innerHTML` templates. Keep new user-facing strings consistent with the existing messages.

## Making changes

- Keep changes small and in the existing style: plain functions, no new frameworks, no new dependencies unless the task requires them. Add a line to `requirements.txt` only when a new import needs it.
- Don't add persistence (database, files) unless asked. The in-memory model is intentional for this exercise.
- Known gaps: signup does not reject duplicate emails for the same activity, and does not enforce `max_participants`. Fix these only when the task asks for it, and then add tests for the new behavior.
- When you change behavior, add or update focused pytest tests in a `tests/` directory at the repository root. Use `fastapi.testclient.TestClient` on `src.app.app`. Reset the module-level `activities` state between tests, since it is shared and mutable.
- Update the README's endpoint table or run instructions if you change routes or commands.

## Validation before finishing

1. Start the server with the uvicorn command above and confirm `GET /activities` returns 200.
2. Run `python -m pytest` if tests exist.
3. Check the affected frontend behavior in the browser when UI files change.
