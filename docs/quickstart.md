# Quickstart — Adopt Project Memory in 10 Minutes

This guide gets you from zero to a working project memory layer in 10 minutes.

---

## Step 1: Pick your scenario

**I have an existing project with Claude Code or OpenClaw**
→ Go to [bootstrapping-an-existing-project.md](bootstrapping-an-existing-project.md)

**I am starting a new project**
→ Start here, Step 2 below

**I want to migrate from Claude Code to OpenClaw (or vice versa)**
→ Go to [claude-code-openclaw-migration.md](claude-code-openclaw-migration.md)

---

## Step 2: Create the memory directory

In your project root, create a `project-memory/` directory:

```bash
mkdir project-memory
cd project-memory
mkdir decisions rules handoff codebase archive
```

Or copy the template from this repo:

```bash
cp -r templates/shared-project/* /path/to/your/project/
```

---

## Step 3: Fill in the minimum viable files

You need exactly two files to have a working system:

### 3a. STATUS.md — What is this project?

Fill in:
- What your project does
- What its current state is
- What the next priorities are

### 3b. WORKBENCH.md — What is happening now?

Fill in:
- What you are currently working on
- What comes next
- What is blocked

**Do this now, even if the content is sparse. The file existing is better than the file being perfect.**

---

## Step 4: Configure your agent to read WORKBENCH on start

### For Claude Code

Add to your `CLAUDE.md`:

```markdown
## Session Start
Before starting work, read `project-memory/WORKBENCH.md` and `project-memory/STATUS.md`.
```

### For OpenClaw

Set up your SessionStart hook to read the WORKBENCH file. See [adapters/openclaw.md](adapters/openclaw.md) for full instructions.

---

## Step 5: Configure your agent to update WORKBENCH on stop

### For Claude Code

Add to your `CLAUDE.md`:

```markdown
## Before stopping
Update `project-memory/WORKBENCH.md` with:
- What happened this session
- What comes next
- Any new decisions or rules that were made
```

### For OpenClaw

See the Stop hook configuration in [adapters/openclaw.md](adapters/openclaw.md).

---

## Step 6: Make your first decision entry

Pick one significant decision your project has made. It doesn't have to be documented anywhere yet.

Create `project-memory/decisions/YYYY-MM-DD-short-title.md` with:
- What was decided
- Why this approach was chosen
- What was rejected and why

See [storage-contract.md](storage-contract.md) for what belongs in decisions/.

---

## What you have now

After completing these 6 steps:
- New sessions restore context in ~30 seconds
- Decisions are preserved with reasoning
- Current state is always documented
- You have the foundation for adding rules, handoffs, and cross-platform support

---

## What to add next

**If you have time immediately:** Add `rules/` entries for mistakes you've already made. If you've ever said "we should have..." or "I can't believe we forgot to..." — write it down.

**If you have a complex project:** Add `codebase/` to document module structure and data flow.

**If you work with multiple agents:** Set up `handoff/` and the Stop hook to make agent-to-agent handoffs explicit.

**If you want to use multiple platforms:** Read [claude-code-openclaw-migration.md](claude-code-openclaw-migration.md) for the parallel usage protocol.

---

## The only rule that matters

> **Write to project-memory before you stop. Read it before you start.**

Everything else in this architecture depends on this one habit.
