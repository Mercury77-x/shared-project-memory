# Decision: Use SQLite over PostgreSQL

**Date:** 2026-03-20
**Status:** Active

## What was decided

Use SQLite as the database for TaskBoard.

## Why this approach was chosen

- Single-user application — no concurrent write access needed
- Zero setup complexity — no separate database server required
- File-based — the database is a single file that travels with the project
- Good enough for the current scale — SQLite handles up to millions of rows with good performance

## What alternatives were considered

- **Rejected: PostgreSQL** — overkill for a single-user app, requires separate server, complicates deployment
- **Rejected: MongoDB** — too complex for simple task storage, adds dependency
- **Rejected: JSON file storage** — works for trivial cases but not sustainable as data grows

## When to revisit this decision

- If multi-user support is added and concurrent writes become a concern
- If the task volume exceeds ~100,000 rows
- If async/background processing is needed

## Related decisions

- 2026-03-22: Schema design (simple tasks table)
