# Pipeline — brief to shipped site
1 Persona + one action → 2 Concept/signature moment → 3 DESIGN.md (type/color/grid/motion tokens) → 4 Sections with real copy → 5 Components+states on headless primitives → 6 Motion verb applied → 7 RTL/a11y pass → 8 QC gates (mobile/desktop/console/contrast/Lighthouse) → 9 Ship + measure (comprehension, CTA conversion, bounce) → 10 Iterate one variable.
AI builders enter at step 4-5 with spec prompts (prompts/), never step 1-3 skipped.


## Gate 0 — Ripple + council (before building)
Any change touching shared components/tokens or 3+ files: run [ripple-design-council](skills/ripple-design-council/SKILL.md) — ripple report, placement decision, risk score. Risk ≥7 needs proposer/critic/decider council sign-off before code.

## Agent gates
Spec -> design council critique -> ripple report -> build -> spec-converge drift check.
