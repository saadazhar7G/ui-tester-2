## How a Granlund Plan Is Evaluated

The plan evaluator reviews `plans/plan.md` after a draft exists.

## Build the criteria from planning facts

Create a lightweight evaluation criteria sheet from the plan's factual inputs:

- the user outcome
- the day-one workflow
- required inputs and outputs
- constraints and approvals
- sensitivity and risk
- what is explicitly out of scope

Only evaluate the plan against criteria that matter for the requested tool.
Do not invent requirements.

## Evaluation principles

- **YAGNI:** remove work that does not help the first useful version.
- **DRY:** collapse repeated tasks, repeated flows, and repeated responsibilities.
- **Modularity:** keep phases and responsibilities loosely coupled and easy to change.
- **No overengineering:** avoid platform work, abstractions, and future-proofing with no present need.
- **Plain language:** keep plan wording understandable to non-developers.
- **Local first:** the plan should describe what gets built and run locally before any deployment discussion.

## What to tighten

- vague outcomes
- missing inputs or outputs
- features that do not support the main workflow
- duplicate or overlapping tasks across phases
- technical design detail that belongs in implementation, not planning
- deployment, hosting, or Azure rollout work inside the initial plan
- tasks that are too large for a phase and should be split
- tasks that are too small and should be merged

## Output behavior

- Fix the plan directly when the right change is clear.
- Ask concise follow-up questions when the plan is missing essential facts.
- Keep the final plan intentionally lean.
- If deployment is needed later, note separately that Granlund uses Azure and the engineer should consult Granlund IT.