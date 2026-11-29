# CLAUDE.md — <Project name>

Read this first on every task. It holds the rules; `docs/ai/` holds the detail. If something here is wrong or stale, fix it in the same pull request and add a line to `self-improve.md`.

<!-- Writing rules for this file: rules are never / always / only (not "try to"). After each rule, say what enforces it
     (lint rule, compiler, script, hook, review) or "nothing enforces this". Give the why in a few words when it is not
     obvious. Stay under ~400 lines; detail goes in docs/ai/. Stable IDs: risks R-01, decisions D-01, questions Q-01
     (docs/ai/registers.md). Delete this comment once the file is filled in. -->

## 1. Project overview

<What the system is, who uses it, what regulated or personal data it holds (and under which law or policy).>

- **Accepted against:** <requirements doc / contract>. Requirement IDs look like `<REQ-ID format>`.
- **Work items:** <tracker> (`tracker.kind` in `scripts/harness.config.json`). References look like `<#123 | AB#123>`; QA cases like `<QA-ID format>`.
- **Current scope:** <phase/milestone>. Do not build <later scope> unless the story says so.
- **Owners:** Tech Lead <role>; domain expert <role or "none — open item Q-xx">. On any business-rule ambiguity, stop and ask; never invent a rule.
- **Branches:** work branch `<pattern>` from `<base>`, in a git worktree. Never commit directly to `<protected branches>` (enforced: `guard-bash` hook).
- **Commits and pushes:** only when the developer asks. AI attribution trailers in commits/PRs: <allowed | not allowed — decide once>.
- **Third-party skills** (`frontend-design`, `make-interfaces-feel-better`, `ui-ux-pro-max`) are advisory: this file and `docs/ai/design-guideline.md` win every conflict.

## 2. Tech stack

| Layer | What | Version | Note |
|---|---|---|---|
| UI | <framework> | <ver> | |
| Data | <client lib> | <ver> | <"X is installed but unused; do not introduce it"> |
| Server | <framework> | <ver> | |
| Database | <db + ORM> | <ver> | |
| Tests | <runner> | <ver> | <N files, N tests, N known failures (§8)> |
| Runtime | <Node/.NET/Python> | <ver> | pinned in <.nvmrc / global.json / .python-version> |

## 3. Coding standards

When in doubt, match the surrounding file; never reformat a file you are not otherwise changing.

- **Format:** <formatter + settings>. Run `<format cmd>` on files you change (the `format-on-edit` hook does this after every edit).
- **Lint:** <which rules are errors vs warnings>. Do not add new warnings (enforced on added lines: `check:compliance`).
- **Control flow:** <e.g. early returns; no switch; no continue>.
- **Files:** <naming case>, at most <max lines> lines (`compliance.maxLines`), <folder layout for a feature>.
- **Components / modules:** <declaration style, export style>.
- **Errors:** <the one helper for mutations/errors>; <how load errors render>.
- **Forms:** <form approach; where validation lives>.
- **Types:** <type vs interface; naming>.
- **Comments:** minimal. Code waiting on another team gets `// TODO(<team>): <what is needed; what to remove once it lands>`. No plain TODO/FIXME (enforced: rule D14).
- **UI:** follow `docs/ai/design-guideline.md`. <One icon library>, <theme tokens, no raw hex>, <accessibility floor>.

## 4. Architecture patterns

- **Routing:** <how routes are declared; the one place to add one>.
- **API calls:** only through `<shared client>`. Never raw <fetch/axios/HttpClient> (enforced by the stack rules, if installed).
- **Module pattern:** `<folder>/<resource>/` with <list of files>. <Cache invalidation rule>.
- **Lists:** paged on the server. Never load whole tables in new code.
- **Template for a new feature:** `docs/ai/templates/<x>.md`, built on `<reference feature path>`. Copy its structure, NOT <its known anti-patterns>.
- **Auth:** <where tokens live; client checks are convenience only, the server enforces>.

## 5. What not to do

