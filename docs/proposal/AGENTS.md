# Proposal Agent Guide

This directory contains the research proposal content. It is used by the `proposal`, `web`, `site`, and `intro-essay` profiles.

## Chapter Sequence

| File | Role | Notes |
|------|------|-------|
| `index.qmd` | Listing page / abstract | Profile-conditional: abstract for proposal, listing for others |
| `intro.qmd` | Introduction | Substantial (~120 lines), background + key issues, Scope, Novelty and Benefits |
| `litrev.qmd` | Literature review | R code chunks, knitr tables |
| `research-framework.qmd` | Theoretical framework | R code chunks |
| `methods.qmd` | Methods (UI variant) | Includes `_article5-ui.qmd` only |
| `methods-rug.qmd` | Methods (RUG variant) | Includes `_article1-4.qmd` + `_article5-rug.qmd`; not referenced by an active Quarto config |
| `summary.qmd` | Summary | Short (~7 lines) |
| `references.qmd` | Bibliography | Uses `#refs` div for Pandoc bibliography |

Note: chapter 1 (`intro.qmd`) no longer carries the definitional material, which now lives in the literature review. It presents the background, Scope, Novelty and Benefits.

Active profile configs (`_quarto-proposal.yml`, `_quarto-web.yml`, `_quarto-site.yml`) all point at `methods.qmd`. No config in the repository includes `methods-rug.qmd`.


## Methods Variants

Two separate methods files exist for different institutional contexts:

- **`methods.qmd`** — UI version. Slim, includes only `_article5-ui.qmd`. This is the file referenced by the active `proposal`, `web` and `site` profiles.
- **`methods-rug.qmd`** — RUG version. Full, includes `_article1.qmd` through `_article5-rug.qmd`. Neither this file nor its article partials are referenced by an active Quarto config.

Do not mix content between variants. Each includes its own set of partials. The RUG-only article partials are retained for reference but do not feed any rendered profile.

## Methods Partials Hierarchy

```
methods/
├── _article1.qmd          # Article 1 methods
├── _article2.qmd          # Article 2 methods
├── _article3.qmd          # Article 3 methods
├── _article4.qmd          # Article 4 methods
├── _article5.qmd          # Article 5 base (shared)
├── _article5-ui.qmd       # Article 5 UI-specific
├── _article5-rug.qmd      # Article 5 RUG-specific
└── article5/              # Sub-partials for article 5
    ├── _study-design.qmd
    ├── _research-population.qmd
    ├── _research-sample.qmd
    ├── _sample-size.qmd
    ├── _inclusion.qmd
    ├── _exclusion.qmd
    ├── _location-time.qmd
    ├── _data-collection.qmd
    ├── _data-processing.qmd
    ├── _data-analysis.qmd
    ├── _univariate.qmd
    ├── _bivariate.qmd
    ├── _multivariable.qmd
    └── _dummy-table.qmd
```

All `methods/*.qmd` files are partials. They have no YAML frontmatter and no standalone title. Only `_article5-ui.qmd` and the `article5/` sub-partials are pulled in by an active profile; `_article1.qmd` through `_article4.qmd` and `_article5-rug.qmd` belong to the unreferenced RUG variant.

## Profile Behavior

The active Quarto configs reference `methods.qmd` only, so the `proposal` profile includes `methods.qmd`, as do the `web` and `site` profiles. `methods-rug.qmd` and its article partials (`_article1.qmd` through `_article5-rug.qmd`) are not referenced by an active config, so they are not rendered by any profile.

| Profile | Format | Notes |
|---------|--------|-------|
| `proposal` | PDF (xelatex) | Uses `style/ui.tex` template, includes `methods.qmd` |
| `web` | HTML | Includes `methods.qmd`, adds `# References` block with `#refs` div |
| `site` | HTML | Rendered as a book part with subchapters, includes `methods.qmd` |
| `intro-essay` | HTML/PDF | Only uses `intro.qmd` and `references.qmd` |

## Content Rules

- Academic tone, British English throughout.
- Citations: `@citekey` format, all defined in `ref.bib` (repo root).
- R code chunks: `echo: false` by default, `freeze: false` override in methods files.
- Figures: `knitr::include_graphics()` with relative paths to `../../fig/`.
- The active `methods.qmd` init chunk loads `magrittr`; the unreferenced `methods-rug.qmd` does the same.
