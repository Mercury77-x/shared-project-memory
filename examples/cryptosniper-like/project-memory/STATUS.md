# Project Status

**Project name:** CoinPulse
**Type:** Crypto price alerts and signal system
**What it does:** Monitors crypto pairs, detects anomalies, classifies market regime, generates scored signals, pushes to Discord
**Stage:** Active development — backend deployed, frontend in progress

## Current State

- [x] Real-time price monitoring via exchange WebSocket
- [x] Volume spike detection (T1: >3x average volume)
- [x] Price change detection (T2: >5% in 1h)
- [x] Market regime classification (accumulation/distribution/trend/range)
- [x] Signal scoring and Discord push
- [x] Signal persistence to database
- [ ] Frontend dashboard
- [ ] Backtesting framework
- [ ] Multi-exchange support (currently only one exchange integrated)
- [ ] Funding rate anomaly detection (T3 trigger — designed but not deployed)

## Core Components

### scanner/monitor.py
- **Status:** Deployed and running
- **Description:** Real-time WebSocket connection to exchange, price tick processing
- **Owner:** Implementer agent

### scanner/triggers.py
- **Status:** Deployed and running
- **Description:** Four trigger types (T1: volume spike, T2: price change, T3: funding rate, T4: basis z-score)
- **Owner:** Implementer agent

### scanner/confirmers.py
- **Status:** Deployed and running
- **Description:** Four confirmer types (C1-C4: trend, momentum, volume, flow)
- **Owner:** Implementer agent

### scanner/scenario_classifier.py
- **Status:** Deployed and running
- **Description:** Classifies market regime based on price action and volume
- **Owner:** Architect agent

### scanner/scoring.py
- **Status:** Deployed and running
- **Description:** Computes signal score from regime, direction, volume, momentum factors
- **Owner:** Architect agent

### bot/discord_sender.py
- **Status:** Deployed and running
- **Description:** Formats signal into Discord embed and sends to channels
- **Owner:** Implementer agent

### db/schema.sql
- **Status:** Deployed
- **Description:** Signals table with 47 columns covering price, volume, regime, scoring
- **Owner:** Architect agent

### frontend/
- **Status:** Not started
- **Description:** Web dashboard for signal stream and analytics
- **Owner:** Not assigned

## Known Issues & Limitations

- Single exchange only — cannot monitor pairs not available on this exchange
- T3 (funding rate) trigger not deployed — data source unreliable
- No backtesting — signal quality unknown without historical data
- Discord push threshold (Grade ≥ B) is a heuristic, not validated
- No rate limit handling — if exchange API rate limits, the scanner crashes

## Next Priorities

1. Fix rate limit handling in monitor.py (current crash on 429)
2. Add second exchange integration
3. Design frontend dashboard (start with signal stream view)
4. Build backtesting framework

## Recent Milestones

- 2026-01-15: Real-time WebSocket monitoring working
- 2026-02-01: Four trigger types designed and implemented
- 2026-02-20: Market regime classifier deployed
- 2026-03-10: Signal scoring deployed
- 2026-03-25: Discord integration working
- 2026-04-05: Database persistence complete

## Key Links

- Repository: `https://github.com/fictional/coinpulse`
- Deployed backend: Render (backend) + Redis (caching)
- Discord: Project channel (internal)
- Exchange API docs: [fictional exchange docs link]
