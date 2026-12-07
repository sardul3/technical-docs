---
name: interactive-source-lesson
description: >-
  Turn a research paper or book chapter into a beginner-friendly interactive HTML
  lesson with Mermaid architecture diagrams, animations, graphs, and inline
  citations. Use whenever the user asks to learn from, digest, teach, explain,
  walk through, or convert a paper, PDF, arXiv link, book chapter, textbook
  section, or academic article into an interactive lesson, study guide, tutorial,
  or HTML learning experience — even if they do not say "skill" or "STE". Prefer
  this skill over a plain summary when the goal is teaching a beginner.
---

# Interactive Source Lesson

Build a **complete, beginner-level interactive HTML lesson** from one research paper or one book chapter. The lesson must be grounded only in what you freshly read from the source. Trained knowledge is a last resort for general literacy (for example, what a neural network is), never for claims about this specific text.

## Non-negotiables

1. **Read the whole source.** Do not skim. Work section by section, line by line (or paragraph by paragraph for dense PDFs). Time spent gathering context is expected and correct.
2. **Do not invent.** If the source does not say it, do not teach it as fact. Mark gaps as "Not stated in the source."
3. **Cite everything teachable.** Every definition, claim, formula, figure meaning, and result needs a citation back to the source location (page, section, or paragraph).
4. **Absolute beginner audience.** Assume no domain background. Define every technical term on first use.
5. **Writing style: ASD-STE100-inspired ("std-sse-100") with full English sentences.** Short, clear, complete sentences. No telegraphic fragments. See [references/ste-writing.md](references/ste-writing.md).
6. **Output is interactive HTML**, not Markdown alone. Prefer **play-first** scenes over book-like walls of text: flips, toggles, stepped animations, mini-games, and short beats. Put long prose behind “Dig deeper.” See [references/html-lesson-spec.md](references/html-lesson-spec.md) and [assets/lesson-shell.html](assets/lesson-shell.html).

## When to read supporting files

| Need | File |
|------|------|
| Sentence rules and word choice | [references/ste-writing.md](references/ste-writing.md) |
| HTML structure, Mermaid, charts, animation | [references/html-lesson-spec.md](references/html-lesson-spec.md) |
| Coverage ledger, citation format, anti-skim checklist | [references/citation-and-coverage.md](references/citation-and-coverage.md) |
| Starter HTML shell to copy and fill | [assets/lesson-shell.html](assets/lesson-shell.html) |
| Example user prompts | [examples.md](examples.md) |

Read the reference files **before** drafting the lesson body.

## Workflow

Copy this checklist and keep it updated while you work:

```
Source lesson progress:
- [ ] 1. Obtain and identify the source
- [ ] 2. Build a coverage ledger (every section/heading)
- [ ] 3. Read line-by-line; take notes with locations
- [ ] 4. Extract glossary, claims, methods, results, open questions
- [ ] 5. Plan visuals (Mermaid / charts / animations) from the notes
- [ ] 6. Draft lesson outline for beginners
- [ ] 7. Write interactive HTML from the shell
- [ ] 8. Wire citations and bibliography
- [ ] 9. Coverage audit (ledger vs lesson)
- [ ] 10. STE prose pass + open the HTML to verify render
```

### 1. Obtain and identify the source

- Accept a file path, pasted text, DOI, arXiv URL, or book chapter PDF/EPUB.
- Record bibliographic fields you can verify from the source itself: title, authors, year, venue or publisher, DOI/URL, chapter number, page range.
- If the file is a PDF or remote page, use available extract/read tools. Prefer tools that preserve page or section order. Do not rely on a search-snippet summary as the source.
- If the user gave only a title, fetch the full text (or ask for the file) before teaching. Do not teach from memory of a famous paper.

### 2. Build a coverage ledger

Before explaining anything, list every top-level and second-level heading (or page range if there are no headings). Mark each row `unread`.

Example ledger rows: `Abstract`, `1 Introduction`, `2 Related Work`, `3 Method`, `3.1 Encoder`, `4 Experiments`, `5 Conclusion`, `Appendix A`.

Full ledger rules: [references/citation-and-coverage.md](references/citation-and-coverage.md).

### 3. Read line by line

For each ledger row, in order:

1. Read the full text of that unit. Do not jump ahead.
2. Write short notes in your own words **tied to locations** (section id, page, paragraph).
3. Capture: definitions, assumptions, inputs/outputs, algorithms or procedures, equations (keep symbols as printed), figures/tables and what they show, experimental setup, results, limitations, and any claim the authors stress.
4. Mark the ledger row `read` only after notes exist for that unit.
5. If a forward reference appears ("see Section 4"), note it, but do not skip ahead to write the lesson from unread text. Finish the current unit first.

