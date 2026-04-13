# Portable Agent Memory

**Make Claude Code and OpenClaw share the same project memory.**

A shared truth layer that lets multiple coding agents join the same project without losing context.

> AI coding tools are proliferating. Switching between them shouldn't mean losing your project's memory.

---

## The problem

AI coding projects break in predictable ways:

- **New agents need the same project explained again** — every time you add a new agent or restart, you re-explain context that already exists somewhere
- **Claude Code and OpenClaw drift into different versions of the truth** — each platform remembers differently, so parallel usage creates split realities
- **Long-running projects lose decisions, lessons, and working context** — what was decided, what was ruled out, what was learned gets buried in chat logs
- **Tool switching breaks project continuity** — migrating from one agent platform to another means losing your project memory layer

## What this is

This is a **shared project memory architecture** for AI coding projects.

It is not a single-agent memory plugin. It is a way to make **Claude Code, OpenClaw, and any other agent you add later** share the same project brain.

The core idea:

> **Separate agent identity from project truth.**

Each agent keeps its own style, preferences, and personal memory. But project facts — decisions, status, rules, lessons learned — live in one shared layer that every agent can read.

## What you get

- **One shared project truth layer** — decisions, STATUS, WORKBENCH, handoff, rules, and codebase maps are all shared, not per-agent
- **Cross-platform adapters** — start with Claude Code and OpenClaw; add more platforms without rebuilding
- **Starter kit you can copy today** — not a concept, not a framework — a directory structure you replicate into your own project
- **A migration path** — if you're already working in Claude Code or OpenClaw, there is a clear way to adopt this without starting over
- **A new agent onboarding guide** — bring any new agent into the project and have it productive in minutes, not hours

## Who this is for

- Builders running AI coding projects with Claude Code or OpenClaw
- Teams with multiple agents working on the same codebase
- Long-running projects where context gets lost between sessions
- Anyone who has had to re-explain a project to an agent more than once

## Core architecture

The system is built from six layers:

1. **Agent identity & rules** — how each agent behaves, communicates, and what it must not do
2. **Project recovery entry** — new windows restore in 30 seconds via STATUS and WORKBENCH
3. **Shared project truth** — project facts, decisions, handoff records, and codebase maps live here and here only
4. **Experience feedback** — lessons learned, pitfalls caught, and纠错 records accumulate over time
5. **Lifecycle hooks** — SessionStart, PreCompact, and Stop hooks automate restore and archive
6. **Retrieval & cold archive** — semantic search and manual read for historical context

The shared truth layer (layer 3) is the core. Everything else supports it.

## Quickstart

### Step 1: Copy the template

```bash
cp -r templates/shared-project/* /path/to/your/project/
```

### Step 2: Fill in two files

- `project-memory/STATUS.md` — what the project is and where it stands
- `project-memory/WORKBENCH.md` — what's happening now and what comes next

### Step 3: Point your agent to it

Add to your agent's identity file (CLAUDE.md for Claude Code, SOUL.md for OpenClaw):

```
Read project-memory/WORKBENCH.md before starting. Update it before stopping.
```

### That's it.

See [docs/quickstart.md](docs/quickstart.md) for full guide. See [docs/adapters/](docs/adapters/) for platform-specific setup.

## What goes in the shared layer vs. agent-private layer

| Shared (all agents read) | Agent-private |
|---|---|
| Project STATUS | Agent identity / persona |
| WORKBENCH (current + next) | Personal preferences and style |
| Decisions and reasoning | Session-specific observations |
| Handoff records | Notes that don't outlive the session |
| Rules and checklists | Agent-specific workflow tips |
| Codebase maps | |
| Archived lessons | |

## Key files

```
docs/
├── architecture.md              # Full architecture walkthrough
├── storage-contract.md          # What belongs in shared truth vs. agent memory
├── claude-code-openclaw-migration.md
├── bootstrapping-an-existing-project.md
└── adapters/
    ├── claude-code.md
    └── openclaw.md

templates/
├── shared-project/              # Core shared truth layer
├── claude-code/                 # Claude Code adapter
└── openclaw/                   # OpenClaw adapter

examples/
├── minimal-web-app/             # Simple starter example
└── cryptosniper-like/          # Complex real-world reference
```

## Why not just use chat history

Chat history is not project memory. It is:

- Not structured — decisions are buried in noise
- Not portable — move to a new tool and it's gone
- Not shared — each agent session has its own view
- Not composable — you can't query "what was decided about X"

This project treats project memory as a first-class artifact, not a byproduct of conversation.

## Before / After

**Before this architecture:**

```
New agent session → "What are we building?" [silence]
Switch tools → lose 3 months of context
Multiple agents → 4 different versions of "the truth"
Decision buried in chat history → impossible to find
```

**After this architecture:**

```
New agent session → reads WORKBENCH.md
Switch tools → nothing changes
Multiple agents → one shared project brain
Decisions in decisions/ → always findable
```

## Status

This project is in active development. The core architecture is defined. The starter kit, migration guides, and platform adapters are being finalized.

**Latest docs:** see `docs/` for the full picture.

---

*One project memory for every coding agent. Start with Claude Code and OpenClaw, then bring every new agent into the same project truth layer.*

**Know someone who switches between Claude Code and OpenClaw? Share this with them.**
