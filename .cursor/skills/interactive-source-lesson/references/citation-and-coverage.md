# Citations and coverage ledger

## Why this exists

The lesson must prove it came from a full read of the source. A coverage ledger and tight citations stop skimming and stop silent invention.

## Coverage ledger

Create a markdown or JSON list **before** teaching. Persist it to a temp file if the source is long.

Minimum fields per row:

| Field | Meaning |
|-------|---------|
| `id` | Stable id (`sec-3-1`, `pages-12-14`) |
| `title` | Heading or page range as printed |
| `status` | `unread` → `reading` → `noted` → `taught` / `omitted` |
| `notes_path_or_blob` | Where the line-by-line notes live |
| `lesson_anchor` | HTML `id` that teaches this unit, or `n/a` if omitted |
| `omit_reason` | Required when status is `omitted` |

Rules:

1. Add a row for every heading level 1–2 (and level 3 if it holds unique claims).
2. Add rows for abstract, figures/tables that carry results, and appendices.
3. Mark `noted` only after you wrote notes that reference concrete locations inside that unit.
4. Mark `taught` only after the HTML contains a section (or an explicit summary box) that cites that unit.
5. Default is to teach everything. Omit only with user permission or a stated reason in the coverage report.

### Batch reading for long sources

1. Read units in order until context is full.
2. Flush notes to disk (for example `/tmp/lesson-notes/<slug>/sec-2.md`).
3. Continue with the next unread units.
4. Do not draft final HTML until every row is `noted`, `taught`, or `omitted`.

## Citation format

Pick one scheme per lesson and keep it consistent.

### Inline parenthetical

- Paper with sections: `(Vaswani et al., 2017, §3.1)`
- Paper with pages only: `(Vaswani et al., 2017, p. 3)`
- Book chapter: `(Mitchell, 1997, ch. 3, p. 64)`
- Figure/table: `(Vaswani et al., 2017, Fig. 1)` / `(…, Table 3)`
- Equation: `(Vaswani et al., 2017, Eq. 2)`

### First bibliographic mention

On first citation, if helpful for beginners, you may write:

> Vaswani et al. (2017, §1) state the goal of the paper in plain terms: …

Later mentions can use the short parenthetical form.

### Quotes

- Prefer paraphrase + citation.
- Use a short quote when the exact wording is the lesson (definitions, theorem statements, warnings).
- Always use quotation marks and a location citation.
- Do not quote large blocks; fair-use teaching snippets only.

### What needs a citation

Cite:

- Definitions taken from the source
- Architectural choices and algorithms
- Reported metrics and dataset details
- Limitations and future work claims
- Interpretations of figures and tables

You may leave uncited:

- Pure navigation chrome ("Click Next to continue")
- Generic UI labels
- Clearly labeled "illustrative toy example (not from the source)" callouts

## Sources panel (required in HTML)

Include:

1. Full reference (authors, title, year, venue/publisher, DOI/URL if known).
2. The exact file or URL you read.
3. Access date for remote sources.
4. A short **Coverage report** table generated from the ledger.

## Anti-skim checklist

Run this before delivery:

- [ ] Ledger has no `unread` or `reading` rows.
- [ ] Related work / background was read and either taught or listed as omitted with reason.
- [ ] Every metric in a chart appears in the notes with a citation.
- [ ] Diagrams match the source's components and names (not a generic textbook drawing).
- [ ] Search lesson text for `often`, `usually`, `in practice`, `everyone knows` — keep only if the source says so, else delete.
- [ ] Any helper analogy is labeled as analogy and does not replace a citation.

## Conflict and uncertainty

If the source is ambiguous:

> The text in §4.2 does not state whether X is required. This lesson does not assume an answer.

If two passages conflict, show both with citations and say that the conflict exists.
