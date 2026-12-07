# STE-inspired writing (std-sse-100)

This skill uses **ASD-STE100 Simplified Technical English** as the clarity model. The user called this `std-sse-100`. Keep the spirit of STE, but always write **proper English with complete sentences** (subjects and verbs). Do not write telegram style.

Official STE is a controlled language with an approved dictionary. This skill applies a practical subset suitable for teaching beginners from academic sources.

## Goals

- A reader with no domain background can follow every sentence on the first read.
- Each sentence carries one idea.
- Technical nouns from the source stay consistent after you define them.

## Hard rules for lesson prose

1. **Complete sentences only.** Every sentence needs a subject and a finite verb. Do not drop articles to sound "simple."
2. **One idea per sentence.** If you need "and" to join two claims, split the sentence.
3. **Length caps**
   - Instructions and check steps: aim for **≤ 20 words**.
   - Explanations: aim for **≤ 25 words**.
   - If a sentence grows longer, split it or use a vertical list.
4. **Active voice by default.** Use passive only when the actor is unknown or the source states a result without an agent.
5. **No contractions** in the lesson body (`do not`, not `don't`), matching STE rule 4.2 spirit.
6. **No semicolons.** Use a period or a connecting phrase (`also`, `then`, `because of this`).
7. **Define on first use.** For a technical noun `T`, write: `A T is … (Author, Year, §x).` After that, reuse `T` without renaming it.
8. **One term per concept.** Do not alternate `model`, `network`, and `system` for the same object unless the source distinguishes them.
9. **Prefer plain verbs.** Use `use`, `show`, `measure`, `compare`, `train`, `test`. Avoid `utilize`, `leverage`, `facilitate` unless quoting.
10. **Vertical lists for procedures or parts.** Introduce with a full sentence ending in a colon. Make each list item a complete sentence when it states a claim.

## Soft rules

- Address the reader as `you` when giving learning steps.
- Put the main point first in a paragraph.
- Keep paragraphs to **one topic** and **≤ 6 sentences**.
- When you must keep a hard word from the source (for example `backpropagation`), define it immediately in plain words.
- Do not simplify so far that the meaning drifts from the cited claim.

## Allowed technical nouns

You may use:

- Terms defined in the source.
- Everyday English.
- Standard labels the source prints (dataset names, model names, theorem names).

When a synonym exists, pick the source's term and stick to it.

## Before / after

**Avoid (dense academic):**
> Leveraging a hierarchical attention mechanism, the proposed architecture facilitates improved long-range dependency modeling relative to prior baselines.

**Prefer (STE-inspired, complete sentences):**
> The authors add a hierarchical attention mechanism (Author, Year, §3).
> This design helps the model use information from distant tokens.
> They compare the result with earlier baseline systems (Author, Year, §4).

**Avoid (telegram / incomplete):**
> Model trains. Loss falls. Then test.

**Prefer:**
> The team trains the model on the training set (Author, Year, §4.1).
> The training loss decreases across epochs.
> Then they measure accuracy on the test set (Author, Year, §4.2).

## Self-check before publish

- [ ] No sentence is a fragment.
- [ ] No unexplained acronym on first appearance (expand once).
- [ ] Average sentence length feels short when read aloud.
- [ ] Each paragraph teaches one thing.
- [ ] Claims still match the citations after simplification.
