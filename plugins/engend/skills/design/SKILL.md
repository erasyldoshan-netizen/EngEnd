---
name: design
description: Build or review EngEnd interfaces in Figma. Use for course catalogs, lessons, quizzes, progress, offers, teacher board mode, and component selection.
---

# EngEnd Design Skill

EngEnd provides free A1–B2 English lessons, flashcards, and quizzes. Speaking clubs and personal feedback are optional paid services. Use the existing EngEnd design library as the source of truth.

## Workflow

1. Open the Figma source linked in [components.md](references/components.md). Identify the user role, task, and screen state.
2. Find the required components in the catalog. Inspect their actual variant properties and IDs before using them. If working in the same file, instantiate local components. In another file, import published components through their verified library keys, if available.
3. Build a 1440 px desktop frame on the Design page. Apply the text styles, spacing and color variables described in [foundations.md](references/foundations.md).
4. Verify readable Kazakh text, visible focus, meaningful feedback and navigation out of error states. Confirm that the component instances remain linked. Report any missing assets or Figma access limitations.
5. If a required component is missing, identify the closest reusable component and document the needed variant. If Figma is unavailable, return a layout specification with component names and states.

## UI rules

- Put one Primary action per screen. Use Secondary for supporting actions and Text for navigating back.
- Use role-based color variables and text styles. Pair quiz feedback color with an icon and a short explanation. Indicate progress as a number or completed steps.
- Keep free access clear. Offer paid speaking practice separately from the lesson flow. Label prototype prices as examples.
- Student: offer beginner and improvement paths. Show the correct answer and short explanation after checking. Use flashcards for review.
- Teacher: keep the prompt and answers large enough for a projector. Hide the solution until Show answer. Allow previous and next navigation and provide an exit action.
- Admin: organize course editing around draft, preview and publish. Keep course settings and teacher controls in their respective role views.
- Use [icons.md](references/icons.md) to select symbols and sizes.
