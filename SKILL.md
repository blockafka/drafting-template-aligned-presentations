---
name: drafting-template-aligned-presentations
description: Use when preparing or revising presentation slides from a PowerPoint, PDF, or screenshot template and the user expects its page roles, order, layout, text density, or figure placement to carry through.
---

# Drafting Template-Aligned Presentations

Use the supplied template as the page plan and visual reference. Each drafted slide must map to a source template page before its copy is written. The template's original page number, screenshot number, and final slide number are separate identifiers.

## Workflow

1. **Set the deliverable.** Confirm whether the user wants an outline, slide copy, visual placeholders, or an actual deck. Record the requested slide range and whether it includes the cover and closing page. Follow any phased-writing instruction.

2. **Inspect the template.**
   - For PPT/PPTX, inspect the page sequence and recurring layouts. Preserve the source file.
   - For PDF, use the `pdf` skill. Check the page count, split the source into one-page PDFs, and render the pages to images for visual review. Keep the original PDF unchanged. Record PDF page number, any printed slide number, and missing pages separately.
   - For screenshots, inventory filenames and inspect visible page numbers and sequence. Filenames alone do not establish slide order. If the user asks to renumber them, use the confirmed page order and keep an old-name-to-new-name mapping.
   - Use text extraction to find copy and labels; use rendered pages to confirm layout, hierarchy, figures, and visible text.

3. **Build the page map before drafting.** Make one row per final slide with: final slide number, template screenshot/file ID, original template page number, page role, action (reuse/adapt/combine/omit), and source material. Preserve distinct page roles and order by default. If the requested slide count requires omissions or combinations, map the proposed changes and their effect before drafting. Keep sections separate when the template gives them separate pages; change that mapping only when the user explicitly approves a different structure.

4. **Measure text density.** Estimate visible characters on each reference page, including titles, body copy, diagram labels, and table/chart text. Exclude screenshot UI, whitespace, punctuation, and page numbers when comparing character counts. For Chinese, compare character counts rather than word counts. Aim for roughly ±10% of the corresponding template page unless the user sets another target. If the source has dense figures or tables, compare both text volume and occupied area. Record the reference and draft counts in the manuscript notes, not on the slide.

5. **Draft with a fixed slide record.** Maintain the following information for each slide in working notes. Adapt the delivered manuscript to the user's requested level of detail:

   ```text
   Final slide number:
   Template ID / original page:
   Page role:
   Slide title:
   On-slide copy:
   Figure need: [specific placeholder and composition] / [no figure needed]
   Template text count / draft text count:
   Source and unresolved placeholders:
   ```

   Write copy that can be pasted into the slide. Preserve the reference page's actual content areas: if it contains a title and figure but no body copy, do not add a separate body paragraph. Keep layout instructions, sources, counts, and unresolved questions in working notes when the user requests a concise manuscript. A figure placeholder names what it shows, its arrangement, labels, and whether an existing asset can supply it. Keep the manuscript and outline synchronized when page roles or content change.

6. **Generate and place research visuals.** When a slide needs a research illustration, system architecture image, simulation scene, or conceptual scientific figure, use ImageGen to create the visual asset. Match the template's aspect ratio, palette, and visual density. Save the generated file inside the project deliverable and replace the manuscript placeholder with an embedded image or a relative asset link plus placement instructions. Inspect the generated image at slide size before handoff.
   - For framework and architecture diagrams, use a labeled diagram containing the supplied module names and relationship labels. Match the reference layout; use grouped rectangles, rounded boxes, ellipses and arrows as appropriate to show hierarchy, parallel elements and process flow. Do not replace a framework figure with a text-free illustrative composite.
   - When the reference is a dense scientific-project framework, preserve its visual hierarchy with clear grouped boundaries, strong section-heading bars, color-coded rectangular submodules, and labeled directional arrows. Keep the nested levels and work sequence visible; do not flatten a detailed framework into a few generic cards.
   - For Chinese-language framework figures, prefer Chinese full terms and omit English acronyms unless the user needs them. If the user asks to show project workload, add source-backed method, implementation, evaluation, and validation labels within each research area instead of compressing each area to a single generic phrase. Keep the added detail readable at slide size.
   - When depicting a real iterative research process, use a clearly directed closed loop and label the feedback. For a network architecture or a one-way data flow, show its actual connections instead; do not invent feedback or add an unrelated evaluation panel merely to close a loop.
   - Within each parent research panel, balance the character counts of sibling sub-box labels. Compare the labels as a group, rephrase outliers without losing source-backed meaning, and keep their visual widths similar so the panel reads as a deliberate set.
   - Match the figure to the page's subject. An architecture page should focus on the network structure, named layers and data flow; place training or evaluation elsewhere unless it explains a necessary connection. Label layer types and dimensions where source evidence supports them, and check that arrows attach to the components they actually connect.
   - Check the occupied area within each major panel, not only the figure as a whole. If a panel is disproportionately empty, enlarge and redistribute its groups, or add concise, source-backed subfeatures. Use consistent spacing, readable text and balanced sibling labels; do not invent features or dimensions to fill space. Mix nested boxes, ellipses and heading bars where they clarify hierarchy.
   - Route connections as direct horizontal or vertical lines where practical. Make merge and branch points unambiguous, avoid accidental crossings and misplaced labels, and use feedback arrows only where the underlying workflow supports them.
   - For a targeted revision, preserve the approved panels and change only the requested area; inspect the entire resulting image for unintended edits and compare labels, dimensions and links against the source before replacing the asset.
   - Inspect every generated label and arrow against the source. If ImageGen misspells, distorts, or omits text, correct it with an ImageGen edit/regeneration or overlay the exact label as editable PowerPoint text; never leave garbled labels in the final figure. Keep the exact slide copy in the manuscript as a source record.
   - Build data charts from verified source values and editable chart elements; never ask ImageGen to invent or render measured values. Use ImageGen for their illustrative artwork only when useful.
   - Regenerate or edit an image if it contains misspelled text, invented values, or visual details that conflict with the source. Do not leave an unresolved image placeholder after the asset is created.

7. **Check before handoff.** Verify the total slide count, continuous final numbering, every slide's template mapping, distinct page roles, text-density targets, source-backed facts, and all figure assets and placements. Keep contractual targets separate from achieved results. Leave unknown names, dates, finances, and results as explicit placeholders. Follow project-specific exclusions from the user. Create a PPT/PPTX only when requested.

## Quick Mapping Example

| Final slide | Template file | Original page | Role | Draft action |
|---|---|---:|---|---|
| 5 | T04 | 4 | Project objective | Adapt text, retain paragraph layout |
| 6 | T05 | 5 | Research content | Preserve as a separate page |
| 7 | T06 | 6 | Technical indicators | Preserve as a separate page |

The IDs are examples; use the actual filenames and page numbers from the supplied template.

## Common Mistakes

| Mistake | Correction |
|---|---|
| Using the template only for colors while inventing a new page order | Map each final slide to a template page and preserve page roles first |
| Combining pages to save time when the template separates their roles | Reduce repeated or unrelated material first; change page roles only with the user's approval |
| Replacing detailed template copy with one-line summaries | Compare visible character counts and page occupancy before finalizing |
| Treating PDF page number, printed slide number, and screenshot filename as interchangeable | Track each identifier in its own mapping column |
| Relying only on extracted PDF text | Render pages and inspect layout and labels visually |
| Filling gaps with invented names or results | Keep explicit placeholders and cite the source used for each factual claim |

