# Decision: Defer authentication to after basic UX improvements

**Date:** 2026-04-05
**Status:** Active

## What was decided

Do not add authentication before fixing UX issues (edit task, input validation). Authentication is important but the app is currently unusable in basic ways.

## Why this approach was chosen

- The core UX problem (cannot edit tasks, empty submissions accepted) makes the app frustrating to use
- Authentication without basic UX improvement is not valuable — a secure empty app is still an empty app
- Adding auth adds complexity to the database schema (users table, sessions) which makes later changes harder
- Simpler to fix UX first, then layer auth on top

## What alternatives were considered

- **Rejected: Add auth first** — would delay UX improvements, user cannot actually use the app meaningfully yet
- **Rejected: Add auth alongside UX work** — trying to do both in parallel risks doing neither well

## When to revisit this decision

- After edit functionality and input validation are shipped
- When basic UX is confirmed working

## Related decisions

- 2026-03-20: SQLite over PostgreSQL
