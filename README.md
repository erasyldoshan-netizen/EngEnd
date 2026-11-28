# EngEnd Design Skill

A skill for AI agents (Claude Code / Claude) that generates UI matching the **EngEnd Edu** design system.

- Figma (design system): https://www.figma.com/design/6jqS0JyFSslX7tG6YOUc1i/EngEnd-Edu
- Skill: `plugins/engend-design/skills/engend-design/SKILL.md`

## What is inside

| Path | Content |
|---|---|
| `plugins/engend-design/skills/engend-design/SKILL.md` | workflow, hard rules, checklist |
| `.../references/tokens.md` | colors, spacing, radius, text styles |
| `.../references/components.md` | about 100 components with Figma node ids, keys, properties |
| `.../references/icons.md` | 41 icons x 3 sizes |
| `.../references/patterns.md` | lesson, quiz, catalog, pricing, profile, sign-in recipes |
| `.../assets/tokens.css` | CSS variables for code output |

## Install (Claude Code)

```
/plugin marketplace add erasyldoshan-netizen/EngEnd
/plugin install engend-design@engend
```

Restart Claude Code. For Figma output, connect the Figma plugin/MCP and share the EngEnd-Edu file.

## Example prompts

- "Build the quiz screen for a B1 vocabulary lesson using the EngEnd design skill."
- "Make a pricing page with Free, Plus and Mentor plans."
- "Generate an HTML sign-in page with EngEnd tokens."

## Design system summary

3 variable collections (Palette 20, Colors 21, Dimensions 10), 7 text styles (Inter), about 100 component sets, 41 icons.
