# Data Rules

## Rule: SQLite file location must be relative to app.py

**Rule:** Database path in app.py uses `os.path.join(os.path.dirname(__file__), 'tasks.db')`
**Why it exists:** First deployment attempt on Render failed because an absolute path was used (`/tmp/tasks.db`). On Render, `/tmp` is ephemeral — the database was deleted on every restart. Using a path relative to the application ensures the file persists across restarts.
**What happens if violated:** Database is recreated on every deploy, all tasks are lost
**Last verified:** 2026-04-08

## Rule: Empty string is not a valid task title

**Rule:** Input validation must reject task titles that are empty or whitespace-only
**Why it exists:** A task with an empty title was submitted during first manual test. The system accepted it. This creates a bad user experience and wastes database rows.
**What happens if violated:** Empty tasks appear in the list with no visible content
**Last verified:** Not yet implemented — this is a current open issue
