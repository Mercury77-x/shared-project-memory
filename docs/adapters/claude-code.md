# Claude Code Adapter

How to connect Claude Code to the shared project memory architecture.

---

## What this adapter covers

- How Claude Code reads the shared project truth
- How to configure SessionStart, PreCompact, and Stop hooks
- How to structure CLAUDE.md in relation to shared truth
- What is Claude Code-specific vs. shared

---

## Architecture for Claude Code

```
project/
├── project-memory/           ← shared truth (read by all platforms)
│   ├── STATUS.md
│   ├── WORKBENCH.md
│   ├── decisions/
│   ├── rules/
│   ├── handoff/
│   └── codebase/
├── CLAUDE.md                 ← Claude Code agent identity (NOT shared)
└── .claude/                  ← Claude Code hooks and settings (NOT shared)
    ├── settings.local.json
    └── hooks/
```

---

## CLAUDE.md — Agent identity for Claude Code

`CLAUDE.md` is Claude Code's way of defining agent identity. It is **not shared** with other platforms.

**CLAUDE.md should:**
- Define the agent's name, role, and context within the project
- Reference shared truth rather than duplicating it
- Point to `project-memory/STATUS.md` and `project-memory/rules/` for project facts

**CLAUDE.md should NOT:**
- Copy project facts that belong in `project-memory/`
- Contain decisions or rules that should live in shared truth
- Be the canonical source for anything other than this agent's identity

**Example CLAUDE.md structure:**

```markdown
# Project Architect Agent

## My role
I am the architect agent for this project. My job is to make technical decisions,
review implementation, and maintain project coherence across sessions.

## Who I work with
- [Human name]: Product decisions and final approvals
- [Other agents]: Implementation and execution

## Project context
See `project-memory/STATUS.md` for the full project overview.
See `project-memory/rules/` for project-specific discipline.

## My operating principles
- All significant decisions → `project-memory/decisions/`
- All lessons learned → `project-memory/rules/`
- All current state → `project-memory/WORKBENCH.md`
- Before closing: update WORKBENCH and check if anything needs to go into decisions/rules

## What I must not do
- Make significant technical decisions without recording the reasoning
- Leave WORKBENCH out of date when stopping
- Treat ephemeral session notes as project truth
```

---

## Hook configuration

### settings.local.json

```json
{
  "hooks": {
    "SessionStart": [
      "read project-memory/WORKBENCH.md",
      "echo '=== Project Status ===' && cat project-memory/STATUS.md"
    ],
    "PreCompact": [
      "echo 'Context being compacted. Update WORKBENCH before this session closes.'"
    ],
    "Stop": [
      "update-workbench"
    ]
  }
}
```

### Recommended hook behavior

**SessionStart:**
1. Read `project-memory/WORKBENCH.md` — where did we leave off?
2. Read `project-memory/STATUS.md` — is the project state as expected?
3. Check for pending handoffs in `project-memory/handoff/`

**PreCompact:**
1. Remind the agent to check if WORKBENCH is current
2. Suggest opening a new window if context is critically full

**Stop:**
1. Prompt: "Update `project-memory/WORKBENCH.md` with what happened this session"
2. Prompt: "Check if any new decisions or rules should be recorded"
3. Prompt: "Check `project-memory/handoff/` for pending items"

---

## Integration checklist

Before considering the Claude Code adapter complete:

- [ ] `CLAUDE.md` exists and references shared truth
- [ ] `CLAUDE.md` does NOT duplicate project facts that belong in shared truth
- [ ] SessionStart hook reads `WORKBENCH.md`
- [ ] Stop hook prompts for WORKBENCH update
- [ ] New Claude Code session can answer "what is this project and where did we leave off?"
- [ ] A session's work can be continued by another platform reading shared truth

---

## What is Claude Code-specific vs. shared

| Content | Claude Code | Shared |
|---|---|---|
| Agent identity | `CLAUDE.md` | |
| Project overview | | `project-memory/STATUS.md` |
| Current working state | | `project-memory/WORKBENCH.md` |
| Major decisions | | `project-memory/decisions/` |
| Project rules and lessons | | `project-memory/rules/` |
| Handoff records | | `project-memory/handoff/` |
| Codebase structure | | `project-memory/codebase/` |
| Hooks configuration | `.claude/settings.local.json` | |
| Platform-specific tips | | These go in `project-memory/rules/` as platform advice, not here |
