# Pipeline — brief to shipped site
1 Persona + one action → 2 Concept/signature moment → 3 DESIGN.md (type/color/grid/motion tokens) → 4 Sections with real copy → 5 Components+states on headless primitives → 6 Motion verb applied → 7 RTL/a11y pass → 8 QC gates (mobile/desktop/console/contrast/Lighthouse) → 9 Ship + measure (comprehension, CTA conversion, bounce) → 10 Iterate one variable.
AI builders enter at step 4-5 with spec prompts (prompts/), never step 1-3 skipped.


## Gate 0 — Ripple + council (before building)
Any change touching shared components/tokens or 3+ files: run [ripple-design-council](skills/ripple-design-council/SKILL.md) — ripple report, placement decision, risk score. Risk ≥7 needs proposer/critic/decider council sign-off before code.

## Agent gates
Spec -> design council critique -> ripple report -> build -> spec-converge drift check.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** ui
- **Stage map:** concept/direction → information architecture → layout → type/colour → components/states → motion/transition → RTL/accessibility → final whole
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.
