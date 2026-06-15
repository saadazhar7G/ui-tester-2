# Optional Skills

This folder is the optional project skill pool for Claude Code.

Each skill must live in its own folder:

```text
.claude/skills/<skill-name>/SKILL.md
```

Keep supporting files, examples, scripts, and assets inside the same skill folder. Do not place loose `SKILL.md` files directly in `.claude/skills/`.

Optional skills are available for Claude agents to offer during relevant work, but they require user permission before being applied to a project.

Current skills:

- `granlund-ai-ui`: optional Granlund AI Team UI design system with bundled logo asset.
- `visual-companion`: optional browser companion that shows UI layout options as a minimal branded HTML page and reads the engineer's pick back into the session. Runs on the fly — the agent generates the page and a tiny stdlib server at runtime under `.vibekit/`. Bundles only `SKILL.md` and `visual-companion.md` (full reference).