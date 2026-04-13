# Project Status

**Project name:** TaskBoard
**Type:** Single-user task management web app
**What it does:** Add, complete, and delete tasks with SQLite persistence
**Stage:** Early development — functional prototype

## Current State

- [x] Core CRUD (add, complete, delete)
- [x] SQLite persistence
- [x] Basic HTML interface
- [ ] User authentication
- [ ] Multi-user support
- [ ] Test coverage
- [ ] Deployment pipeline

## Core Components

### app.py
- **Status:** Working
- **Description:** Main Flask application — routes, database initialization, task operations
- **Owner:** Developer

### templates/index.html
- **Status:** Working
- **Description:** Single-page HTML interface for task management
- **Owner:** Developer

### schema.sql
- **Status:** Working
- **Description:** SQLite schema — tasks table with id, title, completed, created_at
- **Owner:** Developer

## Known Issues & Limitations

- No user authentication — anyone with access to the URL can modify tasks
- No input validation — empty task titles are accepted
- No edit functionality — completed tasks cannot be unmarked
- No pagination — all tasks displayed at once
- No test coverage — no automated tests exist

## Next Priorities

1. Add input validation (reject empty titles)
2. Add task edit functionality
3. Add basic user authentication (simple password)
4. Add tests

## Recent Milestones

- 2026-03-20: Core CRUD working
- 2026-03-22: SQLite persistence added
- 2026-03-28: Basic HTML interface complete
- 2026-04-01: Deployment to Render attempted

## Key Links

- Repository: `https://github.com/fictional/taskboard`
- Deployed URL: (not yet deployed)
- External docs: Flask docs, SQLite docs
