# Engineering Discipline

## Rule: Test before you commit, not after

**Rule:** Run the app locally and manually test the feature before marking it done and committing
**Why it exists:** The first deployment was attempted before anyone ran the app locally with the new changes. The Render failure (startup command mismatch) would have been caught if someone had tested locally first.
**What happens if violated:** Bugs reach deployment, CI catches nothing, time wasted on rollback
**Last verified:** 2026-04-08

## Rule: Deployment procedure — verify locally first, then check Render logs

**Rule:** Before attributing a deployment failure to the platform, verify the app runs locally with `flask run`
**Why it exists:** Render deployment failed on first attempt. Initial assumption was Render configuration. Actual cause: startup command in Render settings was `python app.py` instead of `flask run`. Flask requires specific startup conditions.
**What happens if violated:** Wrong problem is diagnosed, time wasted on configuration that wasn't the issue
**Last verified:** 2026-04-08

## Rule: SQLite is fine for this project, but track when this would change

**Rule:** If we add multi-user support or expect >100k rows, revisit the SQLite decision
**Why it exists:** SQLite was chosen deliberately, but the team has mentioned "maybe we should use Postgres for safety." Without criteria, this could become scope creep. The current thresholds (single user, <100k rows) are the decision boundary.
**What happens if violated:** Premature optimization, unnecessary complexity
**Last verified:** 2026-04-05
