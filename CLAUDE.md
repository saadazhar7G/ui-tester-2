# Granlund Vibe Kit

This project has not been initialized yet.

## Workflow

1. **Plan first.** If `plans/plan.md` is missing, switch to `/plan` mode or tell Claude you need planning. The planner should stay in question mode first, ask a lot of plain-language questions, and only write `plans/plan.md` after the scope is clear and confirmed.
   - A "quick UI draft", "just a mockup first", or "show me a layout before we plan" request is **still implementation** and does NOT bypass planning. There is no visual-only escape hatch. When `plans/plan.md` is missing and the engineer asks for any UI, mockup, or draft, route to the `planner` first. The planner may use the `visual-companion` skill *during* its planning conversation to capture a layout direction.
2. **Create a branch.** Before scaffold or build work, create or switch to a feature branch. Project file edits on `main` should be blocked.
3. **Scaffold.** Once a plan exists, ask me to set up the project. I'll delegate to scaffold-builder. Use plugins or extra skills only if the approved plan actually needs them.
4. **Build.** Ask me to implement features. I'll start a todo list, give short progress updates, and delegate the coding work to the implementer co-worker phase by phase. When a phase has many independent pieces — for example a UI with lots of pages — the implementer proactively spins up a **parallel agent swarm** (multiple implementer subagents at once) instead of building sequentially, after scaffold is complete. The swarm plan is recorded in `docs/README.md` under its "Parallel agent swarm plan" subsection so the split of work is visible and non-overlapping.
   A guardrail blocks Claude Write/Edit app-code changes until plans/plan.md exists. slash commands can be suggessted but not needed.

Scaffolding should normally run in the foreground so the engineer can see progress and completion clearly. If a runnable UI preview exists, Claude should include the exact local start command and browser URL.

## Optional Skills

Optional project skills live in `.claude/skills/<skill-name>/` with one `SKILL.md` entrypoint per folder. Keep supporting files, examples, scripts, and assets inside that same skill folder so skills are portable and self-contained. Do not place loose skill files directly in `.claude/skills/`.

These skills are a pool of optional capabilities available to Claude agents, but they are not default project requirements. Agents may offer a relevant optional skill, but before applying it they must explain the option in plain language and ask the engineer for permission. If the engineer declines, continue without that skill.

Current optional skills:

- `granlund-ai-ui`: Granlund AI Team frontend design system. Offer it before building a UI, and use it only after the engineer approves the Granlund AI Team UI style. The skill bundles `Granlund_logo_vertical_RGB.png` for use in generated frontend assets.
- `visual-companion`: shows UI layout options as a simple branded HTML page in the browser (with real mini mockups) and reads the engineer's pick back into the session, instead of pasting ASCII sketches into the terminal. Requires `plans/plan.md` to already exist, OR must be invoked by the planner mid-planning — it is never an excuse to skip planning. Offer it whenever a visual layout choice is needed during scaffolding or implementation.

## Preserving This File

CLAUDE.md carries the Vibe Kit workflow, optional skills, git discipline, planning style, co-worker routing, and `@imports`. These are the kit's settings — never wipe them.

- Never delete, replace, or wholesale-rewrite CLAUDE.md during scaffold or build. Doing so wipes the Vibe Kit and breaks the kit.
- Only amend: keep every existing section and every `@import` line. Add project-specific facts (stack, run/test/lint commands, local URLs) under a dedicated `## Project` section, updating it in place if it already exists.
- You may optimize wording for the project (for example, replacing the "not been initialized yet" placeholder with the real summary), but you may not remove the workflow, rules, or `@imports`.

## Git Discipline

- Use the local `git` CLI during scaffold and build work for branch checks, status checks, and clean commit checkpoints.
- If `git` is not installed on the machine, install it first before scaffold or build work starts.
- Always work on a feature branch, not `main`.
- Use small reviewable commits during scaffold and implementation.
- Check git health before building: confirm a repo exists, confirm the current branch, and avoid detached HEAD.
- After each meaningful checkpoint, Claude should suggest the next `git status`, `git add`, and `git commit` commands.
- Branch name format: `feature/AI-{ticket}-short-description`.

## Planning Style

- Ask non-technical questions first.
- Ask lots of questions in batches — group related questions together so the engineer can give rich answers in one go.
- Focus on what people need to do, what inputs they have, what output they need, and what success looks like.
- Do not start by asking about languages, frameworks, architecture, or cloud setup.
- Ask follow-up questions until the scope is clear enough to avoid guesswork.
- Keep the initial plan local-first.
- Do not put deployment work into the plan. If deployment is needed later, Granlund uses Azure and the engineer should consult Granlund IT.

## Co-worker Routing

Claude proactively delegates to the right co-worker without waiting to be asked.
The build sequence is: **planner → plan-evaluator → scaffold-builder → implementer**.
After each implementer phase: offer **code-reviewer**, and if auth/PII/external APIs are involved, also offer **security-reviewer**.
Engineers never need to type slash commands — just describe what you need.

**No skipping the planner.** Recognising a routing trigger and then handling it yourself in the main context is a mistake. "I want to build X", and any UI/mockup/draft request, MUST be delegated to the `planner` when `plans/plan.md` is missing — even if the request feels visual-only or like "just a draft". Do not rationalise an exception; load and run the `planner` agent.

### Combined Routing: Project Agents + Runtime Tools

Project agents (`.claude/agents/`) own the **build sequence** — planning, scaffolding, implementation, review. Built-in tools and optional runtime plugins can support that flow, but they do not replace the project agents.

### Agent Definitions (CRITICAL)

All co-worker agents are defined locally in `.claude/agents/*.md`. These local definitions OVERRIDE any built-in agent types with the same name. When delegating to any co-worker, ALWAYS read and follow the full instructions from `.claude/agents/{agent-name}.md` before acting.

Switch and delegate as you see fit but dont skip looking at available agents. use parallel agents when suited.

Available agents: planner, plan-evaluator, scaffold-builder, implementer, code-reviewer, security-reviewer, code-simplifier, repo-hygiene, explorer.

**Rules:**
- For build workflow tasks (plan, scaffold, implement, review), ALWAYS load the local agent definition first.
- Start a todo list before implementation work begins and keep progress updates short.
- Delegate implementation work to the local `implementer` co-worker when scaffold is complete.
- If a plan exists and scaffold is complete (`Scaffolded: yes` in plan), launching multiple implementer subagents on separate files/phases is encouraged for speed.
- When spawning parallel subagents, each must still read `plans/plan.md` and `constitution.md` before editing.

If phase 1 includes a user interface, use the `visual-companion` skill to show 2-3 layout options as a simple branded HTML page in the browser and read the engineer's pick, instead of pasting sketches into the terminal. Skip this step for non-UI projects.

When presenting UI options or a runnable UI preview, include an explicit local browser link when one exists, for example `http://127.0.0.1:3000`. If no preview exists yet, say that clearly instead of implying one is available.

If the engineer asks whether scaffolding is finished, do not answer from stale background-task state alone. Re-check the current state first, using the running task status when available and the `Scaffolded: yes` marker in `plans/plan.md`.

@AGENTS.md

## Audience

Mechanical and civil engineers. No developer jargon in UI, docs, or error messages.

## Non-Negotiables

@constitution.md

## Rules

@.claude/rules/git.md
@.claude/rules/security.md
@.claude/rules/planning.md
@.claude/rules/plan-format.md
@.claude/rules/plan-evaluation.md
@.claude/rules/parallel-agents.md
@.claude/rules/plugins.md
@.claude/rules/terminal.md
@.claude/rules/llm-foundry.md
@.claude/rules/path.md