# gt-phys-4321

PHYS 4321/4322 &mdash; Advanced Laboratory I/II

This repository contains course materials for PHYS 4321/4322 (Advanced Laboratory I/II), a 3-credit laboratory course offered at the School of Physics, Georgia Institute of Technology. Materials include the syllabus, welcome page, list of experiments, supplemental guides, and lecture slides.

The site is built with [Quarto](https://quarto.org/). Project configuration is in `_quarto.yml`; visual styling is in `gatech-theme.css`. It is intended to be hosted at **ajsteinmetz.github.io/gt-phys-4321** via GitHub Pages.

## Status

Last taught Fall 2026 (tag `fall-2026`). The site is a work in progress: not all course material has been migrated or revised, and work continues for the next offering. The site still shows the Fall 2026 details until the next term is set. Unfinished items are marked with `TBD` in the rendered text and `<!-- TODO: ... -->` in the source:

```bash
git grep -nE "TODO|TBD" -- "*.qmd"
```

Outstanding:

- `labs/` &mdash; descriptions and a page for each of the 13 experiments
- `lectures/lab-guidelines.qmd` &mdash; slides not yet written
- `supplemental/notebook-guidelines.qmd`, `supplemental/error-analysis.qmd` &mdash; not yet written
- `supplemental/technical-writing.qmd` &mdash; carried over from PHYS 4604; needs revision for this course

## Contents

- `course-files/` &mdash; `syllabus.qmd`, `ai-disclosure-statement.qmd`
- `labs/` &mdash; list of available experiments
- `supplemental/` &mdash; `technical-writing.qmd`, `notebook-guidelines.qmd`, `error-analysis.qmd`
- `lectures/` &mdash; RevealJS slides (`lab-guidelines.qmd`, `lab-report.qmd`) and lecture index

## Local Development

Requires [Quarto](https://quarto.org/docs/get-started/) 1.4 or later.

```bash
quarto render    # build to _site/
quarto preview   # live-reload preview
```

## Publishing

```bash
quarto publish gh-pages
```

The `gh-pages` branch contains only rendered output and should not be edited directly.

## Semester Rollover

At the end of each semester, tag the repository to preserve a snapshot before updating for the next term:

```bash
git tag fall-2026
git push origin fall-2026
```

Then, once the next term is set, update the semester, CRNs, meeting time, room, and schedule dates in:

- `index.qmd`
- `course-files/syllabus.qmd`
- `course-files/syllabus-latex/` (new file named for the term)
- `lectures/index.qmd`
- `CLAUDE.md` (the "This repo" section)
