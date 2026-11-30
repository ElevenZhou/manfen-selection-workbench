# Task Acceptance

## Review Identity

- Task ID:
- Reviewer:
- QA reviewer:
- Planner/Controller decision owner:
- Human decision owner, when required:
- Reviewed commit/artifact:
- Reviewed task contract hash:

## Independent Verification

- Scope and changed-path review:
- Automated/manual reruns:
- Regression and safety review:
- Human gate result, when required:

## Lean Delivery Review

- Shortest path to user-visible value used: PASS/FAIL; evidence:
- Run did not silently expand into Build: PASS/FAIL/NA; evidence:
- Scope and architecture stayed within contract: PASS/FAIL; evidence:
- Lowest sufficient model/reasoning used: PASS/FAIL; score/profile/effort evidence:
- Model/reasoning escalation changed one axis and was justified: PASS/FAIL/NA; evidence:
- Agent/subprocess limit followed: PASS/FAIL; actual/limit:
- Full-suite and long-command policy followed: PASS/FAIL; evidence:
- Review/rework limit followed: PASS/FAIL; actual/limit:
- Uncached token and cache accounting correct: PASS/FAIL; formula/hit-ratio evidence:
- High cached-token volume was not misclassified as uncached waste: PASS/FAIL/NA; evidence:
- Time and compute budgets followed: PASS/FAIL; evidence:
- Every exception has Controller/Human authorization: PASS/FAIL/NA; evidence:
- Scrum/Agile inspection identified requirements to keep, change, split, or remove:

## QA Recommendation

Choose exactly one recommendation: `Accepted` or `ReworkRequired`. QA does not change task state.

## Planner/Controller Decision

Choose exactly one: `Accepted`, `ReworkRequired`, or `Cancelled`.

## Integration

- Integrated identity:
- Remote verification:
- Notification/outbox disposition:
