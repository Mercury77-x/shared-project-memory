# Decision: Replace 5-Factor Scoring with 3-Factor Scoring

**Date:** 2026-03-28
**Status:** Active

## What was decided

Replaced the 5-factor scoring model (PE, EF, TRP, DE, EDP) with a simplified 3-factor model.

New scoring factors:
- Direction (D): Is the signal direction confirmed by price action?
- Volume (V): Is volume supporting the move?
- Regime (R): Is the market regime consistent with the signal?

Final score: weighted combination of D, V, R → Grade A/B/C/D/F

## Why this approach was chosen

- The 5-factor model (PE, EF, TRP, DE, EDP) showed counterintuitive factor weights in backtesting — EF (execution factor) was negatively correlated with hit rate (higher EF = lower hit rate), which is backwards
- Factors were interdependent — PE influenced the other factors, making them not independent
- Three factors are independently measurable and interpretable
- Simpler model is easier to debug and improve

## What alternatives were considered

- **Rejected: Keep 5-factor and recalibrate** — the fundamental issue was factor design, not calibration
- **Rejected: Remove PE only** — PE (probability estimate) was the most problematic factor; keeping it would still distort the score
- **Rejected: ML-based scoring** — overfitting risk with limited backtesting data

## When to revisit this decision

- If backtesting data grows to >10,000 signals — ML scoring may become viable
- If the three factors consistently show unexpected relationships

## Related decisions

- 2026-02-15: 5-factor model initially adopted (now archived)
- 2026-04-08: Discord threshold changed to Grade ≥ B

## Archive note

See `archive/` for the original 5-factor model design and backtesting results.
