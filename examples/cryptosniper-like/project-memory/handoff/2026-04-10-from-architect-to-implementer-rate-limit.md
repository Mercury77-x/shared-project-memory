# Handoff: Rate Limit Handling Fix

**Date:** 2026-04-10
**From:** Architect agent
**To:** Implementer agent
**Status:** Pending

## Current state of the rate limit issue

The scanner crashes when the exchange returns HTTP 429. The crash is unhandled — no exception handler catches the 429, so the entire scanner process terminates.

Current behavior:
- WebSocket connection is established
- Exchange returns 429 on a REST API call (used for historical data fetch)
- Exception propagates up, scanner terminates
- Discord alerts stop
- No automatic recovery

## What is unfinished

Design the rate limit handling solution. Implementer was asked to investigate and propose an approach, but the session ended before a decision was made.

## Known risks

- If the exchange rate limits persist, the scanner will continue to crash repeatedly
- No circuit breaker currently exists — the scanner will hammer the exchange on retry
- Backoff strategy not defined — if we just add sleep and retry, we don't know what intervals to use

## What the next agent needs to know before starting

1. The crash happens in `monitor.py` when `exchange.fetch_historical_recent()` returns 429
2. The crash is NOT in the WebSocket connection itself — WebSocket rate limits are different from REST rate limits
3. The exchange documentation says: "429 indicates you have exceeded the rate limit. Implement exponential backoff with a maximum of 60 seconds."
4. The Redis cache is being used to store the last known state — if the scanner crashes, the Redis state may be stale
5. A circuit breaker pattern is recommended — after N consecutive 429s, stop making requests for a cooldown period

## What success looks like

- Scanner does NOT crash on 429
- After a 429, the scanner backs off exponentially and retries
- After too many consecutive 429s, the scanner enters a cooldown state and periodically checks if the exchange is available again
- During cooldown, the Discord channel receives a system alert: "Scanner entering cooldown mode due to exchange rate limit"
- The cooldown state is logged to Redis so that if the scanner is restarted, it knows it's in cooldown
