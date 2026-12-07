# Interactive HTML lesson spec

Produce one self-contained HTML file a beginner can open in a browser. Start from [../assets/lesson-shell.html](../assets/lesson-shell.html).

## Required page regions

Build a **playground**, not a reprinted chapter. Default visible copy per scene: 1–3 short sentences. Move denser explanation into collapsible “Dig deeper” panels.

1. **Hero** — source title, one-line hook, progress/XP style completion meter.
2. **Scene map** — jump links to interactive beats (not a wall of headings).
3. **Glossary as interaction** — flip cards, match games, or tap-to-reveal terms (not a long `<dl>` only).
4. **At least three motion/interaction patterns** among: toggles, pipeline/packet animation, decision tree, spectrum slider, drag/tap classify, live quiz with instant feedback.
5. **Big-picture diagram** — Mermaid or animated custom graphic with caption + citation.
6. **Evidence** — charts/tables when the source has numbers; otherwise an interactive comparison of qualitative tables.
7. **Boss check** — short quiz with immediate feedback (not only `<details>` spoilers).
8. **Sources + coverage** — can live in a final “Dig deeper” or footer panel; still required.

Avoid scrolling essays. If a section feels like rereading the book, split it into a scene with a control the learner must use.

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
