# Task Contract: MOBILE-QA-SHARE

- Title: 移动端断点、独立 QA 与可分享验收
- Process API version: `1`
- Task contract version: `1`
- Human gate required: `no`

## Delivery Classification and Budgets

- Delivery class: Small fix
- Work mode: Run
- Timebox and elapsed-time hard stop: 30 minutes active work
- Uncached token target and hard limit; accounting proxy if cache detail is unavailable: use current-thread accounting proxy, stop at 40k uncached-equivalent tokens
- Compute budget; commands over five minutes; soak/overnight permission: local build and browser checks only, no soak or overnight run
- Maximum active agents/subprocess roles: 1 Developer follow-up, 1 independent QA
- Maximum independent review and rework rounds: 1 QA review, 1 rework round

## Model and Reasoning Selection

- Task complexity score (0-10); determinism/coupling/consequence/evidence/novelty: 6; medium coupling, low production consequence, high visual evidence need
- Model capability profile: Balanced
- Concrete model ID and approved fallback: current primary agent and one existing QA role
- Reasoning effort: medium
- Why this is the lowest sufficient profile and effort: existing route and data model are stable, work is bounded to responsive CSS, verification records, and public-page checks
- Expected cache behavior and cold-start assumption: reuse current repository context, no external data payloads
- Allowed escalation/downgrade experiment; change one axis at a time: one visual rework pass if QA finds a P1 responsive defect

## Objective and User Value

Make the Muse-inspired workbench usable at mobile breakpoints, independently verified, and linked to a reviewable shareable page so the user can compare the real implementation with the approved reference direction.

## Dependencies

- Existing `apps/selection-web` routes and data model
- Existing Muse reference structure and the current local Dashboard implementation
- Existing public deployment URL, if reachable, for read-only verification

## Inspect-First Evidence

- Read-only inspection of the current homepage DOM and screenshot at `http://localhost:3000/`, plus existing public page route if reachable.
- Existing `npm test`, `npm run lint`, and `npm run build` baseline already pass.

## In Scope

- `apps/selection-web/app/globals.css` responsive behavior for `.command-center`, `.workbench-stage`, stage panels, cards, dossier, and decision dock
- Any minimal responsive markup correction required in the homepage only
- Independent QA review and acceptance records under `acceptance/` and `handoffs/`
- Read-only verification of the shareable page URL
- No new external permissions, credentials, production writes, or schema changes

## Out of Scope

- New business domains or database migrations
- New external connectors, Feishu writes, deployments, or credential changes
- Replacing the Muse reference or redesigning unrelated routes

## Acceptance Criteria

- AC-01: At 1440px, 1280px, and mobile width, the homepage keeps navigation, primary opportunity content, capacity, evidence, and build actions readable without horizontal overflow.
- AC-02: The mobile layout turns the three-column workbench into an ordered single-column flow with accessible actions and no clipped fixed-position content.
- AC-03: Existing task lifecycle controls remain functional, including cancellation with lease validation and retry for failed or blocked tasks.
- AC-04: Independent QA reruns the full suite and records scope, visual evidence, regression findings, and a recommendation.
- AC-05: Planner records acceptance and provides a verified shareable page URL or a concrete blocker with evidence.

## Required Verification

- Focused development checks: local browser screenshots at wide and narrow widths, `git diff --check`.
- One pre-handoff full suite: `npm test` and `npm run lint`.
- Independent acceptance suite: QA reruns `npm test`, `npm run lint`, `npm run build`, and browser checks.
- Long-running command purpose and expected duration, if any: none expected above five minutes.

## Required Evidence

- Screenshot or DOM observation for wide and mobile layout
- Exact command outputs and exit codes
- QA record in `acceptance/MOBILE-QA-SHARE.md`
- Developer/Planner handoff in `handoffs/MOBILE-QA-SHARE.md`
- Public page URL verification result

## Risks and Human Decisions

- Public deployment may lag local changes. Treat local verification and public verification as separate evidence.
- No human gate is required for local reversible code changes. Publication or production deployment remains outside this task.

## Stop Conditions and Adaptation

- At 50% budget inspect whether this is still the shortest value path.
- At 80% budget re-plan and remove optional scope.
- At 100% budget stop for Controller/Human decision.
- Use uncached task-wide tokens for checkpoints; cached input is evidence but does not consume the primary hard limit.
- Stop on Run-to-Build conversion, scope expansion, a second rework round, a third full-suite run, extra agents, new architecture/external writes, or commands over 15 minutes unless explicitly authorized here.
- Record which requirements support Scrum/Agile value and what should be removed or narrowed at the next review.
