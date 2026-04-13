# Codebase

## Module responsibility map

| Module | Responsibility | Key files |
|---|---|---|
| scanner/monitor.py | WebSocket connection to exchange, raw tick processing | monitor.py, connection.py |
| scanner/triggers.py | T1-T4 trigger detection | triggers.py, conditions.py |
| scanner/confirmers.py | C1-C4 signal confirmation | confirmers.py |
| scanner/scenario_classifier.py | Market regime classification | classifier.py |
| scanner/scoring.py | D-V-R three-factor scoring | scoring.py, grade.py |
| bot/discord_sender.py | Format and send Discord notifications | sender.py, embeds.py |
| db/ | Database schema and queries | schema.sql, queries.py |
| config/ | Configuration loading | settings.yaml, loader.py |
| tests/ | Unit and integration tests | (currently minimal) |

## Initialization order

1. config/loader.py — load settings.yaml, resolve environment variables
2. db/queries.py — initialize database connection, run migrations
3. scanner/monitor.py — establish WebSocket connection
4. scanner/triggers.py — register trigger conditions
5. scanner/confirmers.py — attach confirmers to triggers
6. scanner/scoring.py — initialize scoring model
7. scanner/scenario_classifier.py — initialize regime classifier
8. bot/discord_sender.py — initialize Discord client
9. Main loop starts

## Data flow

```
Exchange WebSocket
    │
    ▼
monitor.py (raw tick)
    │
    ▼
triggers.py (T1-T4 condition check)
    │
    ├──→ [trigger fires] → confirmers.py (C1-C4 check)
    │                            │
    │                            ▼
    │                     scenario_classifier.py (regime)
    │                            │
    │                            ▼
    │                     scoring.py (D-V-R score → Grade)
    │                            │
    │                            ▼
    │                     discord_sender.py (push if Grade ≥ B)
    │                            │
    │                            ▼
    │                     db/queries.py (persist signal)
    │
    └──→ [no trigger] → monitor.py (wait for next tick)
```

## Critical paths

- **Path 1:** WebSocket tick → trigger → confirmer → score → Discord push
  - This is the main signal pipeline. If any step in this chain fails silently, no signal is emitted.
- **Path 2:** WebSocket disconnect → monitor reconnect → resume
  - If the exchange WebSocket drops, the monitor must reconnect automatically. This is not yet robust (see open issue: rate limit handling).

## External dependencies

- Exchange WebSocket API: real-time price and volume data
- Exchange REST API: historical data for backtesting (planned)
- Discord webhook: push notifications
- SQLite: signal persistence (production: PostgreSQL on Render)
