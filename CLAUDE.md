# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Short paper (ACL style) for the Second Workshop on Open Reasoning Across Cultures and Languages (ORACLE 2027, co-located with EACL 2027), on cross-lingual chain-of-thought reliance. The title and framing are NOT fixed: the students (Tom and Christine) choose the main claim; the current title is a placeholder. The repository is a LaTeX paper, not code.

This is a supervised student paper. The skeleton carries `\hint{...}` prompts (gray italics) written by the supervisor: they say where to discuss something, never what to conclude. When editing on request, do not replace hints with finished arguments unless the students have written or asked for that specific content; default to tightening their prose, not generating the paper's claims.

- Main file: `acl_latex.tex` (single document; sections are inlined, not `\input`-ed).
- Bibliography: `custom.bib`, compiled via `\bibliography{custom}` and `acl_natbib.bst`.
- Style: `acl.sty` is loaded with `[review]`. The workshop is double-blind, so authors stay anonymous until acceptance; the camera-ready author block is commented out at the top of the file.
- Experimental results live in the `tomf0/rio_project` repository and in the shared results workspace; numbers in the tables are transcribed from there and should be re-checked against `analysis/draft_tables.py` output before submission.

### Venue constraints

- Submission deadline 15 January 2027; workshop 15 March 2027.
- Submitted through OpenReview, `eacl.org/EACL/2027/Workshop/ORACLE`.
- Short papers allow 4 pages of content through the Discussion, plus unlimited Limitations, Ethics, Acknowledgments, references, and appendix. Long papers allow 8. This draft is scoped as a short paper; it becomes a long paper only if the second model and the shared-trace parametric run both land.
- Archival unless we decide otherwise. Only archival submissions enter the proceedings.

## Build

There is no Makefile. Standard `latexmk`:

```
latexmk -pdf acl_latex.tex     # full build (runs bibtex automatically)
latexmk -c                     # clean aux files (keeps PDF)
```

For a single test build without latexmk: `pdflatex -> bibtex -> pdflatex -> pdflatex` on `acl_latex.tex`. The bib database is `custom` (no extension) because of `\bibliography{custom}`.

PDFs are gitignored. Figure PDFs placed in the repo root are tracked exceptions and are referenced by name in `\includegraphics` — do not rename them without updating the `.tex`.

## Conventions for editing the paper

These rules govern any prose destined for the paper. They reflect the author's voice; violating them makes the text read as AI-generated. They apply equally to body text, captions, and the abstract.

### Say it once, never twice, never zero times
State each claim, fact, number, and example exactly once. Never twice for emphasis; never zero times because it felt implicit. Abstract and introduction will share framing by convention, but should not echo specific numbers or examples verbatim. The body argues a result; the appendix elaborates — they do not paraphrase each other. When in doubt, the body keeps the claim and the appendix defers (e.g., "see §X"), or vice versa.

### American English
Use `-ize`/`-ization`, `-or`, `-er` throughout: analyze, normalize, renormalize, behavior, favor, center, modeled, modeling, artifact. Exceptions: proper nouns and BibTeX keys/entries (leave as-published).

### No em-dashes in body prose
Do not use `---` as a parenthetical, dramatic pause, or stylistic break. Use parentheses, commas, colons, or restructure. En-dashes (`--`) for numeric ranges like `.085--.141` are fine.

### No "not X, but Y" / "does not X — it Y" inversions
Avoid negating one framing to pivot to another for rhetorical effect. State the positive claim directly. This pattern is an AI cliché, especially with an em-dash.

### No editorializing adjectives
Words like "serious", "remarkable", "compelling", "striking", "non-trivial" add framing without evidence. Let citations and numbers carry the weight.

### Captions are fact-only and short
Captions identify what is shown and how to read it (axes, units, column meanings, methodology essentials). They do NOT contain analysis, interpretation, or conclusions — those belong in the body.

### Terminology
Say *reliance*, not *faithfulness*, for what the intervention metrics measure, and say so once in Related Work with the citation. Keep *faithfulness* for the construct and for other people's claims about it.

## Custom macros (defined in `acl_latex.tex`)

- `\hint{...}` — supervisor prompt in gray italics: a nudge about what a passage could discuss. Remove each one as its section gets written; never expand one into content.
- `\ej{...}` — inline author note in blue italics. Treat as a TODO marker; do not leave new ones in committed prose unless asked.
- `\graylipsum{N}` — gray lipsum filler for incomplete sections. Same: drafting aid, not for final text.

## Workflow notes

- Preserve existing citations and LaTeX macros exactly when editing.
- Prefer minimal, targeted edits over wholesale rewrites unless asked.
- Every table in the draft currently holds numbers from the 9–10 December Gemma-3-4B run. They are starting points, not final: the Japanese letter-prior rescoring, the shuffled-option run, and the shared-trace parametric run will all move cells. Flag a table as stale rather than silently editing a number.
- `formatting.md` and `README.md` are upstream from `acl-org/acl-style-files` — do not edit them as if they were project docs.
