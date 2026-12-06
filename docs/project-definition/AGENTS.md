# Project Definition Agent Guide

This directory contains 5 project definition chapters. Each chapter follows the same include pattern.

## Include Pattern

Every chapter uses a wrapper/partial structure:

**Wrapper** (`chapter-XX.qmd`):
```qmd
# Chapter Title

{{< include _chapter-XX.qmd >}}

:::: {.content-visible when-profile="web"}
# References
::: {#refs}
:::
::::
```

**Partial** (`_chapter-XX.qmd`): Body content only. No YAML frontmatter, no title.

Do not add frontmatter or a heading to `_chapter-*.qmd` partials.

## Chapter Map

| Chapter | Title | Topic |
|---------|-------|-------|
| 01 | Scoping review of psychological resilience | Resilience as moderator between stress and mental disorders |
| 02 | Concurrent psychopharmaca analysis (IADB) | Drug-prescription network analysis for polypharmacy |
| 03 | Trend in psychopharmaca uses | Monotherapy to polypharmacy switching patterns |
| 04 | Resilience via residual approach (Lifelines) | Measuring resilience as residual of LDI and MINI |
| 05 | Agent-based model of psychological resilience | Cost-effectiveness of mental health promotion programmes |

## Profile Visibility

- **web:** All chapters visible in sidebar under their respective sections.
- **rug:** Rendered via `docs/project-definition/project-definition.qmd` aggregation.
- **proposal, site, intro-essay:** Not directly included.

## Partials with Sub-Partials

Chapter 05 (`_chapter-05.qmd`) is a substantial document. Check its content before editing. Other chapters are shorter and self-contained within their partial.
