# Workbench

**Last updated:** 2026-04-12
**Last session by:** Architect agent
**Project:** CoinPulse

## Current Status

**What is happening right now:**

Working on the rate limit handling issue. The scanner crashes when the exchange returns HTTP 429. Need to add retry with exponential backoff and circuit breaker pattern.

**What comes next:**

1. Fix rate limit handling (add backoff + circuit breaker)
2. Investigate T3 funding rate data source reliability
3. Begin frontend dashboard design

**What is blocked:**

- T3 trigger deployment blocked by unreliable data source — needs decision on whether to fix or drop

## Recent Changes

- 2026-04-08: Discord push threshold changed from Grade ≥ C to Grade ≥ B (reduced noise)
- 2026-04-05: Database persistence shipped — all signals now stored
- 2026-04-02: Memory scoring module refactored — direction calculation was wrong for inverse contracts
- 2026-03-28: Signal scoring algorithm redesigned (replaced 5-factor model with 3-factor model)

## Open Issues

- Scanner crashes on exchange rate limit (HTTP 429) — needs circuit breaker
- T3 funding rate data returning NaN for some pairs — data source issue
- Frontend not started — no dedicated owner

## Notes for the next agent

The T3 issue is complicated. The funding rate API endpoint exists but returns inconsistent data. Before dropping T3 entirely, check if the data source is a rate limit issue vs. a genuine data gap. There is a potential decision here: try a second data source before abandoning T3.

The Discord push threshold change (from C to B) reduced push volume by ~40%. This was a good change based on user feedback. Document this in decisions/ when you have a chance.
