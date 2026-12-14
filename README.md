# Drafting Template-Aligned Presentations

**GitHub repository:** `blockafka/-drafting-template-aligned-presentations`

**Codex skill name:** `drafting-template-aligned-presentations`

A reusable Codex skill for planning and drafting presentations that follow a supplied PowerPoint, PDF, or screenshot template. It focuses on matching page roles, page order, text density, layout, and image placement while keeping project facts tied to source materials.

## Contents

- `SKILL.md` — the complete skill definition.

## Install in Codex

Clone this repository into the user skills directory:

- Windows: `%USERPROFILE%\.agents\skills\drafting-template-aligned-presentations`
- macOS/Linux: `~/.agents/skills/drafting-template-aligned-presentations`

Restart or refresh Codex so it can discover the skill. Invoke it when preparing a deck from a supplied template or when matching slide structure and text volume matters.

## Typical use

The skill supports staged deliverables such as a template page map, slide-by-slide outline, paste-ready copy, and figure placement. For research illustrations, architecture figures, and simulation visuals, it uses ImageGen to create project assets and replace manuscript placeholders. Exact labels, equations, chart values, and arrow relationships remain source-checked and editable in the slide. For PDF templates it calls for splitting the source into one-page PDFs, rendering pages for visual inspection, and mapping PDF pages, printed template pages, screenshot IDs, and final slides separately.

