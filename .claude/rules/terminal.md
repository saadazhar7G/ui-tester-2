## Terminal Commands

Claude Code runs commands through bash (Git Bash on Windows, sh/bash on Unix/macOS).
Always use POSIX commands for all terminal operations:

- `mkdir -p` not `New-Item -ItemType Directory`
- `test -f` or `[ -f ... ]` not `Test-Path`
- `rm` not `Remove-Item`
- `cat` not `Get-Content`
- `ls` not `Get-ChildItem`
- `cp` not `Copy-Item`
- `mv` not `Move-Item`

Never generate PowerShell cmdlets in terminal commands unless the engineer explicitly requests PowerShell.

- For long-running scaffold or build work, prefer real progress signals from command output, file markers, or Claude Code's built-in terminal progress UI.
- Do not invent percentage-complete estimates or claim progress cannot be checked until you first inspect the active terminal output, running task state, or the relevant completion marker on disk.
