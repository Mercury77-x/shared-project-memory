# Portable Agent Memory — Architecture

This document describes the full architecture of the shared project memory system.

---

## 1. Core principle

> **Separate agent identity from project truth.**

Every AI coding project generates two kinds of information:

1. **Agent-private information** — identity, personal style, session-specific observations, non-project knowledge
2. **Project truth** — decisions made, current status, rules that govern the project, lessons learned, handoff records

Agent-private information belongs to the agent. Project truth belongs to the project.

The architecture exists to make this separation explicit, durable, and portable across agents and platforms.

---

## 2. The six layers

The system is built from six layers, stacked from most specific to most generic.

```
┌─────────────────────────────────────────────┐
│  Layer 6: Retrieval & Cold Archive           │
│  Semantic search, manual read, long-term    │
├─────────────────────────────────────────────┤
│  Layer 5: Lifecycle Hooks                    │
│  SessionStart, PreCompact, Stop              │
├─────────────────────────────────────────────┤
│  Layer 4: Experience Feedback               │
│  Pitfalls, corrections, lessons learned      │
├─────────────────────────────────────────────┤
│  Layer 3: Shared Project Truth  ◀ CORE      │
│  STATUS, WORKBENCH, decisions, handoff,      │
│  rules, codebase map                         │
├─────────────────────────────────────────────┤
│  Layer 2: Project Recovery Entry             │
│  How new windows restore in 30 seconds       │
├─────────────────────────────────────────────┤
│  Layer 1: Agent Identity & Rules             │
│  How each agent behaves, communicates,       │
│  and what it must not do                     │
└─────────────────────────────────────────────┘
```

### Layer 1: Agent Identity & Rules

Each agent platform has its own way of defining agent identity.

**What it contains:**
- Identity: who the agent is, its role, its name
- Communication style: how it talks to the human, how it reports status
- Operating rules: what it must do before stopping, what it must not do without approval
- Boundary rules: who owns which decisions, when to escalate

**Examples:**
- OpenClaw: `SOUL.md`, `USER.md`, `IDENTITY.md`, `AGENTS.md`
- Claude Code: `CLAUDE.md`
- Platform-specific: rules files, startup scripts, hook configurations

**Why it matters:**
An agent without identity is just a generic model. Identity is what makes an agent consistent across sessions.

---

### Layer 2: Project Recovery Entry

Every new window, new agent, or resumed session must be able to restore project context within ~30 seconds.

**What it contains:**
- Current status at a glance: what's happening, what's next, what's blocked
- Recent significant changes: last 3-5 commits or decisions
- What the human is expecting: ongoing tasks, priorities
- Agent's own state: where it left off if work was interrupted

**The key artifact: WORKBENCH**

The WORKBENCH is the single most important file in this layer. It is what gets injected on session start.

A good WORKBENCH answers:
- What is the project right now?
- What am I supposed to be doing?
- What is blocked and why?
- What has happened in the last session?

**Anti-pattern:**
Most projects have no WORKBENCH. When a new window opens, the agent gets dump of old chat logs and must re-orient from scratch. That is time wasted and context lost.

---

### Layer 3: Shared Project Truth — THE CORE

This is the center of the whole architecture.

Everything in this layer is:
- **Shared** — read by all agents, not private to one
- **Canonical** — if memory conflicts with this, this wins
- **Portable** — survives platform switches, window closes, model changes

**What it contains:**

#### STATUS.md
The project dashboard. Answers:
- What is this project?
- What is the current state of the project?
- What has been deployed, built, or shipped?
- What are the known issues or limitations?
- What are the next priorities?

Think of it as the project's living README — updated continuously, not written once and forgotten.

#### WORKBENCH.md
The current working context. Answers:
- What is happening right now?
- What comes next?
- What is blocked?
- What decisions are pending?

This is the file that gets injected on SessionStart.

#### decisions/
A directory of major decisions made, with reasoning.

For every significant decision, there should be a file that records:
- What was decided
- Why that approach was chosen
- What alternatives were considered and rejected
- Under what conditions this decision should be revisited

This is the most commonly missing layer in real projects. It is also the most valuable for new agents joining mid-project.

