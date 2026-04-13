# rules/

> Project-specific discipline, checklists, and lessons learned go here.
> Rules here come from real mistakes, not theory.
> Each rule should answer: why does this rule exist?

## Core rules (`00-core.md`)

> Non-negotiable rules that apply to all work on this project.

## Data rules (`10-data.md`)

> Rules about data sources, formats, units, and validation.
> Every rule here should cite a real incident or mistake.

## Engineering discipline (`20-engineering.md`)

> Engineering patterns, deployment rules, code change procedures.
> Every rule here should cite a real incident or lesson.

## Review checklists (`30-review.md`)

> Things to check before committing, deploying, or releasing.
> Format: checklist item + why it matters.

---

## Rule template

```markdown
## [Rule title]

**Rule:** [the rule]
**Why it exists:** [story — what mistake or incident created this rule]
**What happens if violated:** [consequence]
**Last verified:** YYYY-MM-DD
```
