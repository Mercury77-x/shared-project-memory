# Storage Contract — What Goes Where

This document defines the explicit boundaries of the shared project memory system. Every file in the project must answer: **who owns this, which layer does it live in, and can it migrate across platforms?**

---

## The three storage domains

The system has three storage domains. They are **separate by design**. Mixing them is the most common failure mode.

```
┌──────────────────────────────────────────────────────────────┐
│  Domain A: Shared Project Truth                              │
│  Read by all agents, all platforms. The single source of     │
│  truth. Survives platform switches.                          │
├──────────────────────────────────────────────────────────────┤
│  Domain B: Agent Identity & Private Memory                   │
│  Per-agent. Not shared. Does not migrate.                    │
├──────────────────────────────────────────────────────────────┤
│  Domain C: Ephemeral Session State                          │
│  Temporary. Does not persist past the session.               │
└──────────────────────────────────────────────────────────────┘
```

---

## Domain A: Shared Project Truth

**Rule: Everything in this domain must be readable by every agent on every platform.**

### What belongs here

#### 1. STATUS.md
```
What: Project overview and current state
Who writes: Any agent or human
Who reads: All agents, all platforms
Persists: Permanently
Platform-specific: NO
```
- What the project is
- Current state: deployed, in development, paused
- Known limitations and open issues
- Next priorities
- Key links: repo, docs, external resources

#### 2. WORKBENCH.md
```
What: Current working context
Who writes: The agent finishing a session
Who reads: The agent starting the next session
Persists: Updated every session
Platform-specific: NO
```
- What is happening right now
- What comes next
- What is blocked and why
- Recent changes since last session
- Current task state if work was interrupted

**Critical rule:** WORKBENCH is written by the **departing** agent and read by the **arriving** agent. It is the handoff handshake.

#### 3. decisions/
```
What: Major decisions with reasoning
Who writes: The agent or human who made the decision
Who reads: All agents
Persists: Permanently — decisions are not deleted
Platform-specific: NO
```
For each significant decision, one file containing:
- What was decided
- Why this approach was chosen
- What alternatives were considered and rejected
- Under what conditions this should be revisited

**Format:** `decisions/YYYY-MM-DD-short-title.md`

#### 4. handoff/
```
What: Cross-agent and cross-platform transfer records
Who writes: The agent handing off
Who reads: The agent receiving the handoff
Persists: Until handoff is complete, then archived
Platform-specific: NO — this is platform-agnostic by definition
```
Contains:
- Current state of each major component
- What is unfinished
- Known risks
- What the next agent needs to know before starting

**Format:** `handoff/YYYY-MM-DD-from-A-to-B-topic.md`

#### 5. rules/
```
What: Project-specific discipline, checklists, and lessons
Who writes: Agents or humans who discovered the lesson
Who reads: All agents on session start
Persists: Permanently — rules accumulate, rarely deleted
Platform-specific: NO
```
Contains:
- Data rules: validated facts about data sources, units, formats
- Engineering discipline: patterns that caused bugs or incidents
- Review checklists: things to check before committing or deploying
- Product rules: decisions about scope, priorities, tradeoffs

**Format:** `rules/00-core.md`, `rules/10-data.md`, `rules/20-engineering.md`, etc.

#### 6. codebase/
```
What: Structural documentation of the codebase
Who writes: Agents as they map the codebase
Who reads: All agents
Persists: Updated as structure evolves
Platform-specific: NO — codebase structure is platform-independent
```
Contains:
- Module responsibility map
- Initialization order
- Data flow diagrams (text/mermaid)
- Critical paths
- External dependencies

#### 7. archive/
```
What: Cold storage for deprecated decisions, old approaches
Who writes: Any agent
Who reads: On explicit query only
Persists: Permanently
Platform-specific: NO
```
Contains:
- Reversed decisions and why
- Old approaches that were rejected
- Legacy patterns being phased out
- Historical context that explains current structure

**Rule:** archive/ is not for hiding things. Old decisions explain current structure. Keep them readable.

---

## Domain B: Agent Identity & Private Memory

**Rule: Everything in this domain is per-agent. It does not migrate. Do not reference it from shared truth.**

### What belongs here

#### Agent identity files
```
What: Who this agent is, how it behaves
Who writes: The agent or its operator
Who reads: Only this agent's platform
Persists: As long as this agent is in use
Platform-specific: YES — tied to the agent platform
```
Examples:
- OpenClaw: `SOUL.md`, `USER.md`, `IDENTITY.md`
- Claude Code: `CLAUDE.md`
- Others: equivalent files for other platforms

