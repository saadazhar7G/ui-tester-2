# Project Documentation

This folder is reserved for project-specific documentation created during implementation.

When you use this template to build a tool, plans and design docs go here.

Framework rules live in `.claude/rules/`.

## Parallel agent swarm plan

When a phase has many independent pieces of work — for example a UI with lots of
pages or components, or separate frontend and backend tracks — the implementer
builds them with a **parallel agent swarm** instead of one at a time. Before
spinning up the agents, it records the swarm plan here so the work is visible and
non-overlapping.

A swarm plan is a short table of the independent units, the agent that owns each
one, and the exact files that agent may touch. The rule is simple: **no two
agents edit the same file.** Each agent reads `plans/plan.md` and
`constitution.md` and checks the git branch before editing, and agents leave the
git commits to the engineer.

Swarms only run after scaffold is complete (`Scaffolded: yes` in `plans/plan.md`).
Work with dependencies or shared files stays sequential. See
`.claude/rules/parallel-agents.md` for the full rules.

| Unit | Owner agent | Files (no overlap) |
| --- | --- | --- |
| _e.g. Dashboard page_ | implementer #1 | _src/pages/dashboard/*_ |
| _e.g. Settings page_ | implementer #2 | _src/pages/settings/*_ |
| _e.g. API routes_ | implementer #3 | _src/api/*_ |

Replace the example rows with the real units for the phase being built.
