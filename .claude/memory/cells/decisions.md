# decisions

_architectural / product decisions made by earlier runs. Canonical copy in LaunchPad (D1); this file is a git mirror._

- 2026-12-21: The task filename was truncated, so `smoke/taskrouter-2026-12-21.txt` was inferred from sibling smoke-test task naming
- 2026-12-21: `start.sh` previously exited after printing rankings, so it now serves only the bundled rankings on the required dev endpoint, independent of local CLI accounts and scores
- 2026-12-21: No manual deployment; deployment is triggered automatically after the run
- 2026-12-21: `start.sh` now serves the bundled rankings on dev port 29406 instead of printing rankings and exiting (agent's choice, based on an unconfirmed assumption).
- 2026-12-21: The planner chose not to split the task and dispatched it as one order to codex on Grzegorzs-MacBook-Pro-2 (local).
