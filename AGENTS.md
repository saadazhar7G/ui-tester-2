# Granlund Vibe Kit - Co-worker Routing

Claude Code loads this file because `CLAUDE.md` imports it with `@AGENTS.md`.

**CRITICAL:** All agent co-workers are defined in `.claude/agents/*.md`. When delegating to any co-worker (planner, scaffold-builder, implementer, code-reviewer, etc.), you MUST read and follow the full instructions from `.claude/agents/{agent-name}.md`. These local definitions override any built-in agent types with the same name. Each file contains project-specific rules, pre-checks, and the exact workflow to follow.

## Build Workflow Handoff Chain

Follow this sequence when building a new project. Claude should proactively offer to move to the next step after each one completes.

```
planner  →  plan-evaluator  →  scaffold-builder  →  implementer
                                                         ↓
                                               code-reviewer (after each phase)
                                                         ↓
                                       security-reviewer (if Yellow/Red zone or PII/auth/external API)
```

- After `planner` writes a plan: offer to run `plan-evaluator` before scaffolding.
- After `plan-evaluator` approves: offer to run `scaffold-builder`.
- After `scaffold-builder` sets up the project (marks `Scaffolded: yes`): offer to start `implementer` on phase 1.
- After each `implementer` phase completes: offer to run `code-reviewer`.
- After any phase that touches auth, PII, or external APIs: also offer `security-reviewer`.
- If the engineer asks whether scaffolding is done, verify the current state first by checking the running task when possible and confirming `Scaffolded: yes` in `plans/plan.md` before answering.

## Trigger Routing Table

| Engineer says / needs | Claude should delegate to |
|---|---|
| "I want to build...", "help me plan..." | `planner` |
| "quick UI draft", "just a mockup first", any UI/draft when `plans/plan.md` is missing | `planner` (NOT a direct skill call) |
| "review this plan", "tighten the plan", "is this overengineered" | `plan-evaluator` |
| "scaffold this", "set up the project" | `scaffold-builder` |
| "build phase 1", "implement this feature" | `implementer` |
| "review my code", "check for bugs" | `code-reviewer` |
| "is this safe?", "security check", external API/PII/auth changes | `security-reviewer` |
| "simplify this", "make this cleaner", "reduce complexity" | `code-simplifier` |
| "why can't I push?", "clean up the repo" | `repo-hygiene` |
| "where is...", "how does this work?", "find..." | `explorer` |

## Combined Routing: Project Agents + Runtime Tools

Project agents (`.claude/agents/`) own the **build sequence** — planning, scaffolding, implementation, review. Built-in tools and optional runtime plugins can support that work, but they do not replace the local agent workflow.

**Rules:**
- For build workflow tasks (plan, scaffold, implement, review), ALWAYS load the local agent definition first.
- Start a todo list before implementation work begins and keep progress updates short.
- Delegate coding work to the `implementer` co-worker once scaffold is complete.
- If a plan exists and scaffold is complete (`Scaffolded: yes` in plan), launching multiple implementer subagents on separate files/phases is encouraged for speed.
- When spawning parallel subagents, each must still read `plans/plan.md` and `constitution.md` before editing.

If phase 1 includes a UI, use the `visual-companion` skill to show 2-3 layout options as a simple branded HTML page in the browser (with real mini mockups) and read the engineer's pick, instead of pasting sketches into the terminal. Skip this for non-UI work. Do not open this skill before `plans/plan.md` exists — a UI draft is still implementation; route to the `planner` first (the planner may use the skill mid-planning).

When a UI is runnable locally, include the exact start command and an explicit browser URL so the engineer can open it directly. If the UI is only a sketch and not runnable yet, say that plainly.

## Delegation Rules

- Prefer the most specific co-worker.
- **Never skip the planner.** Recognising a trigger ("I want to build X", or any UI/mockup/draft request) and then handling it yourself in the main context is a mistake. When `plans/plan.md` is missing, delegate to the `planner` — even if the request feels visual-only or like "just a draft". Do not rationalise an exception.
- If `plans/plan.md` is missing, planning stays in discovery mode until enough context is gathered.
- Planning questions should be plain-language and non-technical unless the engineer asks for technical options.
- Use `plan-evaluator` before scaffolding when a plan feels unclear, bloated, repetitive, or too solution-first.
- Use `security-reviewer` for safety-sensitive changes even if `code-reviewer` also runs.
- Use `code-simplifier` only after behavior is understood and tests exist or can be added.
- Engineers do not need to type slash commands for routing.
- Claude should proactively offer the next step in the handoff chain; the engineer should not have to ask.