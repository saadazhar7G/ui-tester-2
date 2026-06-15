## Git

- Conventional commits: feat:, fix:, docs:, chore:, security:
- Branch: feature/AI-{ticket}-short-description
- Before scaffold or build work, check the current branch.
- Never do project file edits on `main` or in detached HEAD.
- If on `main`, create a feature branch first: `git checkout -b feature/AI-{ticket}-short-description`
- Keep work in small reviewable commits instead of one large end-of-task dump.
- At each meaningful checkpoint, show the engineer the suggested `git status`, `git add`, and `git commit` commands.
- Every PR references a Jira ticket
- Never force-push to main
- Always branch + PR, never commit directly to main
- Merge when tests pass locally - you own the code