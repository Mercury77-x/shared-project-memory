# Engineering Discipline

## Rule: All configuration lives in settings.yaml, not in code

**Rule:** No hardcoded thresholds, API keys, or feature flags in Python files. All configurable values go in settings.yaml.
**Why it exists:** During the T1 volume threshold change, someone edited the threshold directly in triggers.py. Two weeks later, no one could remember why a threshold was set to 3.0 instead of 2.5. Settings.yaml exists so that decisions about thresholds are documented alongside the values.
**What happens if violated:** Configuration becomes untrackable, threshold changes cannot be audited, debugging requires reading code
**Last verified:** 2026-02-20

## Rule: Database schema changes require a migration, not a drop-and-recreate

**Rule:** If adding a new column to signals table, write an ALTER TABLE statement. Do not drop the table and recreate.
**Why it exists:** When the scoring columns were added to the signals table, the table was dropped and recreated to simplify the schema. All historical signal data was lost. This was discovered 3 weeks later when someone tried to run a backtest.
**What happens if violated:** Historical data loss — especially bad for signal quality analysis
**Last verified:** 2026-04-05 — migration procedure now documented

## Rule: Before deploying, verify the app runs locally with production settings

**Rule:** Run the scanner locally with settings.yaml pointed at production endpoints before deploying.
**Why it exists:** Multiple deployments have succeeded but the scanner emitted no signals because the WebSocket subscription list was empty in production config. Local verification with production config would have caught this.
**What happens if violated:** Deployment succeeds but scanner is silent, wasting time on false deployment confidence
**Last verified:** 2026-03-25

## Rule: Add new database columns at the end of the INSERT statement

**Rule:** When adding a new column to signals, add it to the end of the INSERT statement and the end of the SELECT.
**Why it exists:** When sentiment_score was added, it was inserted at position 3 in the INSERT but the code was reading column index 2. Result: sentiment_score was always null in queries because the wrong column index was being read.
**What happens if violated:** New columns are null in all database queries, data appears missing even though it was written
**Last verified:** 2026-04-08
