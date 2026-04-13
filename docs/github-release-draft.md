# GitHub Release Announcement — Draft

**Title:**
Make Claude Code and OpenClaw share the same project memory.

---

I spent months building AI coding projects with Claude Code. Then I needed to switch tools.

The code moved fine.

The project memory didn't.

Every conversation about "what are we building", "what did we decide", "what went wrong last time" — all of it lived in Claude Code's session history. Switch tools, lose the project brain.

That's why I built this.

**Portable Agent Memory** is a shared project truth layer for AI coding projects. It gives Claude Code and OpenClaw (and any other agent you add later) the same project memory — decisions, status, rules, lessons learned, handoffs.

The core idea:

> Each agent keeps its own style and identity. But project facts — what the project is, what was decided, what was ruled out, what the current state is — lives in one shared layer that every agent can read.

If you've ever:
- Had to re-explain your project to a new agent session
- Watched two agents give conflicting advice because they each remembered different things
- Lost critical project context because you switched tools

— you know why this exists.

## What you get

- **Shared project truth layer**: STATUS, WORKBENCH, decisions/, rules/, handoff/, codebase/
- **Claude Code adapter**: identity file + lifecycle hooks
- **OpenClaw adapter**: workspace integration + lifecycle hooks
- **Migration guide**: from Claude Code to OpenClaw, or run both in parallel
- **Two examples**: minimal web app (starter) + complex multi-agent project (reference)

## Quick start

```bash
git clone https://github.com/your-handle/shared-project-memory.git
cd shared-project-memory

# Copy the template into your project
cp -r templates/shared-project/* /path/to/your/project/

# Fill in STATUS.md and WORKBENCH.md
# Point your agent to project-memory/

# Done.
```

See the [README](README.md) for the full picture. Takes about 2 minutes to understand, 10 minutes to adopt.

## What this is NOT

- Not a Claude-mem alternative — we solve project memory, not session memory
- Not a plugin or runtime — it's a directory structure you copy into your project
- Not platform-specific — works with Claude Code, OpenClaw, and any agent that can read files

## What's included

| | |
|---|---|
| Architecture | [docs/architecture.md](docs/architecture.md) |
| Quickstart | [docs/quickstart.md](docs/quickstart.md) |
| Storage contract | [docs/storage-contract.md](docs/storage-contract.md) |
| Migration guide | [docs/claude-code-openclaw-migration.md](docs/claude-code-openclaw-migration.md) |
| Claude Code adapter | [docs/adapters/claude-code.md](docs/adapters/claude-code.md) |
| OpenClaw adapter | [docs/adapters/openclaw.md](docs/adapters/openclaw.md) |

Feedback welcome. Stars more welcome.

If this saves you from re-explaining your project one more time — let me know.
