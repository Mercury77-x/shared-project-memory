# minimal-web-app — Example: Simple Web Application

This is a fictional minimal web application used to demonstrate how a project adopts the shared project memory architecture.

**It has no relation to any real project. All content is illustrative.**

---

## What this example demonstrates

1. A simple web project (Flask + SQLite) that exists in early development
2. How to adopt project memory in stages — starting from zero structure
3. What the shared project truth looks like for a small, active project
4. How decisions, rules, and workbench evolve as the project grows

## Project fictional summary

**Name:** TaskBoard
**Type:** Simple task management web app
**Stack:** Python Flask + SQLite + basic HTML
**Stage:** Early development
**Team:** 1 developer + 1 AI coding agent

**Fictional scope:**
- Single-user task app
- Add / complete / delete tasks
- SQLite persistence
- Basic HTML interface

## Files in this example

This directory contains the **project memory layer only** — not the actual application code.

The application code lives in a separate `app/` directory in a real project.

```
minimal-web-app/
├── app/                      ← [fictional] actual application code
├── project-memory/           ← shared truth layer (this is what this template demonstrates)
│   ├── STATUS.md
│   ├── WORKBENCH.md
│   ├── decisions/
│   ├── rules/
│   ├── handoff/
│   ├── codebase/
│   └── archive/
└── README.md                 ← this file
```

---

## How to use this example

1. Read `project-memory/STATUS.md` to understand the fictional project
2. Read `project-memory/WORKBENCH.md` to see the current working state
3. Look at `project-memory/decisions/` to see what decisions have been made
4. Look at `project-memory/rules/` to see lessons learned
5. Compare with the empty templates in `templates/shared-project/`

This shows what a **partially filled** project memory looks like — not every file is complete, and that's intentional. Real projects accumulate memory over time.

---

## What stage the fictional project is at

The fictional TaskBoard project:
- Has a working prototype with basic CRUD
- Is in active development — new features being added
- Has made some significant architectural decisions
- Has recorded some lessons learned from early mistakes
- Does NOT yet have tests, CI, or deployment pipeline

See `project-memory/STATUS.md` for the full picture.
