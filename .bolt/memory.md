# Project memory

## Product intent & audience

- Static landing page for a "Virtual Maths Lab" associated with THE TRUST SCHOOL, offering 10 interactive math labs/simulations across 4 sections (topics include fractions).
- Audience appears to be students and teachers; discoverability of specific labs is a key use case.

## Brand personality & voice

- "Paper and brass" aesthetic: warm, crafted, school-like feel; detailed and deliberate rather than flashy.
- Labeling inconsistency noted: tab title uses "Virtual THE TRUST SCHOOL Maths Lab" while page content says "Virtual Maths Lab" — needs one canonical name.

## Visual design & UX direction

- Semantic, accessible markup is a project priority: real links, `rel="noopener"` on external tabs, visible focus rings, reduced-motion support, responsive grid.
- Distinctive card treatment: dog-eared corners, hover lift, monospace eyebrow labels.
- Known glitch: eyebrow line renders stray "·" before "Interactive Mathematics".
- Preferred patterns: search box or topic filter at top of lab grid; hand-tuned static cards currently, but generated-from-data cards preferred for maintainability.

## Decisions, constraints & rationale

- Pure static page (no framework, no backend, no database) — no auth requirements identified so far.
- Lab counts ("3 labs", "10 simulations") are hard-coded in multiple places; refactoring cards to be generated from a single list is the chosen maintainability direction if user accepts.
- Optional future ideas surfaced but not committed: "Popular / Recently opened" row, click tracking (would require backend addition).

## Open questions & assumptions

- Which improvements (1–4 quick wins vs. 5 restructure) will the user approve?
- Canonical product/brand name not yet decided.
- Whether analytics/click tracking is wanted at all; if so, a backend/data layer would be a new constraint.