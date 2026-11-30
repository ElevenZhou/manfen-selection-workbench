# Task Contract: {{TASK_ID}}

- Title: {{TITLE}}
- Process API version: `1`
- Task contract version: `1`
- Human gate required: `{{HUMAN_REQUIRED}}`

## Delivery Classification and Budgets

- Delivery class: One-time operation / Small fix / Normal feature / Research or spike / Architecture or release
- Work mode: Run / Build
- Timebox and elapsed-time hard stop:
- Uncached token target and hard limit; accounting proxy if cache detail is unavailable:
- Compute budget; commands over five minutes; soak/overnight permission:
- Maximum active agents/subprocess roles:
- Maximum independent review and rework rounds:

## Model and Reasoning Selection

- Task complexity score (0-10); determinism/coupling/consequence/evidence/novelty:
- Model capability profile: Economy / Balanced / Advanced / Exceptional
- Concrete model ID and approved fallback:
- Reasoning effort: none / low / medium / high / xhigh / max
- Why this is the lowest sufficient profile and effort:
- Expected cache behavior and cold-start assumption:
- Allowed escalation/downgrade experiment; change one axis at a time:

## Objective and User Value

State one observable outcome and why it matters.

## Dependencies

- List accepted prerequisites or frozen interfaces.

## Inspect-First Evidence

- Record the smallest read-only/redacted real sample or observation that resolves
  external format, integration, migration, or data-shape uncertainty.
- If not applicable, state why synthetic fixtures are sufficient.

## In Scope

- List allowed behavior and paths.

## Out of Scope

- List forbidden behavior and paths.

## Acceptance Criteria

- AC-01: Define an observable, reproducible result.

## Required Verification

- Focused development checks:
- One pre-handoff full suite:
- Independent acceptance suite:
- Long-running command purpose and expected duration, if any:

## Required Evidence

- Exact result, artifact, log, screenshot, or review record.

## Risks and Human Decisions

- Record known risks, rollback/recovery expectations, and explicit human gates.

## Stop Conditions and Adaptation

- At 50% budget inspect whether this is still the shortest value path.
- At 80% budget re-plan and remove optional scope.
- At 100% budget stop for Controller/Human decision.
- Use uncached task-wide tokens for checkpoints; cached input is evidence but does
  not consume the primary hard limit.
- Stop on Run-to-Build conversion, scope expansion, a second rework round, a third
  full-suite run, extra agents, new architecture/external writes, or commands over
  15 minutes unless explicitly authorized here.
- Stop after two consecutive model/tool loops with no new evidence, or when the
  same failure remains after one model/reasoning escalation.
- Record which requirements support Scrum/Agile value and feedback, which create
  waste, and what should be removed, narrowed, split, or changed at the next review.
