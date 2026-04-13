# cryptosniper-like — Example: Complex Multi-Agent Crypto Alerts Project

This is a fictional complex crypto alerts project used to demonstrate the shared project memory architecture at full complexity.

**It has no relation to any real crypto trading project. All content is fictional and illustrative.**

---

## What this example demonstrates

1. A complex project with multiple components (scanner, signal engine, Discord bot, database)
2. Full six-layer architecture in use — not just STATUS and WORKBENCH, but decisions/, rules/, handoff/, codebase/, archive/
3. Realistic multi-agent collaboration — architect agent + implementation agent
4. What a mature project memory layer looks like after months of development
5. How rules accumulate from real incidents and bugs

## Project fictional summary

**Name:** CoinPulse
**Type:** Crypto price alerts and signal system
**What it does:** Monitors cryptocurrency pairs across exchanges, detects price anomalies, generates signals, sends Discord alerts
**Stage:** Active development, partially deployed
**Team:** 1 human product owner + 2 AI coding agents (Architect + Implementer)

**Fictional scope:**
- Monitor top 100 crypto pairs on two exchanges
- Detect price spikes, volume surges, and funding rate anomalies
- Classify signals into market regime categories (accumulation, distribution, trend, range)
- Score signals and push to Discord channels
- Store all signals in database for backtesting

## Files in this example

This directory contains the **project memory layer only**.

```
cryptosniper-like/
├── scanner/                  ← [fictional] actual application code
├── project-memory/           ← shared truth layer
│   ├── STATUS.md
│   ├── WORKBENCH.md
│   ├── decisions/
│   ├── rules/
│   ├── handoff/
│   ├── codebase/
│   └── archive/
└── README.md
```

## How this differs from minimal-web-app

| Aspect | minimal-web-app | cryptosniper-like |
|---|---|---|
| Complexity | Single developer, simple stack | Multi-agent, multiple exchanges, real-time data |
| Memory layers used | STATUS, WORKBENCH, basic decisions | All 6 layers + full rules |
| Decision density | 2 decisions | 8+ decisions across architecture, signals, data |
| Rules origin | Few lessons learned | Multiple incidents, bugs, deployment failures |
| Handoff frequency | Occasional | Every agent session |
| Archive | Empty | Active archive of rejected approaches |

This example shows what the architecture looks like at maturity, not at startup.
