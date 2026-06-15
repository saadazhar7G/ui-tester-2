---
name: Granlund AI UI
description: "Optional Granlund AI Team UI design system for frontend builds. Use when building a UI with this template, when the user asks for UI options, or when they request a Granlund-branded, AI Team, or glass-style interface. Ask for explicit user permission before applying it."
when_to_use: "Frontend work only. This is an optional design direction, not the default. Agents may offer this skill during UI planning, but must ask whether the user wants the Granlund AI Team UI style before using it."
---

# Granlund AI UI

This optional skill provides the Granlund AI Team frontend design system for projects built from this template. It is a pool skill: agents may offer it during UI planning, but must get explicit user permission before applying it.

## Permission Rule

Before using this UI style, ask:

"Do you want to use the optional Granlund AI Team UI style for this frontend?"

Continue only after the user confirms. If the user declines or chooses another visual direction, do not apply this skill.

## Bundled Asset

Use the bundled logo asset when a Granlund logo is needed:

- `Granlund_logo_vertical_RGB.png` in this skill folder
- Reference it from the skill directory with `${CLAUDE_SKILL_DIR}/Granlund_logo_vertical_RGB.png`
- For web apps, copy it into the app's public/static asset folder using the bundled filename, usually `public/Granlund_logo_vertical_RGB.png`

Do not ask the user to provide a separate logo unless this file is missing or the app needs a different brand asset.

## References

Load only the reference file needed for the current UI task:

- [reference/design-system.md](reference/design-system.md): colors, typography, background, glass surfaces, and layout rules
- [reference/components.md](reference/components.md): logo chip, buttons, badges, rows, icons, and animation patterns
- [reference/checklist.md](reference/checklist.md): final design checks and avoid-list

## Core Direction

Build a restrained, professional Granlund AI Team interface using Plus Jakarta Sans, Granlund green, restrained orange accents, glass surfaces, clear engineering workflows, and predictable controls. Keep text plain and useful for mechanical and civil engineers.