# HBCOT paper

ICML 2027 submission. Sources are split per section under `sections/` so they can be written
one at a time; `main.tex` only holds the preamble, the title block and the `\input` list.

- `sections/intro.tex` — written (2026-12-14); numbers marked `\TBD{}` wait on the 500-task run.
- `sections/{method,setup,results,analysis,limitations,conclusion}.tex` — stubs with TODO notes.
- `refs.bib` — placeholders; verify each entry before submission.

Build: `pdflatex main && bibtex main && pdflatex main && pdflatex main`
