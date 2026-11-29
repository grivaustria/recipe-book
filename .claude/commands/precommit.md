---
description: End of Stage 3 — compliance check, structural audit, then the suggested commit message
---

1. Run `npm run check:compliance` (or `node scripts/compliance-diff.mjs`). Fix every violation; raise REVIEW items with me.
2. Run the `compliance-audit` skill in diff mode on the files listed under "Needs structural audit" (skip if none).
3. Run the tests for the area you changed and show the result.
4. Only when 1–3 are clean: suggest the commit message in the format of `docs/ai/04-delivery-handover.md` §2, as one fenced block. Do not commit unless I ask.
