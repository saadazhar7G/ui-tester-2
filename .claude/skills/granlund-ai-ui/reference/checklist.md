# Granlund AI UI Checklist

Use this checklist before finishing a frontend that uses the optional Granlund AI UI skill.

## Permission

- The user explicitly approved the Granlund AI Team UI option.
- The UI work stayed limited to presentation and interaction details.
- Any new dependencies were approved or already matched the project stack.

## Branding

- `Granlund_logo_vertical_RGB.png` was copied from `${CLAUDE_SKILL_DIR}` into the app's public/static asset folder.
- The logo is visible, not distorted, and has `alt="Granlund"`.
- The logo is used as a brand cue, not as a decorative background.

## Visual Quality

- Plus Jakarta Sans is loaded or the project has a clear existing font system.
- Green is used for positive, approved, or primary states.
- Orange is reserved for warnings, review states, or secondary emphasis.
- Red is reserved for errors or low-confidence states.
- Glass surfaces use shared classes or tokens instead of one-off inline effects.
- No card is nested inside another card.
- No decorative blobs, bokeh, or standalone orb elements were added.

## Usability

- The first screen is the actual usable app experience, not a marketing page.
- Buttons use icons when familiar symbols exist.
- Text does not overflow buttons, cards, headers, panels, or navigation.
- Fixed-format UI elements have stable dimensions to avoid layout shift.
- Empty, loading, success, warning, and error states are covered where relevant.

## Verification

- The UI was checked at desktop and mobile widths when a runnable preview exists.
- The logo asset loads without a broken image state.
- Interactive controls have hover, focus, disabled, and active states where relevant.