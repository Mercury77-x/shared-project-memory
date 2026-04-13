# OpenClaw Adapter

How to connect OpenClaw to the shared project memory architecture.

---

## What this adapter covers

- How OpenClaw reads the shared project truth
- How to configure workspace identity files in relation to shared truth
- How to use OpenClaw's lifecycle hooks (SessionStart, PreCompact, Stop)
- What is OpenClaw-specific vs. shared

---

## Architecture for OpenClaw

```
project/
├── project-memory/           ← shared truth (read by all platforms)
│   ├── STATUS.md
│   ├── WORKBENCH.md
│   ├── decisions/
│   ├── rules/
│   ├── handoff/
│   └── codebase/
├── workspace-architect/      ← OpenClaw agent workspace
│   ├── SOUL.md               ← agent identity (NOT shared)
│   ├── USER.md               ← human profile (NOT shared)
│   ├── IDENTITY.md           ← agent name and role
│   └── AGENTS.md             ← workspace-level operating rules
└── memory/                   ← OpenClaw agent's long-term memory
    └── YYYY-MM-DD.md         ← daily session logs
```

---

## Identity files for OpenClaw

OpenClaw uses multiple identity files. These are **not shared** with other platforms.

### SOUL.md — Agent persona

Defines the agent's personality, values, and operating style.

**SOUL.md should:**
- Define the agent's role within the project
- Reference shared truth rather than duplicating it
- Define how the agent communicates with the human

**SOUL.md should NOT:**
- Contain project facts that belong in `project-memory/`
- Duplicate rules or decisions that belong in shared truth

### USER.md — Human profile

Defines who the human is, their preferences, and their communication style.

### IDENTITY.md — Agent metadata

Name, role, creation date, and key context.

---

## Connecting OpenClaw to shared truth

### Step 1: Configure workspace to read shared truth

In the OpenClaw agent workspace, ensure `project-memory/` is accessible:

```bash
# In workspace root, create a symlink or reference
ln -s /path/to/shared/project-memory ./project-memory
```

### Step 2: Configure SessionStart hook

The SessionStart hook should inject shared truth:

```
On session start:
1. Read project-memory/WORKBENCH.md → current state
2. Read project-memory/STATUS.md → project overview
3. Check project-memory/decisions/ for recent decisions
4. Check project-memory/rules/ for active rules
```

In OpenClaw's agent configuration:

```yaml
# In workspace AGENTS.md or hook configuration
SessionStart:
  - Read project-memory/WORKBENCH.md
  - Read project-memory/STATUS.md
  - Check for pending handoffs in project-memory/handoff/
```

### Step 3: Configure Stop hook

The Stop hook ensures continuity:

```
On session stop:
1. Update project-memory/WORKBENCH.md with what happened
2. Check if decisions/ or rules/ need new entries
3. Check project-memory/handoff/ for pending items
4. Archive any session notes that belong in shared truth
```

### Step 4: Configure memory

OpenClaw's Basic Memory system should be configured to index `project-memory/`:

- Index `project-memory/STATUS.md`
- Index `project-memory/decisions/`
- Index `project-memory/rules/`
- Index `project-memory/WORKBENCH.md`

This enables semantic search over shared truth.

---

## Integration checklist

Before considering the OpenClaw adapter complete:

- [ ] `SOUL.md` references shared truth rather than duplicating it
- [ ] `USER.md` exists and is current
- [ ] SessionStart reads `WORKBENCH.md` and `STATUS.md`
- [ ] Stop hook updates `WORKBENCH.md`
- [ ] Basic Memory indexes `project-memory/`
- [ ] A new OpenClaw session can answer "what is this project and where did we leave off?"
- [ ] Work done in OpenClaw can be continued by another platform reading shared truth

---

## What is OpenClaw-specific vs. shared

| Content | OpenClaw | Shared |
|---|---|---|
| Agent persona | `SOUL.md` | |
| Human profile | `USER.md` | |
| Agent metadata | `IDENTITY.md` | |
| Workspace-level rules | `AGENTS.md` | |
| Long-term agent memory | `memory/` daily logs | |
| Basic Memory index | OpenClaw-managed | |
| Project overview | | `project-memory/STATUS.md` |
| Current working state | | `project-memory/WORKBENCH.md` |
| Major decisions | | `project-memory/decisions/` |
| Project rules and lessons | | `project-memory/rules/` |
| Handoff records | | `project-memory/handoff/` |
| Codebase structure | | `project-memory/codebase/` |

---

## Using OpenClaw's recall alongside shared truth

OpenClaw has a recall/dreaming system that tracks what was searched and recalled. This is **agent-private**, not shared.

The recall system can be useful for:
- Tracking which shared truth items were accessed in a session
- Identifying gaps in shared truth (things the agent kept needing to look up)
- Discovering what needs to be added to shared truth

**Do NOT use recall as a substitute for shared truth.** If the agent keeps needing to recall the same information, that information belongs in shared truth.

---

## Cross-platform continuity with OpenClaw

When running OpenClaw alongside Claude Code or another platform:

1. **Read `WORKBENCH.md` first** — always
2. **Update `WORKBENCH.md` last** — before stopping
3. **Write significant work to shared truth** — decisions, rules, handoffs
4. **Keep agent-private notes in OpenClaw memory** — things specific to this session

If both platforms follow this protocol, the project maintains a single coherent truth regardless of which platform is active.
