# Data Rules

## Rule: Exchange WebSocket must use the correct API base URL

**Rule:** Monitor connects to `wss://stream.exchange.com/ws` — NOT the REST API URL
**Why it exists:** First integration failed for 3 hours because the WebSocket URL was being constructed from the REST base URL. The two APIs are completely separate endpoints. Confusing them is a persistent mistake in exchange integrations.
**What happens if violated:** WebSocket fails to connect, no data received, scanner runs but emits no signals
**Last verified:** 2026-01-20

## Rule: Price data from WebSocket is raw, not adjusted

**Rule:** Prices received from WebSocket are raw ticker prices. Do not treat them as adjusted for splits or dividends.
**Why it exists:** When a futures contract had a funding settlement, the WebSocket price briefly showed a spike. Without context, this looked like a signal trigger. In reality it was just the settlement event.
**What happens if violated:** False positive signals during settlement events
**Last verified:** 2026-02-10

## Rule: Volume data is in quote currency, not base currency

**Rule:** When computing volume ratios, the volume field from the exchange ticker is in quote currency (e.g., USDT). If you need base currency volume (e.g., BTC), multiply by price.
**Why it exists:** The volume spike detection was off by a factor of ~50x because the wrong unit was used. The exchange reports volume in USDT, not in BTC. Mixing these gives completely wrong volume ratios.
**What happens if violated:** T1 trigger fires at wrong thresholds — either too many or too few signals
**Last verified:** 2026-02-15

## Rule: Funding rate data may return NaN — handle gracefully

**Rule:** T3 trigger funding rate API may return NaN for certain contract types. Check for NaN before using in calculations.
**Why it exists:** T3 was designed and deployed, then immediately started emitting NaN for inverse contracts. The scanner crashed when trying to compute z-score with NaN.
**What happens if violated:** Scanner crashes on pairs with missing funding rate data
**Last verified:** 2026-03-15 — T3 currently disabled pending data source fix