**Secrets and personal data**
- Never put a secret in a client-bundled env var (`<PUBLIC_ENV_PREFIX>_*`) (enforced: rule D17).
- Never store personal data in browser storage. Allowed keys: <list> (rule D15, review).
- Never name a real person in docs, plans, fixtures or tests; describe them by role or attributes.
- The AI never opens, reads, edits or prints `.env*` files, keys or `secrets/` (enforced: permissions + `guard-secrets` + `guard-bash` hooks). If a change needs a variable, name it and say what it's for; the developer adds it and lists it in `.env.example`.
- Never log tokens, request/response bodies, form values or personal data.

**Access control**
- Client-side checks are not security. Say so in the PR if the server doesn't enforce it.
- Identity comes from the token, never from the request body or query.

**Code**
- No new libraries (UI, state, form, HTTP, ORM) without Tech Lead approval (`npm install` / `dotnet add package` ask first: permissions).
- Do not redesign existing screens unless the story asks.
- Do not copy from <dead/legacy folders>.
- Never weaken, skip or delete a test or assertion to make it pass (rules E1, E2; review).
- Root cause first: no workaround that hides another team's bug (field-name fallbacks, faked ids, client-side filtering for a missing endpoint, swallowed errors) unless the developer approves it and it carries a `TODO(<team>)`.

## 6. Do-not-touch areas

| Area | Why | Until |
|---|---|---|
| `<dev proxy / build config>` | Every developer's local wiring | — |
| `<shared client / auth / session files>` | Shared behaviour for every screen | — |
| `<generated code / UI primitives>` | Regenerate, don't hand-edit | — |
| `<applied migrations>` | Shared history; add a new migration instead | — |
| `<legacy folder>` | Dead code kept by decision D-xx | <date or "—"> |
| `.env*`, `.harness-secrets/` | Local only; never commit, never read | — |

## 7. How to run and test

```
<install>                    # e.g. npm ci
<run>                        # e.g. npm run dev
<type-check / lint / format> # e.g. npm run type-check && npm run lint && npm run format:check
<test once>                  # e.g. npx vitest run
npm run check:compliance     # rules on the uncommitted diff, seconds
npm run check:all            # all gates vs baseline (§8)
```
<Shell/OS quirks, e.g. "Windows: run test runners from PowerShell with an upper-case drive letter".>

## 8. Controls (gates)

**Rule: a change must not turn a passing gate red, and must not add a failure to a red gate.**

| Gate | Command | Baseline (<branch>@<sha>, <date>) | Blocks merge? |
|---|---|---|---|
| Types | `<cmd>` | Pass | <yes, CI required check / not yet> |
| Lint | `<cmd>` | Pass (N warnings) | |
| Format | `<cmd>` | Pass | |
| Tests | `<cmd>` | N tests, N known failures, N known flaky | |
| Dependency audit | `npm audit --omit=dev` | N findings | only when the lockfile changed |

- Baseline lives in `scripts/gates-baseline.json`, measured with `npm run baseline:measure` (≥3 runs). Entries are only removed, never added to hide a failure.
- CI runs the same `check:all` (`.github/workflows/quality-gates.yml` or `.azuredevops/pipelines/quality-gates.yml`); it blocks merges only once it is a required check / build-validation policy.

## 9. Context map

| If the task touches… | Read |
|---|---|
| Anything | This file; last 10 entries of `self-improve.md` (the SessionStart hook prints them); open questions in `docs/ai/registers.md` |
| A new feature/route/API module | `docs/ai/01-architecture.md`; `docs/ai/05-recipes.md`; `docs/ai/templates/` |
| An existing screen | its row in `docs/ai/02-route-catalog.md` |
| Tests | `docs/ai/03-test-coverage.md`; `docs/ai/06-e2e.md` |
| UI | `docs/ai/design-guideline.md`; review with `ui-review` |
| Data model | `docs/ai/erd/` (check freshness in `erd/CHANGELOG.md`) |
| Commits / PRs | `docs/ai/04-delivery-handover.md`; `docs/ai/06-story-to-pr.md` |
| Planned work | `docs/ai/plans/` |