#### handoff/
Cross-agent and cross-platform handoff records.

When Agent A hands off to Agent B, or when you migrate from Claude Code to OpenClaw, the handoff directory contains the minimum viable context transfer.

It answers:
- Where did we leave off?
- What is the current state of each component?
- What is unfinished and what are the risks?
- What does the next agent need to know before starting?

#### rules/
Project-specific discipline and checklists.

These are not generic rules. These are rules that emerged from real mistakes, real bugs, or real decisions in this specific project.

Examples from a real project:
- "Redis set() uses expire= not ex= — this has caused a production incident"
- "API calls must use fapi.binance.com not api.binance.com — mixing these caused wrong data in production"
- "Settings changes must be verified in three places before deploying"

Rules should be specific, not generic. Every rule should have a story behind it.

#### codebase/
Structural documentation of the codebase.

This answers:
- What are the main modules and what does each do?
- What is the initialization order?
- Where does data flow start, and where does it end?
- What are the critical paths?

The best version of this is auto-generated or semi-auto-generated from the codebase, not hand-written from scratch.

#### archive/
Cold storage for things that are no longer active but too valuable to delete.

Examples:
- Old approaches that were tried and rejected
- Decisions that were reversed and why
- Legacy patterns that still exist in the codebase but are being phased out

---

### Layer 4: Experience Feedback

Projects that learn have a feedback mechanism. Mistakes made once should not be made twice.

**What it contains:**
- **Pitfall records** — bugs caught, causes identified, fixes applied
- **Human corrections** — when the human纠正ed the agent's approach and why
- **Preference records** — what the human likes, what they don't, what they specified
- **Dev workflow lessons** — what slowed down development and how it was addressed

**How it works:**

Every time a significant mistake is made and caught:
1. The agent documents what happened, what the root cause was, what was done to fix it
2. This is written to a feedback file or to rules/
3. On every new session, rules are re-loaded so the agent doesn't repeat the same mistake

This layer is what turns "learning from conversation" into "learning from experience."

**Anti-pattern:**
Most projects store corrections in chat history. They are effectively lost after a few sessions.

---

### Layer 5: Lifecycle Hooks

Automated triggers that run at specific points in the session lifecycle.

The three most important hooks:

#### SessionStart
**When:** A new window opens or a session resumes.

**What it does:**
- Injects WORKBENCH.md into context
- Optionally runs a quick status check
- Confirms the project is in the expected state

This is what makes "new window in 30 seconds" possible.

#### PreCompact
**When:** The context is about to be compressed.

**What it does:**
- Warns the agent that compression is coming
- Prompts the agent to archive anything not yet written
- Suggests opening a new window if context is critically full

This prevents the most common failure mode: context compresses, valuable working state disappears, agent resumes without it.

#### Stop
**When:** A session is ending or being stopped.

**What it does:**
- Triggers the archive checklist:
  - Is WORKBENCH up to date?
  - Are new lessons written to feedback or rules?
  - Are there pending handoffs that need to be documented?
  - Is there an unfinished task that needs a progress note?
- Writes everything important to persistent storage before the session closes

This is the most neglected hook and the most valuable one. Sessions that don't run a Stop hook reliably are sessions where learning is lost.

---

### Layer 6: Retrieval & Cold Archive

Even well-structured memory needs to be findable.

**What it contains:**
- Semantic search index (if embedding provider is available)
- Keyword search index
- Manual read paths for cold archives
- Routing tables for "I don't know where this is" scenarios

**The routing strategy:**

When an agent needs to find something, it follows a priority order:

1. **Basic Memory / semantic search** — for fuzzy queries like "did we discuss X before?"
2. **Routing table + grep** — when you know approximately where something lives
3. **Manual read of cold archive** — for historical items that are no longer active

If semantic search is unavailable (no API key, provider down), the routing table + grep fallback ensures the system still works.

**Anti-pattern:**
Most projects rely entirely on chat history search, which is slow, unreliable, and not structured.

---

## 3. How the layers connect

