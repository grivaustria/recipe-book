---
description: Stage 5 Ship — run all gates and produce the status update and PR description
---

1. Run `npm run check:all` and show the summary block. If it reports regressions, stop and triage them with `triaging-test-failures`.
2. Give the status update (`docs/ai/04-delivery-handover.md` §3) as one fenced markdown block, filled from this branch's commits and a test run made for it.
3. If I have permitted the push: give the PR description (§4), with the `check:all` summary appended and, for a defect, the fail → pass runs and the root cause analysis first.
4. Offer the tracker writes (link PR, move state) as dry runs. Apply each only after an explicit yes.
5. Ask whether anything surprised us; if so, propose one line for `self-improve.md`.
