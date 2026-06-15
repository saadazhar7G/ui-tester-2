# Granlund AI UI Design System

Use this reference after the user approves the optional Granlund AI UI skill.

## Visual Direction

- Quiet, work-focused interfaces for internal engineering tools.
- Glass-style surfaces with restrained green and orange accents.
- Dense but readable layouts built for scanning, comparison, and repeated action.
- Real controls and workflows first; avoid marketing-style hero pages for tools.
- No decorative blob elements, bokeh, or standalone orbs. Use subtle background gradients only when they support depth.

## Assets

The skill bundles the Granlund vertical RGB logo:

- Source: `${CLAUDE_SKILL_DIR}/Granlund_logo_vertical_RGB.png`
- Target in web apps: `public/Granlund_logo_vertical_RGB.png`
- Use in markup: `/Granlund_logo_vertical_RGB.png`

Use the bundled logo instead of asking the user to provide a separate logo file.

## CSS Tokens

Define these tokens in the global stylesheet.

```css
:root {
  --granlund-green: #006b3c;
  --granlund-green-soft: rgba(0, 107, 60, 0.08);
  --granlund-orange: #e85d04;
  --granlund-orange-soft: rgba(232, 93, 4, 0.10);
  --status-error: #dc2626;

  --text-primary: #1a1a1a;
  --text-secondary: #666666;
  --text-muted: #8a8a8a;

  --surface-glass: rgba(255, 255, 255, 0.62);
  --surface-glass-strong: rgba(255, 255, 255, 0.78);
  --surface-border: rgba(255, 255, 255, 0.82);
  --surface-shadow: 0 16px 44px rgba(0, 0, 0, 0.10);
}
```

## Global Typography

Use Plus Jakarta Sans. Keep letter spacing at `0`.

```html
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

```css
body {
  font-family: "Plus Jakarta Sans", system-ui, sans-serif;
  font-size: 13px;
  letter-spacing: 0;
  -webkit-font-smoothing: antialiased;
  min-height: 100vh;
  color: var(--text-primary);
  background:
    radial-gradient(ellipse 70% 52% at 16% 18%, rgba(0, 107, 60, 0.18), transparent 68%),
    radial-gradient(ellipse 62% 48% at 86% 82%, rgba(232, 93, 4, 0.12), transparent 70%),
    #eceeed;
}
```

## Type Scale

| Role | Size | Weight | Letter spacing |
|------|------|--------|----------------|
| Page title | 24px | 600 | 0 |
| Section heading | 16px | 600 | 0 |
| Body | 13px | 400 | 0 |
| Caption | 11px | 400 | 0 |
| Button label | 12px | 500 | 0 |
| Badge | 10px | 600 | 0 |
| Micro label | 8px | 600 | 0 |

## Surfaces

Use these classes consistently instead of recreating glass effects inline.

```css
.glass-surface {
  position: relative;
  background: var(--surface-glass);
  backdrop-filter: blur(28px) saturate(180%);
  -webkit-backdrop-filter: blur(28px) saturate(180%);
  border: 1px solid var(--surface-border);
  border-radius: 16px;
  box-shadow: var(--surface-shadow);
}

.glass-nested {
  position: relative;
  background: var(--surface-glass-strong);
  backdrop-filter: blur(14px) saturate(150%);
  -webkit-backdrop-filter: blur(14px) saturate(150%);
  border: 1px solid rgba(255, 255, 255, 0.78);
  border-radius: 8px;
}
```

## Layout Patterns

- Use sticky headers for workflow tools.
- Use full-width bands or unframed layouts for page sections.
- Use cards only for repeated items, panels, modals, and framed tools.
- Do not nest cards inside cards.
- Keep panels stable with fixed min/max dimensions, grid tracks, or aspect ratios.
- For split workspaces, prefer a two-panel layout with the main work area on the left and details/actions on the right.

## Status Colors

| Meaning | Color |
|---------|-------|
| Good / approved / high confidence | `var(--granlund-green)` |
| Warning / review / medium confidence | `var(--granlund-orange)` |
| Error / low confidence | `var(--status-error)` |

Use orange and red only for warning, review, or error states.

## Motion

- Use motion sparingly for state changes, row expansion, modals, and button feedback.
- Entry animations: 180-420ms.
- Interaction animations: 120-220ms.
- Avoid long decorative motion.

```tsx
const SPRING = [0.34, 1.56, 0.64, 1] as const;
```

## Do Not

- Do not use a second icon library alongside Lucide.
- Do not substitute another brand font unless the project already has a locked typography system.
- Do not add decorative orbs, bokeh blobs, or animated blob layers.
- Do not use visible in-app text to explain the UI style or keyboard shortcuts.
- Do not let text overflow buttons, cards, panels, or navigation items.