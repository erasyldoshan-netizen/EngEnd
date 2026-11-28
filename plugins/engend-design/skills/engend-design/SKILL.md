---
name: engend-design
description: Generate UI that follows the EngEnd Edu design system (an English-learning platform: lessons, flashcards, quizzes, progress, course and plan cards). Use this skill whenever the user asks to design, build, mock up, or generate any screen, page, component, layout, or UI code for EngEnd, EngEnd Edu, or "Сөздік", or says "use our design system", "make it match the Figma", "build a lesson/quiz/course/profile/pricing screen", even if they do not say the words "design system". Covers tokens (colors, spacing, type), component library with Figma node ids, icons, and screen patterns, for both Figma output (via the Figma MCP) and HTML/CSS/React code.
---

# EngEnd design skill

Source of truth: Figma file `6jqS0JyFSslX7tG6YOUc1i` ("EngEnd-Edu"), page **Design System**. Never invent a style that the file already defines.

## Workflow

1. **Understand the screen.** Name the screen, its user goal, and which states it needs (empty, loading, error, success).
2. **Pick components first.** Open `references/components.md` and map every part of the screen to an existing component. Open `references/icons.md` for icons. Open `references/patterns.md` to find a ready screen pattern (lesson, quiz, course list, profile, pricing). Only compose a new element when nothing fits, and build it from tokens.
3. **Build.**
   - **In Figma** (Figma MCP available): load the `figma-use` skill, call `create_session`, then `use_figma`. Create instances, not copies: `const set = await figma.getNodeByIdAsync("<node id>"); const inst = set.defaultVariant.createInstance(); inst.setProperties({ "Role": "Primary", "Size": "M", "State": "Default" });` Set text through the text property (for example `Label#...`). Bind fills, strokes, padding and gap to the variables below, never to raw values. Use auto layout for every container.
   - **In code**: import `assets/tokens.css`, use the CSS variables and the `.type-*` classes, and mirror component names and variants (Button Role/Size/State).
4. **Check.** Run the checklist at the bottom. In Figma, take one screenshot and fix clipped or overlapping content.

## Hard rules

- **Color only from tokens.** `canvas` for page background, `surface` for cards/inputs/modals/header, `text` for primary text, `muted` for secondary text, `cobalt` for the one primary action and for links/focus/selected, `brand` for navy brand surfaces, `border` for borders and dividers. Status: `success/successWash`, `danger/error`, `amber/amberWash`. Full table in `references/tokens.md`.
- **One primary action per screen.** Use Role=Primary once; the rest are Secondary or Text. Destructive only for irreversible actions.
- **Spacing only from the scale** 4, 8, 12, 16, 20, 24, 32, 40, 48, 64. Cards use padding 16 and gap 8; page sections are separated by 32 or 48.
- **Radius** is 8 for buttons, inputs, cards, modals; 12 for quiz options. Stroke width 1.
- **Control heights**: Button S 32, M 40, L 48; Input 48. Use L for mobile primary buttons.
- **Typography**: only the seven `Type/*` styles (Inter). Display for hero, Title for screen titles, Heading for section titles, Body for paragraphs, Label for buttons and form labels, Small/Caption for helper text. Never set font size by hand.
- **Icons** come from `EngEnd / Icon / *` with Size 16, 24 or 32. Do not use emoji or external icon sets.
- **Contrast**: `text` on `surface`/`canvas`, `inverse` on `cobalt`/`brand`/`danger`. Do not put `muted` on `subtle` for essential text.
- **States**: every interactive element must use an existing State variant (Default, Hover, Pressed, Focus, Disabled, Loading, Error). Do not fake a state with a manual color.
- **Language**: UI copy follows the user's request. Keep labels short (1 to 3 words on buttons).
- **Layout**: mobile 375 wide with 16 side padding; web 1440 wide using the `Grid` 12-column component, content max width about 1200.

## Choosing components quickly

| Need | Use |
|---|---|
| Any button | Button / Web and mobile |
| Text field, password, search | Input / Field |
| Checkbox, radio, switch | Selection / Control |
| Site header, tab bar, footer | Navigation / Web header, Navigation / Tabs, Navigation / Footer |
| Course list item | EngEnd / Course card (Level A1 to B2) |
| Pricing | EngEnd / Plan card (Free, Plus, Mentor) |
| Progress | EngEnd / Progress / Linear, Ring or Steps |
| Quiz answer | Quiz option (Default, Selected, Correct, Incorrect) |
| Feedback after answer | Feedback (Tone) |
| Alerts, toasts, modals, empty states | Feedback / Inline alert, Toast, Modal, Empty state |

## Final checklist

- [ ] Every element is a component instance or built from tokens (no raw HEX, no raw numbers outside the scale).
- [ ] Exactly one primary button on the screen.
- [ ] Text uses `Type/*` styles; hierarchy is clear (one Title, then Heading, then Body).
- [ ] Interactive elements show correct states; loading, empty and error states exist where data is shown.
- [ ] Icons are from the EngEnd set with the right size.
- [ ] Auto layout is used, nothing overlaps or is clipped, and the screen fits 375 (mobile) or 1440 (web).

## References

- `references/tokens.md`: colors, spacing, radius, text styles.
- `references/components.md`: every component with node id, key, properties.
- `references/icons.md`: all 41 icons with ids.
- `references/patterns.md`: ready screen recipes.
- `assets/tokens.css`: CSS variables for code output.
