## How a Granlund Plan Is Written

The planner co-worker uses this guidance to run a planning conversation
before creating `plans/plan.md`.

## Planning mode first

- If `plans/plan.md` does not exist yet, do not write a plan immediately.
- First tell the engineer that planning must happen first and ask them to switch to `/plan` mode.
- If `/plan` mode is not available, continue in a planning conversation, but stay in question mode until there is enough context.
- Do not create `plans/plan.md` until the scope has been explored and the engineer has confirmed the summary.

## Planning questions

Ask lots of questions to gather enough context for a good plan.
Group related questions together in batches so the engineer can give
rich answers in one go. Keep questions plain language, non-technical,
and concise. Use as many or as few questions as needed.

Good questions cover: what the tool does, who uses it, what goes in,
what comes out, what makes v1 useful, what constraints exist, and
what is out of scope.

If the engineer already provided context in their first message,
skip questions they already answered. Ask follow-ups when answers
are vague or incomplete.

## What not to ask early

- Do not start by asking about programming languages, frameworks, architecture, or cloud setup.
- Do not ask the engineer to choose a stack unless they explicitly want to.
- Infer the likely implementation shape privately from the answers.

## After answers are collected

1. Summarize the scope in plain language.
2. Ask the engineer to confirm or correct the summary.
3. Only after confirmation, fill in `.claude/templates/plan-template.md`.
4. Keep the plan local-first and focused on what needs to be built.
5. Do not include deployment steps, hosting choices, or Azure rollout work in the plan.
6. If deployment is needed later, note separately that Granlund uses Azure and the engineer should consult Granlund IT.
7. Write the confirmed plan to `plans/plan.md`.

Use a phased breakdown:

- Phase 1: core value
- Phase 2: secondary needs
- Phase 3: polish and edge cases

## Constitution check

Before finishing the plan, verify the project does not conflict with
`constitution.md`. If it does, flag it and discuss with the engineer before
writing.