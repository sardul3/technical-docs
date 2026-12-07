# Interactive HTML lesson spec

Produce one self-contained HTML file a beginner can open in a browser. Start from [../assets/lesson-shell.html](../assets/lesson-shell.html).

## Required page regions

1. **Header** — source title, authors/year, "Beginner lesson" badge, link to Sources.
2. **Progress nav** — sticky section list; highlight the active section on scroll.
3. **Hero learning goals** — 3–5 complete sentences stating what the reader will be able to do.
4. **Prerequisite glossary** — terms defined before the deep dive.
5. **Big-picture Mermaid** — one overview diagram with a caption and citation.
6. **Core sections** — one HTML `<section>` per major idea; include citations.
7. **Method / argument walkthrough** — stepped animation or numbered reveal.
8. **Evidence** — charts or tables for reported results (or a clear "no quantitative results" note).
9. **Check understanding** — questions with hidden answers (`<details>`).
10. **Remember / limits** — what the source shows and what it does not claim.
11. **Sources + coverage report**

## Libraries (CDN is OK)

Use the versions pinned in the shell unless the environment blocks them:

- Mermaid for diagrams
- Chart.js for graphs
- Optional: KaTeX if the source is equation-heavy

Keep the file usable offline enough that structure and text remain readable even if CDN scripts fail (show Mermaid source in `<noscript>` or a collapsible "Diagram description" list).

## Mermaid rules

- Prefer `flowchart TB` or `LR` for architecture; `sequenceDiagram` for protocols; `stateDiagram-v2` for states.
- Use the **same names** as the source for boxes.
- Put a prose caption under each diagram: what to notice + citation.
- After filling diagrams, ensure `mermaid.run()` (or `mermaid.init`) runs once on DOM ready.
- Provide an accessible text alternative: a short ordered list of the same edges/nodes.

## Charts

- Build charts only from numbers present in the source (or labeled toy data).
- Title the chart with the metric name and citation.
- Label axes. Include units.
- If the paper only gives a table, a simple bar or line chart is enough.

## Animation

Use motion for teaching sequence, not decoration:

- Step buttons: Previous / Next that reveal pipeline stages.
- CSS `@keyframes` or class toggles for highlight paths.
- Respect `prefers-reduced-motion: reduce` (jump to final state, no essential info only in motion).

Ship at least one intentional stepped reveal when the source describes a process.

## Layout and design constraints

- Readable max measure (~65–75 characters) for body text.
- Strong typographic hierarchy; avoid default system-only stacks when the shell already loads fonts.
- High contrast body text.
- Mobile: single column; nav collapses.
- Do **not** turn the lesson into a dashboard of cards. Sections are for reading and interaction.
- Avoid purple-on-white cliché themes; follow the shell's CSS variables unless the user requests a brand.

## Interactivity checklist

- [ ] Section nav works
- [ ] Mermaid renders
- [ ] Chart renders with cited numbers
- [ ] Step animation can move forward and back
- [ ] `<details>` answers work without JavaScript beyond native HTML
- [ ] Keyboard focus visible on buttons and links

## File naming

Default: `lessons/<short-slug>-lesson.html` under the workspace (create `lessons/` if needed). If the user names a path, use that path.
