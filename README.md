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

The skill supports staged deliverables such as a template page map, slide-by-slide outline, paste-ready copy, and figure placement. For framework and architecture figures, it uses ImageGen to create labeled box-and-arrow diagrams that follow the reference layout. It checks the labels and flow against project sources and uses editable slide text to repair any inaccurate generated text. Data charts use verified source values. For PDF templates it calls for splitting the source into one-page PDFs, rendering pages for visual inspection, and mapping PDF pages, printed template pages, screenshot IDs, and final slides separately.

