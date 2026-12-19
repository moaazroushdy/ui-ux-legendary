# Master prompt (v0 / Lovable / Bolt / Framer / Cursor)
Build [site] for [audience] whose one action is [CTA].
Stack/frame: [React+Tailwind+shadcn / single HTML], [scrolling page / app].
Visual system (values): fonts [display, weights] + [text]; palette ground #[ ], ink #[ ], accent #[ ] (<5% viewport); radius [ ]px; spacing 4px scale; section padding 96-128px.
Sections in order, each one job, with this real copy: [paste headlines/CTAs].
Signature moment: [mechanic + trigger + duration ms + easing]. Motion: micro <300ms, transitions 300-700ms, stagger 40-80ms, reduced-motion respected.
Mobile <768px: [stacking, headline size, what hides]. Accessibility: AA contrast, 44px targets, focus visible, keyboard complete. Arabic RTL if applicable: dir=rtl, word-only splitting.
Avoid: [default template look, purple-blue gradient, lorem, stock handshake, >1 signature effect].
Build section by section; after each, stop for review. When fixing, change only [X], keep [Y] untouched.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../skills/bounded-hill-climbing/SKILL.md). Apply them to **Master prompt v0 / Lovable / Bolt / Framer / Cursor** — Master prompt v0 / Lovable / Bolt / Framer / Cursor Build site for audience whose one action is CTA. Stack/frame: React+Tailwind+shadcn / single HTML, scrolling page / app. Visual system values: fonts display, weights +
- **Candidates:** generate diverse design candidates differing by concept, hierarchy, layout, type/colour, density, component states, and motion; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** task comprehension 25, hierarchy 20, usability 20, trust/action 15, aesthetics/signature 10, RTL/accessibility 10.
- **Hard gates:** console clean; no overflow; contrast/focus/targets pass; all states designed; Arabic/RTL intact.
- **Evidence:** same-content mobile/desktop screenshots, task flow, deterministic checks, blind pairwise finalists; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the whole flow in the real browser/device sizes, including empty/error/loading states; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.
