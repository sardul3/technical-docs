# Example invocations

## Example 1 — local PDF paper

User:
> Turn `~/papers/attention-is-all-you-need.pdf` into an interactive beginner lesson. Read it fully. Use std-sse-100.

Agent should:

1. Read `references/ste-writing.md`, `references/html-lesson-spec.md`, and `references/citation-and-coverage.md`.
2. Extract the PDF in section order and build a coverage ledger.
3. Copy `assets/lesson-shell.html` to `lessons/attention-is-all-you-need-lesson.html` and fill it.
4. Cite sections such as `(Vaswani et al., 2017, §3.1)`.

## Example 2 — book chapter only

User:
> Make an interactive HTML lesson from chapter 5 only in `designing-data-intensive-applications.pdf`.

Agent should ledger the whole TOC enough to identify chapter 5 bounds, read only that chapter line by line, teach that chapter, and list other chapters as omitted with reason `out of requested scope`.

## Example 3 — refuse memory teaching

User:
> Explain BERT interactively; I did not attach the paper.

Agent should ask for the paper/chapter file or URL and not generate a “from memory” BERT lesson under this skill.