**Anti-skim rule:** If you catch yourself summarizing a long section from the first and last paragraphs only, stop and re-read the middle.

### 4. Extract teaching assets from notes only

From the completed notes (not from prior knowledge), produce:

- **Glossary** — every term a beginner needs, with a one-sentence definition grounded in the source.
- **Claim list** — what the source asserts, each with a citation.
- **How it works** — steps or architecture as stated by the authors.
- **Evidence** — experiments, proofs, examples, or worked illustrations the source provides.
- **Limits and open questions** — what the source does not claim or leaves unclear.
- **Visual candidates** — systems that need a Mermaid diagram; numbers that need a chart; processes that need a short animation.

### 5. Plan visuals

Use a visual only when it teaches something the prose alone makes hard:

- **Mermaid** for architecture, pipelines, state machines, data flow, taxonomy.
- **Charts** (Chart.js or similar CDN) for quantitative tables or reported metrics.
- **CSS/JS animation** for step-through processes (for example, token flow, train/eval loop).

Do not decorate. Every visual must map to a cited part of the source.

### 6. Draft the beginner outline

Order for absolute beginners (adjust only if the source is not empirical):

1. What this source is and why a beginner should care (cited motivation).
2. What you need to know first (prerequisites drawn only from terms the source uses).
3. Big picture (one Mermaid overview).
4. Core ideas, one section at a time, matching source order when possible.
5. How the method or argument works (step animation or second diagram).
6. What was tested or shown, and what the numbers/figures mean.
7. What to remember; what the source does **not** prove.
8. Guided check-your-understanding questions (answers expandable), all answerable from the lesson + citations.
9. Full bibliography and coverage report.

### 7. Write the interactive HTML

1. Copy [assets/lesson-shell.html](assets/lesson-shell.html) to a sensible output path (for example `lessons/<slug>.html` or the path the user named).
2. Fill every `data-fill` region. Remove placeholder comments.
3. Follow [references/html-lesson-spec.md](references/html-lesson-spec.md) for nav, Mermaid init, charts, motion, accessibility, and mobile layout.
4. Keep prose in STE-inspired style: complete sentences, short length, active voice, terms defined once then reused consistently.

### 8. Citations

Inline form (pick one scheme and keep it consistent):

- Papers: `(Author et al., Year, §3.2)` or `(Author et al., Year, p. 4)`
- Books: `(Author, Year, ch. 5, p. 112)`

Also add a visible **Sources** panel and a footnote or sidenote list. Quote sparingly; prefer paraphrase + citation. When a short quote is needed for precision (definitions, theorem statements), use quotation marks and cite the location.

Details: [references/citation-and-coverage.md](references/citation-and-coverage.md).

### 9. Coverage audit

Before you call the lesson done:

- Every ledger row is either taught, explicitly folded into a cited summary box, or listed under "Present in source but omitted" with a reason (for example, "appendix proofs omitted by user request").
- No lesson section exists without a citation trail.
- Search the HTML for weasel phrases (`probably`, `typically in the field`, `as is well known`) that are not backed by the source — remove or cite them.
- Confirm Mermaid blocks render and charts have real numbers from the source (or clearly labeled toy illustrations).

### 10. Verify

- Open or serve the HTML and confirm navigation, Mermaid, charts, and animations work.
- Skim the prose once for STE limits (sentence length, one idea per sentence, defined terms).
- Give the user the file path and a one-paragraph description of how to open it.

## Output contract

Deliver:

1. The interactive `.html` file (self-contained except for CDN imports allowed in the shell).
2. Optional: the coverage ledger as a short appendix inside the HTML (required section `Coverage report`).
3. A brief chat reply: source identified, lesson path, and any parts of the source that were unreadable or out of scope.

Do not deliver only Markdown unless the user explicitly asks to skip HTML.

## Edge cases

| Situation | Action |
|-----------|--------|
| Source too long for one context window | Read and note in batches; persist notes to a temp file; continue until the ledger is complete; then write HTML. |
| Paywalled / unreadable PDF | Tell the user what failed; ask for a text/PDF export; do not invent the missing pages. |
| User wants "just chapter 3" | Ledger and teach only that chapter; still cite book metadata; do not import other chapters from memory. |
| Math-heavy paper | Keep equations; explain each symbol in STE prose; add a worked numeric toy example only if the source provides one, or label clearly as "illustrative numbers not from the source." |
| Conflicting statements in source | Present both with citations; do not silently pick one. |

## Anti-patterns

- Teaching the "famous version" of a paper instead of the provided PDF.
- Skipping related work or appendices without listing them in the coverage report.
- Walls of jargon without first-use definitions.
- Diagrams that show a generic architecture from memory rather than the authors' figure/text.
- Flashy animation with no pedagogical step labels.
- Incomplete sentences, emoji ornamentation, or dense academic prose for beginners.
