# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Spendly" is a personal expense tracker (Flask, SQLite, server-rendered Jinja templates, plain CSS/JS). It is a step-by-step learning project: the repo starts as a scaffold, and stubs in the code name the step in which each feature is to be built. Implement only the step being asked for, and leave the other stubs in place.

## Commands

Development is on Windows. Use `python`, not `python3` (which resolves to a Microsoft Store stub). Venv activation does not persist between tool calls, so call the venv interpreter directly:

```
venv/Scripts/python.exe -m pip install -r requirements.txt
venv/Scripts/python.exe app.py                                # debug server on http://127.0.0.1:5001
venv/Scripts/python.exe -m pytest                             # all tests
venv/Scripts/python.exe -m pytest tests/test_x.py::test_name  # single test
```

pytest and pytest-flask are installed, but no tests exist yet. pytest-flask needs an `app` fixture in `conftest.py`. No linter is configured.

## Architecture

- `app.py` creates a module-level `app` (no application factory or blueprints) and holds all routes. `/`, `/register` and `/login` render templates. `/logout` (Step 3), `/profile` (Step 4) and `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete` (Steps 7-9) return placeholder strings.
- `database/db.py` is only a comment describing its intended contract (Step 1): `get_db()` returns a SQLite connection with `row_factory` set and foreign keys enabled, `init_db()` creates tables with `CREATE TABLE IF NOT EXISTS`, and `seed_db()` inserts development data. Nothing imports it yet. The gitignored database filename is `expense_tracker.db`.
- All pages extend `templates/base.html`, which provides the blocks `title`, `head`, `content` and `scripts`. Its navbar always shows the signed-out links.
- `static/css/style.css` is the single stylesheet, divided by section comments. Colours, fonts and radii are CSS variables in `:root`; use those rather than hard-coded values.

## Gaps between templates and routes

- The login and register forms submit by POST (`email`, `password`, plus `name` on register), but their routes accept only GET, so submitting currently returns 405.
- Both templates already display an `error` variable when one is passed to `render_template`.
- `app.secret_key` is not set; it is required before using `session` or `flash`.

Amounts are displayed in Indian rupees (₹).
