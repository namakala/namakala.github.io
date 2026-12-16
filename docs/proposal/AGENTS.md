# Proposal Agent Guide

This directory holds the research proposal chapters rendered by the `proposal`,
`web`, `site` and `intro-essay` profiles.

## Editing intent

- Keep chapter 1 (`intro.qmd`) free of definitional material. Definitions live in
  the literature review.
- Prefer one claim per paragraph, cite every empirical claim, and route the
  evidence through the existing literature review rather than restating it.
- Check which profile a passage reaches before editing it. Text inside a
  `content-visible` or `content-hidden` div renders for one profile only.

## Chapters

| File | Role |
|------|------|
| `index.qmd` | Abstract for `proposal`, listing page elsewhere |
| `intro.qmd` | Background, Research Questions, Objectives, Scope, Novelty, Benefits |
| `litrev.qmd` | Literature review with knitr tables |
| `research-framework.qmd` | Conceptual framework, operational definition table, hypotheses |
| `methods.qmd` | Methods, UI variant, included by every active profile |
| `summary.qmd` | Short closing summary |
| `references.qmd` | Bibliography via the `#refs` div |

Variable and instrument definitions live in `op-definition.yml` and are rendered
by `research-framework.qmd`.

## Methods

`methods.qmd` includes `methods/_article5-ui.qmd` only, which in turn includes its
sub-partials from `methods/article5/`. All `methods/*.qmd` files are include
partials with no YAML frontmatter and no standalone title.

`methods-rug.qmd` and the partials `_article1.qmd` through `_article4.qmd` plus
`_article5-rug.qmd` belong to the RUG variant. No active Quarto config references
them, so nothing they contain is rendered. Do not move content between variants.

## Profiles

| Profile | Format | Notes |
|---------|--------|-------|
| `proposal` | PDF (xelatex) | `style/ui.tex` template |
| `web` | HTML | adds a `# References` block with the `#refs` div |
| `site` | HTML | book part with subchapters |
| `intro-essay` | HTML/PDF | uses `intro.qmd` and `references.qmd` only |

## Content Rules

- Academic tone, British English throughout.
- Citations use `@citekey`, and every key must exist in the root `ref.bib`.
- Avoid colons and semicolons in prose.
- R code chunks default to `echo: false`; methods partials set `freeze: false`.
- Figures use `knitr::include_graphics()` with paths relative to `../../fig/`.
