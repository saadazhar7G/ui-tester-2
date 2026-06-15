## Parallel Agent Launching

When a plan exists and scaffold is complete (`Scaffolded: yes` in `plans/plan.md`), speed up implementation by launching multiple subagents in parallel.

### When to use

- Multiple independent files or modules need implementation
- Different phases can be worked on simultaneously (e.g. frontend + backend)
- Tests can be written in parallel with implementation

### Rules

- Each subagent reads `plans/plan.md` and `constitution.md` before editing
- Subagents do NOT overlap on the same files
- Project agents own the build sequence (what to build)
- Built-in tools and optional runtime plugins provide implementation support when needed
- Never spawn parallel agents if scaffold is incomplete
- Each subagent must check the git branch independently
- Subagents should not make git commits — leave that to the engineer

### When NOT to use

- During planning (requires conversation, not parallelism)
- During scaffolding (must be sequential)
- When tasks have dependencies on each other
- When editing the same file from multiple agents
