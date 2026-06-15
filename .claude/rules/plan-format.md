## Plan Format Rules

Plans in `plans/plan.md` follow a strict format for both humans and AI agents.

### Rules

1. **No code blocks in plans.** Plans describe WHAT to build, not HOW.
2. **Plain English tasks.** Every task must be understandable by a non-developer.
3. **Checkbox tasks.** Each phase uses `- [ ] task description` format.
4. **Phase structure.** At minimum:
   - Phase 1: Core value (smallest useful version)
   - Phase 2: Secondary features
   - Phase 3: Polish and edge cases
5. **Scope clarity.** Every plan has explicit "Must-have now", "Nice later", and "Not for v1" sections.
6. **No deployment in plan.** Infrastructure and hosting are out of scope. Granlund uses Azure — consult IT if needed later.
7. **Constitution check.** Every plan ends with a constitution compliance checklist.

### Template

The plan template lives at `.claude/templates/plan-template.md`. The planner agent uses this when creating `plans/plan.md`.

### Scaffold marker

After scaffold-builder completes, it appends `Scaffolded: yes` to the plan. This gates the implementer — no implementation begins without it.