#### Agent preference files
```
What: Agent's personal style, workflow preferences
Who writes: The agent
Who reads: Only this agent
Persists: Agent lifetime
Platform-specific: YES
```
Examples:
- Preferred output format
- Communication style
- Tool preferences
- Session management habits

#### Session-private observations
```
What: Notes that don't outlive the session
Who writes: The agent during work
Who reads: The agent during this session only
Persists: Until session ends
Platform-specific: Per session
```
Examples:
- "I should look into X when I have time"
- Scratch notes while debugging
- Temporary hypotheses

**Key rule:** Ephemeral session notes must not be treated as project truth. If something important is discovered, it goes into Domain A before the session closes.

---

## Domain C: Ephemeral Session State

**Rule: This domain does not persist. Anything that matters must be moved to Domain A before the session closes.**

### What belongs here

- Working context during active session
- Scratch files not yet reviewed
- Temporary tool outputs not yet evaluated
- Half-formed ideas not yet decided

### What does NOT belong here

- Decisions without reasoning
- Guesses presented as facts
- Preferences presented as rules
- Notes that would matter to the next agent

---

## Storage boundary rules

### Rule 1: Cross-platform portability test

Every file in Domain A must survive this test:

> If we switched from Claude Code to OpenClaw tomorrow, would this file still be correct and complete?

If the answer is no, the file either:
- Has platform-specific assumptions it shouldn't have, or
- Belongs in Domain B

### Rule 2: The handoff test

Every file in Domain A must survive this test:

> If a new agent read only this file, could it work productively on the project without asking a human for context?

If the answer is no for a STATUS or WORKBENCH file, that file is not complete enough.

### Rule 3: The decision completeness test

Every file in decisions/ must contain:

1. What was decided
2. Why this was chosen
3. What was rejected and why
4. When to revisit

If any of these four is missing, the file is incomplete.

### Rule 4: The rule story test

Every file in rules/ must answer:

> Why does this rule exist?

If the answer is "because it's best practice" without a story, it probably doesn't belong here. Rules in Domain A should come from real mistakes, not theoretical best practices.

### Rule 5: The archive reason test

Every item in archive/ must still answer:

> Why does this exist in the archive?

If the answer is "I didn't know what to do with it," it probably shouldn't be archived — it should either be in Domain A or deleted.

---

## Common boundary violations

### Violation 1: Platform assumptions in Domain A

**Wrong:**
```
STATUS.md: "This project uses Claude Code's auto-memory feature."
```

**Right:**
```
STATUS.md: "This project maintains a shared WORKBENCH that all platforms read on session start."
```

### Violation 2: Personal preferences in Domain A

**Wrong:**
```
rules/20-engineering.md: "The agent should always respond in Chinese."
```

**Right:**
```
This belongs in Domain B (agent identity), not Domain A.
```

### Violation 3: Handoff mixed with STATUS

**Wrong:**
```
STATUS.md contains: "Yesterday the agent was working on X but ran into issue Y and we haven't solved it yet."
```

**Right:**
```
STATUS.md: "The project is currently in state Z."
WORKBENCH.md: "The agent was working on X, hit issue Y, and here is the current state."
handoff/: If switching agents, write a proper handoff record.
```

### Violation 4: Decisions without reasoning

**Wrong:**
```
decisions/2026-03-15-database-choice.md: "We chose PostgreSQL."
```

**Right:**
```
decisions/2026-03-15-database-choice.md:
- Decision: Use PostgreSQL for primary storage
- Why: Needed JSON support, atomic transactions, and we already had Supabase
- Rejected: SQLite (not scalable), MongoDB (overkill for our schema)
- Revisit if: Transaction volume exceeds X or we need real-time subscriptions
```

---

## Quick reference: Where does this go?

| Content | Domain A | Domain B | Domain C |
|---|---|---|---|
| Project overview | ✅ STATUS.md | | |
| Current working state | ✅ WORKBENCH.md | | |
| Major decision | ✅ decisions/ | | |
| Cross-agent handoff | ✅ handoff/ | | |
| Lesson from mistake | ✅ rules/ | | |
| Codebase structure | ✅ codebase/ | | |
| Old decision | ✅ archive/ | | |
| Agent identity | | ✅ SOUL.md / CLAUDE.md | |
| Agent preferences | | ✅ agent-private | |
| Session scratch notes | | | ✅ ephemeral |
| Platform-specific config | | ✅ per-platform | |
|临时 hypotheses | | | ✅ ephemeral |

---

## The single most important rule

> **If in doubt, write it to Domain A before the session closes.**

The cost of a file being in the wrong domain is low. The cost of a decision, lesson, or handoff being lost because it stayed in Domain C is high.

Every session end should trigger this question:

*"Is there anything in Domain C that should move to Domain A?"*
