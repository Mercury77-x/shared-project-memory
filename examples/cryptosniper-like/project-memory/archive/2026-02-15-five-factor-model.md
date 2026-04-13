# Archive: 5-Factor Scoring Model (Rejected)

**Date originally active:** 2026-02-15
**Date archived:** 2026-03-28
**Reason for archive:** Replaced by 3-factor model due to counterintuitive factor behavior in backtesting

---

## Original design

Five-factor scoring model:
- **PE** (Probability Estimate): Estimated probability of signal being correct
- **EF** (Execution Factor): Estimated ease of execution based on liquidity
- **TRP** (Trap Probability): Estimated likelihood the signal is a bull/bear trap
- **DE** (Direction Engine): Price action direction confirmation
- **EDP** (Early Detection Priority): How early in a move the signal fires

Score = weighted combination → Grade A/B/C/D/E/F

## Why it was rejected

Backtesting on 2,800 signals over 6 weeks showed:
- EF (Execution Factor) was **negatively** correlated with hit rate — higher EF → lower accuracy
- This is backwards from the intended design
- PE and EDP were not independently measurable — they influenced each other
- The model was overfit to the training period

## What was kept

- The regime classification (Accumulation/Distribution/Trend/Range) was kept — it was the most predictive single factor
- Direction engine (DE) became the new "D" factor in the 3-factor model

## Backtesting data

Archived in `archive/backtesting-2026-03/`
- 2,847 signals analyzed
- 6-week window: 2026-02-01 to 2026-03-15
- Hit rate by regime: Accumulation 52.3%, Distribution 48.1%, Trend 54.2%, Range 41.7%
