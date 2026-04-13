# Decision: Four-Trigger Signal Detection Architecture

**Date:** 2026-02-01
**Status:** Active

## What was decided

Adopted a four-trigger architecture for signal detection instead of a single composite trigger.

- T1: Volume spike (>3x 24h average volume in 1h)
- T2: Price change (>5% price movement in 1h)
- T3: Funding rate anomaly (funding rate exceeds threshold)
- T4: Basis Z-Score (spot-futures basis deviation)

## Why this approach was chosen

- Each trigger is independent — a signal can fire on T1 alone, T2 alone, or a combination
- Independent triggers allow granular analysis — which trigger type has the best hit rate?
- Adding a new trigger type later is additive, not a rewrite
- Composite triggers (requiring multiple conditions simultaneously) had very low signal volume in early testing

## What alternatives were considered

- **Rejected: Single composite trigger** — requiring multiple conditions reduced signal volume too much
- **Rejected: Only T1+T2** — T3 and T4 add meaningful coverage for different market conditions
- **Rejected: More than four triggers** — complexity increases without proportional signal quality improvement

## When to revisit this decision

- If T3 data source remains unreliable after the second source investigation
- If T4 (basis Z-Score) proves to be redundant with T2 in practice

## Related decisions

- 2026-03-15: T3 deployment deferred due to data source reliability
