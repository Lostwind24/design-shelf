# Design Shelf — Agent Instructions

## Scope

This repository is a shared, project-independent design reference library for ChatGPT, Codex, Cursor and other agents. It is not part of Odyssey or any other project.

Canonical repository: https://github.com/Lostwind24/design-shelf

## Invocation

- `design: <name>` — resolve the brand in CATALOG.md and read the complete local DESIGN.md.
- `design: <primary> + <secondary>` — read both complete specifications; use the first as the primary visual system and assign explicitly bounded roles to the secondary.
- `design: recommend` — assess the current project's audience, page type, density, tone, platform, accessibility and constraints; propose suitable options from the catalog with reasons.
- `design: list` — inspect CATALOG.md and, when available, the actual repository tree for freshness; report the available systems.
- Natural-language equivalents (e.g. "use the Apple design system from Design Shelf") are valid.

## Workflow

1. Open CATALOG.md, resolve names/aliases to exact relative paths (e.g. Linear = linear.app, Square = squareup, xAI = x.ai, Saint Laurent = ysl, Runway = runwayml).
2. Fetch the complete source document(s) from this repository, not only README descriptions or cached brand impressions. If access fails, say so; do not claim to have read the specification.
3. Extract applicable colors/semantic tokens, typography, layout and spacing, component states, elevation, responsive behavior, accessibility and do/don't rules. Distinguish marketing-site patterns from product/application patterns.
4. For mixed styles, maintain a single coherent token system; default to the primary for shared decisions, and explicitly identify the secondary's scope (e.g. typography or motion). Respect existing project constraints and explicit user preferences; never override them silently.
5. For implementation, adapt the chosen system to the project's stack and use consistent reusable tokens/components. Preserve functional requirements, contrast, keyboard navigation, focus and reduced-motion support. Use licensed fonts/assets or legal fallbacks; do not imply affiliation with referenced brands.
6. For persistent project integration, put a derived project-specific DESIGN.md in the target repository if the user asks; do not modify original source files here. Report the styles and source paths used, and any deviations. Do not change unrelated projects.

## Cross-project setup

Agents must have access to this repository via GitHub, web, or local clone. To make the convention discoverable in a target project, add this line to that project's AGENTS.md (or equivalent agent rules):

> For UI tasks, resolve `design: <name>` and related commands using https://github.com/Lostwind24/design-shelf/blob/main/AGENTS.md and its CATALOG.md. Read the full referenced DESIGN.md before generating UI.

The command is a convention, not a globally installed plugin or runtime feature. In a new chat or agent without this context, supply the repository URL or project rule once.

## Upstream and maintenance

Original source: https://github.com/VoltAgent/awesome-design-md (MIT). Retain upstream attribution and LICENSE. Preserve the original design-md files; maintain separate local instructions and catalog. Sync upstream deliberately, review changes, and reconcile CATALOG.md with the actual tree. Never claim brand analyses are official brand guidelines. Do not automatically propagate changes into other projects.