Rules for keeping context true:
- Treat docs as claims to verify. Code wins; fix the doc in the same PR.
- Cite `path:line`; mark guesses `[INFERRED]`; mark what only a lead can settle `[CONFIRM]`. Re-run a command before quoting a count (`claim-verification`).
- When a finding overturns a statement, search all docs for the old claim and fix every copy.

## 10. Workflow

Every story and every defect goes through the same loop. Skills live in `.claude/skills/`; the slash commands `/ground`, `/spec`, `/precommit`, `/review`, `/ship` run each stage.

| Stage | What happens | Done when |
|---|---|---|
| **1. Ground** | Read this file, the last 10 lessons, open questions and the docs the task touches (§9). Branch from the right base, in a worktree. **Ask** for the work item and any design doc/ERD (optional, but always ask). Check design-doc freshness (`docs/ai/erd/README.md`); if a provided design differs from the saved one, list the mismatches in a table and **stop** for a decision — neither wins by default. Compare the prompt with `docs/ai/plans/`: if one overlaps, name it and ask whether to use, update or remove it, and remind the developer to agree with teammates first. Never use or delete a plan alone. | You can name the files, flows and risks the change touches. |
| **2. Spec** | Read the work item (tracker skill `get`). Write the four-part spec with **`spec-writer`**. Post it to the work item (**approval required**). | The developer approved the spec. |
| **3. Implement** | **Root cause first:** say which side the real fix belongs on (client/server, this repo/another team) and why. **Defects: the failing test comes first** (below), and every fix comes with a root cause analysis (`04-delivery-handover.md` §5). Smallest change that meets the criteria. **Before committing:** `npm run check:compliance`, fix its violations, then `compliance-audit` diff mode on the files it lists under "Needs structural audit". Then suggest the commit message (`04-delivery-handover.md` §2). | Criteria met in code; compliance clean. |
| **4. Review** | **`pr-reviewer-checklist`** and **`adversary`** (subagents `reviewer` and `adversary` give a fresh context), plus `ui-review` for UI. A second human reviews; **the author never approves their own PR**. The reviewer confirms the fail → pass evidence is genuine. | Reviewer approval; no open HIGH. |
| **5. Ship** | `npm run check:all` shows no regressions; paste its summary into the PR. After the commit: status update; when push is permitted: PR description (`04-delivery-handover.md`). Link the PR and move the work item with the tracker skill (**approval for each write**). | Merged. |
| **6. Reflect** | One line in `self-improve.md` if anything surprised you. Safety lessons also go into this file in the same PR. | Entry added, or nothing new learned. |

### Reproduce first: every defect

1. **Spec:** write a test that reproduces the defect.
2. **Baseline:** run it; it must fail **the same way the defect does** (same wrong value, status or error), not for an unrelated reason (compile error, wrong selector).
3. **Fix.**
4. **Re-run the same test, unchanged:** it passes. Run the gates.
5. **Review:** the reviewer sees both runs and the root cause analysis.
6. **Ship:** the test joins the permanent suite.

If an automated test is genuinely impractical, say why in the PR and give a scripted manual check with expected results.

| Defect lives in | Test type |
|---|---|
| A component, hook or API module | unit/integration test under `<test root>/<module>/<feature>/` |
| A user journey across screens | E2E test with a screenshot per step (`docs/ai/06-e2e.md`) |
| Another repo | that repo's test framework |
| A QA case | its steps are the test script; cite the case ID |

### Other skills to use

| When | Skill |
|---|---|
| Before writing "confirmed", "none", "all", "every" or any count | `claim-verification` |
| A test fails and you do not yet know why | `triaging-test-failures` |
| The task touches domain terms or rules | `domain-context` |
| Reading or updating a work item | `github-issues` / `azure-boards` (every write needs approval) |
| Checking a file, screen or module for compliance | `compliance-audit` (reports; changes code only when asked) |
| A screen's look, layout or accessibility | `ui-review` (always); optional `make-interfaces-feel-better`, `frontend-design`, `ui-ux-pro-max`. The guideline wins every conflict |
