# Claude Code ↔ OpenClaw Migration Guide

This document covers three scenarios:
1. **Migrating** — moving from one platform permanently
2. **Running in parallel** — using both platforms simultaneously
3. **Onboarding a new platform** — adding a second platform to an existing project

---

## Core principle: shared truth survives, private memory does not

When migrating or running in parallel, the shared project truth layer (`project-memory/`) is what transfers. Agent identity files do not transfer — they are per-platform.

**What transfers:**
- `project-memory/STATUS.md`
- `project-memory/WORKBENCH.md`
- `project-memory/decisions/`
- `project-memory/rules/`
- `project-memory/handoff/`
- `project-memory/codebase/`
- `project-memory/archive/`

**What does NOT transfer:**
- Platform identity files (`CLAUDE.md`, `SOUL.md`, `USER.md`, etc.)
- Platform-specific hook configurations
- Agent-private preferences

---

## Scenario 1: Migrating from Claude Code to OpenClaw

**Use this when:** you want to move your project from Claude Code to OpenClaw permanently.

### Step 1: Audit your current state

Before making changes, document where you are:

1. Read `CLAUDE.md` — what does it say about project identity, rules, and approach?
2. Check `CLAUDE.md` hooks — what startup/shutdown hooks are configured?
3. Review `STATUS.md` — is it up to date?
4. Check for any platform-specific decisions or rules embedded in `CLAUDE.md`

### Step 2: Export shared truth from Claude Code

If you have been using this architecture in Claude Code, your shared project truth is already in `project-memory/` or equivalent. Copy it to a location that survives the migration.

If you have NOT been using this architecture yet, do this now before migrating:
1. Create `project-memory/STATUS.md` — document what the project is and where it stands
2. Create `project-memory/WORKBENCH.md` — document what is happening now
3. Document any significant decisions in `project-memory/decisions/`
4. Document any project-specific rules in `project-memory/rules/`

### Step 3: Set up OpenClaw workspace

1. Create or navigate to your OpenClaw workspace for this project
2. Copy the `project-memory/` directory into the new workspace
3. Set up OpenClaw identity files:
   - `SOUL.md` — who is the agent, how does it behave
   - `USER.md` — who is the human, what is their style
   - `IDENTITY.md` — agent name, role, context

4. Configure SessionStart to inject `project-memory/WORKBENCH.md`:
   - Set up a startup hook or auto-load configuration
   - Test that new sessions read the WORKBENCH

### Step 4: Verify the migration

A new OpenClaw session should be able to answer:
- What is this project?
- What was happening when we switched?
- What are the key decisions and rules?

If it cannot, the shared truth layer was not complete enough before migration.

### Step 5: Deprecate Claude Code side

After confirming OpenClaw is working:
- Archive the `CLAUDE.md` file (move to `project-memory/archive/` with a note)
- Document the migration decision in `project-memory/decisions/`
- Do NOT delete the old `CLAUDE.md` — archive it

---

## Scenario 2: Running Claude Code and OpenClaw in parallel

**Use this when:** you want to use both platforms simultaneously or interchangeably for the same project.

### The shared truth must be in a shared location

Both platforms must be able to read the same `project-memory/` directory.

**Recommended setup:**

```
/shared/projects/my-project/
├── project-memory/        ← shared by both platforms
│   ├── STATUS.md
│   ├── WORKBENCH.md
│   ├── decisions/
│   ├── rules/
│   ├── handoff/
│   └── codebase/
├── claude-code-workspace/  ← Claude Code only
│   ├── CLAUDE.md
│   └── .claude/
└── openclaw-workspace/     ← OpenClaw only
    ├── SOUL.md
    ├── USER.md
    └── workspace/           ← OpenClaw agent workspace
```

**Key rule:** never put shared project truth into a platform-private directory.

### Platform-specific vs. shared directories

| What | Location |
|---|---|
| Shared project truth | `/shared/projects/my-project/project-memory/` |
| Claude Code identity | `/shared/projects/my-project/claude-code-workspace/CLAUDE.md` |
| OpenClaw identity | `/shared/projects/my-project/openclaw-workspace/SOUL.md` |

### Keeping WORKBENCH in sync

When using both platforms, the WORKBENCH is the synchronization point:

- **Before switching platforms:** update `WORKBENCH.md` with current state
- **When arriving at a platform:** read `WORKBENCH.md` first
- **Before closing a session:** update `WORKBENCH.md` with what happened

If both platforms write to `WORKBENCH.md`, use timestamps and follow this format:

```markdown
## Session log

### YYYY-MM-DD HH:MM [Platform A]
- [What happened]

### YYYY-MM-DD HH:MM [Platform B]
- [What happened]
```

### Handoff protocol for parallel usage

When switching from one platform to the other:

1. **Departing platform:** write current state to `WORKBENCH.md`
2. **Arriving platform:** read `WORKBENCH.md` before doing anything else
3. **If significant new information was generated:** add to `decisions/` or `rules/` before switching

---

## Scenario 3: Onboarding a new platform to an existing project

**Use this when:** you already have a project with shared truth but want to add support for a new agent platform.

### The minimum viable onboarding

Any new platform needs only three things to connect to the shared truth layer:

1. **Identity file** — defines the agent's name, role, and behavior
2. **Startup injection** — ensures new sessions read `WORKBENCH.md` first
3. **Stop protocol** — ensures sessions update `WORKBENCH.md` before closing

### Step-by-step

1. **Read the shared truth**
   - Read `project-memory/STATUS.md`
   - Read `project-memory/rules/` (especially `00-core.md`)
   - Read recent `WORKBENCH.md` entries

2. **Create the platform's identity file**
   - `CLAUDE.md` for Claude Code
   - `SOUL.md` + `USER.md` for OpenClaw
   - Reference the shared truth rather than duplicating it

3. **Configure startup**
   - Point the agent to `project-memory/WORKBENCH.md` on session start
   - Test: open a new session and ask "what is this project and where did we leave off?"

4. **Configure stop**
   - Require `WORKBENCH.md` update before session closes
   - Suggest adding to `decisions/` or `rules/` if significant work was done

5. **Test the handoff**
   - Do work in Platform A
   - Switch to Platform B
   - Platform B should be able to continue without asking for basic context

---

## The golden rule: shared truth is the anchor

No matter which scenario applies:

> **The shared project truth layer is always the source of truth.**
> Platform-specific files are always subordinate to it.

If there is ever a conflict between what a platform-private file says and what `project-memory/` says, `project-memory/` wins.

This is what makes the architecture portable. Without this rule, you have multiple islands of truth that slowly drift apart.

---

## What to do if shared truth is incomplete

If you are inheriting a project with incomplete shared truth:

1. **Start with STATUS.md** — the minimum viable project truth
2. **Add WORKBENCH.md** — even if it is sparse, start writing it
3. **Backfill decisions as you go** — when you encounter a decision that was already made, document it retroactively
4. **Do not try to fill everything at once** — start with what is active and recent

The architecture works even with partial implementation. It does not require perfection before use.
