# Project Agent Contract

Process API version: `1`

## Roles

- `Planner` owns scope, task readiness, integration, cancellation, and project-level decisions.
- `Developer` implements one ready task and produces reproducible handoff evidence.
- `QA` independently reviews evidence and records a recommendation without changing acceptance state.
- `Human` decides explicitly configured human gates.

## Isolation

- One task uses one task ID, one branch or equivalent isolated workspace, and one delivery.
- Before writing, verify the assigned root, baseline, current branch/workspace, and clean status.
- Change only paths allowed by the task contract. Stop and report boundary expansion.
- A Developer never accepts, merges, or marks its own work Done.

## Lean Delivery and Resource Governance

- Classify every task before dispatch as `One-time operation`, `Small fix`,
  `Normal feature`, `Research / spike`, or `Architecture / release`, and declare
  whether the user needs a one-time `Run` or a reusable `Build`.
- Use the timebox, token/compute budget, agent limit, review limit, stop conditions,
  Inspect-first evidence, and Human gates frozen in the task contract.
- Score determinism, coupling, failure consequence, evidence quality, and novelty.
  Select the lowest sufficient model profile and reasoning effort explicitly.
- Apply the Token hard limit to task-wide uncached work, not raw total tokens.
  Record cached input and hit ratio separately; high cached volume is not itself
  evidence of waste.
- Change model profile or reasoning one axis at a time. Exceptional profiles,
  `xhigh`, `max`, and Pro-like modes require evidence and explicit authorization.
- Default to one Developer and at most one independent QA. Give each only the
  minimum required context and archive completed subtasks after evidence is used.
- Run focused verification while developing, one full suite before handoff, and
  one independent full suite for acceptance. Repeated full suites require a stated
  regression reason.
- At 50% of a budget inspect the path; at 80% re-plan; at 100% stop for a decision.
  Also stop for scope expansion, Run-to-Build conversion, a second rework round,
  a third full-suite run, extra agents, or commands over 15 minutes.
- No soak or overnight execution is authorized unless the frozen contract says so.
- Follow the installed CPO Skill's Lean Delivery and Model/Reasoning policy and the
  Foundation source documents; task, handoff, and acceptance records must capture
  model, reasoning, uncached-token, cache, and resource evidence.

## Evidence

- Every handoff maps each acceptance criterion to exact commands, results, and artifacts.
- Every QA review independently verifies scope, behavior, regression risk, and contract hash.
- The Planner/Controller records `Accepted` or `ReworkRequired` after considering QA evidence.
- Machine state under `.codex-process/` is authoritative; Markdown summaries are views or contracts.
