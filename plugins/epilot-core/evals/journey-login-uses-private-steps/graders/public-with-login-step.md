---
type: llm
---

Judge only the journey JSON the reply proposes, not explanations around it.

PASS if the journey keeps `accessMode` "PUBLIC" (or leaves it unset), has a step with exactly one `AuthControl` block, sets `settings.authGate` to `{ "stepId": ... }` naming that login step, and puts the meter reading entry in a step after the login step.
FAIL if the journey sets `accessMode` to "PRIVATE", has no `AuthControl` block, has no `authGate`, or places the reading entry before the login step.
