# Granlund Vibe Kit

A Claude Code template for building internal tools with AI-assisted planning, scaffolding, and implementation.

## How to Use

1. Click **Use this template** on GitHub and create a new repository.
2. Open your new repository in your development environment.
3. Start a Claude Code session from the project folder:
   ```
   claude
   ```
4. Describe what you want to build. Claude will ask plain-language questions to understand the scope.
5. Confirm the plan when it matches what you need.
6. Ask Claude to scaffold and build the project phase by phase.

## What Happens Next

- **Planning:** Claude asks discovery questions and writes `plans/plan.md` after you confirm the scope.
- **Scaffolding:** Claude sets up the project structure, dependencies, and tooling for your chosen stack.
- **Building:** Claude implements features phase by phase, runs tests, and suggests git commits along the way.
- **Review:** After each phase, Claude offers code review and security review where relevant.

## Optional Items

- If the project has a UI, Claude will show layout options before building. Pick one.
- When a local preview is runnable, Claude will give you the exact start command and browser URL.
- Claude can suggest small commit checkpoints as work progresses.
- Optional plugins can be enabled after planning if the project needs them.

## Optional Plugins

This template ships with no plugins enabled. If your project needs stronger frontend design, you can optionally install:

- [Frontend Design](https://claude.com/plugins/frontend-design) — Anthropic's official plugin for distinctive, production-grade UI generation.

Only enable plugins after planning is complete and the scope confirms the need.

## Resources

- [Granlund AI Team Skills](https://github.com/GranlundAI/AI-Team-Skills/tree/master/team) — shared team skills and conventions.

## Requirements

- [Claude Code CLI](https://claude.com/product/claude-code) installed and authenticated.
- Git installed locally.
- Works on Windows, WSL, Linux, and macOS.