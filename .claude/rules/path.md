## Path and Hook Compatibility

- This template should not require command hooks by default. Prefer static instructions, permissions, and `companyAnnouncements` when they are enough.
- Treat warnings from `PreToolUse`, `PostToolUse`, or `SessionStart` that end with `Is a directory` as path-execution problems first, not application logic failures.
- When working on `.claude/settings.json` or `.claude/hooks/*`, check whether hook commands rely on direct execution of `${CLAUDE_PROJECT_DIR}/...` paths.
- Follow the official Claude Code hook guidance: prefer exec form with `args` when a hook references path placeholders, because each argument is passed without shell tokenization.
- In exec form, `command` must be a real executable on PATH and extra tokens must go in `args`; do not set `command` to a full shell line.
- Avoid adding Bash-only hooks to shared template settings. If a hook is Windows-only, set `shell: "powershell"`. If a hook is Unix-only, document it as optional instead of making it a startup requirement.
- Prefer hook scripts written in the scaffolded stack's runtime, such as Node, Python, or .NET, over shell scripts.
- Use `async: true` only for non-blocking `PostToolUse` checks. Never use async hooks for enforcement because async hooks cannot block the triggering action.
- Avoid fixes that rewrite hook logic before verifying whether the failure is caused by path expansion, quoting, or shell selection.
- If a repository lives under OneDrive or another space-containing directory, do not require moving it as the first fix. Prefer removing the default command hook or using exec form with `args`.
- When a path compatibility issue is confirmed, document the workaround in `CLAUDE.md` or `README.md` if it affects future setup or scaffolding.