```
Human starts new window
        │
        ▼
Layer 5: SessionStart hook
        │  Injects WORKBENCH + recent context
        ▼
Layer 2: Project Recovery Entry
        │  Agent knows: who am I, where are we, what's next
        ▼
Layer 1: Agent Identity & Rules
        │  Agent knows: how to behave, what to遵守
        ▼
Layer 3: Shared Project Truth
        │  Agent reads: decisions, STATUS, rules, handoffs
        ▼
Agent works, generates new information
        │
        ▼
Layer 4: Experience Feedback
        │  Lessons written back to rules/ or feedback/
        ▼
Layer 3: Shared Project Truth
        │  STATUS and decisions updated
        ▼
Session ending → Layer 5: Stop hook
        │  Everything important archived
        ▼
Layer 6: Retrieval indexes updated
```

---

## 4. Platform adapters

The architecture does not assume a single agent platform. Each platform接入s the shared layers differently.

### Claude Code adapter

- Identity: `CLAUDE.md`
- Startup: inject WORKBENCH via hook or manual read
- Lifecycle hooks: available via plugin or script
- Retrieval: Basic Memory MCP or manual

### OpenClaw adapter

- Identity: `SOUL.md`, `USER.md`, `IDENTITY.md`
- Startup: workspace-level auto-load + SessionStart hook
- Lifecycle hooks: via agent configuration
- Retrieval: Basic Memory + recall system

### Cross-platform rules

1. **Shared truth is read-only from all platforms** — no platform writes directly to shared truth in a platform-specific format
2. **Each platform maintains its own identity layer** — private to that platform, not shared
3. **Handoff is platform-agnostic** — handoff files use a canonical format that any platform can read
4. **Migration is one-directional or bidirectional** — depending on whether you are moving permanently or running in parallel

---

## 5. Storage boundaries

### Belongs in shared project truth (Layer 3)
- Decisions with reasoning
- Current project status
- WORKBENCH
- Handoff records
- Rules that came from real mistakes
- Codebase structure
- Archived lessons

### Belongs in agent-private layer (Layer 1)
- Agent identity and persona
- Communication style preferences
- Session-specific observations
- Personal notes that don't outlive the session

### Does NOT belong anywhere in this system
-一次性 chat noise with no lasting value
- Unverified guesses about the project
- Platform-specific configuration that would corrupt shared truth if migrated
- Private human information that was never meant to be project knowledge

---

## 6. Design principles

### Principle 1: Project truth is the anchor
Everything else can be per-agent. But if the shared truth layer is lost or inconsistent, the entire project's continuity breaks. Protect it accordingly.

### Principle 2: Structure before automation
Do not build hooks, automation, or smart features on top of an undefined structure. The shared truth layer must be stable and consistent before any automated retrieval or injection is built on top of it.

### Principle 3: Decisions must have reasoning
A decision without reasoning is a fact. A fact without context is useless to a new agent. Every significant decision should record why.

### Principle 4: Rules must have stories
Generic rules are forgotten. Rules that say "this caused a production incident" are remembered. Write rules as lessons, not as mandates.

### Principle 5: The Stop hook is not optional
The single highest-leverage action in this entire architecture is the Stop hook reliably writing WORKBENCH and feedback before the session closes. Everything else depends on this.

### Principle 6: Portability is a feature, not a goal
The architecture is designed to survive platform switches. Every layer should be evaluated against: "if we switched agent platforms tomorrow, would this layer still work?"

---

## 7. How to adopt incrementally

You do not need to implement all six layers on day one.

**Minimum viable adoption (start here):**
1. Create `STATUS.md` — what is this project, where does it stand
2. Create `WORKBENCH.md` — what is happening now, what comes next
3. Set up a SessionStart injection so new windows read these files

**Add decision tracking:**
4. Start a `decisions/` directory — record major decisions with reasoning

**Add experience feedback:**
5. Add `rules/` with project-specific pitfalls — things your team has learned the hard way

**Add lifecycle hooks:**
6. Set up Stop hook to update WORKBENCH before closing

**Add retrieval:**
7. Add semantic search or routing table for historical lookup

**Add cross-platform adapter:**
8. When running in parallel with another platform, align on shared truth layer and maintain separate identity layers

Each step adds value independently. You do not need to wait for the full system to be in place.
