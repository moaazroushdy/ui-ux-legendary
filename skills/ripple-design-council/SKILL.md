# Ripple Design Council — decide placement before code

Use before any non-trivial UI/code change, new component, token change, or
refactor. Goal: know the blast radius and the right home for code *before*
writing it, then let a multi-agent council propose, critique, and decide.

## 1. Ripple dependency analysis (vertical + horizontal)

**Scope first.** Name the one change, target files, and depth limit.
One change per analysis; bundled changes hide their ripples.

**Vertical (dependency chain).** Trace imports/exports and consumers:
- L0 changed file → L1 direct dependents (high confidence) →
  L2 transitive (medium) → L3+ (low, sample don't enumerate).
- Classify each touch: breaking (removed/renamed export, changed prop/type,
  changed token value, changed API/event name) vs additive vs internal.
- Include non-code consumers: tests, stories, templates, docs, config,
  string references (routes, event names, CSS classes), snapshots.
- Blast radius = everything reachable; impact set = only files referencing
  the changed symbols. Report both; review the impact set, respect the radius.

**Horizontal (pattern consistency).** Check naming, file structure,
component/API patterns, token usage, state patterns. A change that invents
a second way to do an existing thing is a design defect even if it works.

**Four lenses, always:** static (imports/call graph/grep strings),
runtime (real traffic/analytics), contract (who depends on the promise,
not the code), historical (what broke here before, git blame/incidents).

**Risk score 1–10:** scope 30% + breaking 25% + pattern deviation 20% +
coverage gap 15% + irreversibility 10%. ≥7 = council mandatory + staged
rollout; ≥9 = split the change first.

**Placement rule.** Code lives with what changes together (cohesion by
reason-for-change, not by file kind). Depend toward stability: volatile
screens depend on stable tokens/primitives, never the reverse. No cycles.
Deep modules: small interface, much hidden work; shallow wrappers that
only rename props get merged or deleted.

## 2. Multi-agent design council

Three roles, separate agents/contexts so critique is real:
1. **Proposer** — 2–3 options with placement map (which files, which layer),
   ripple report per option, recommendation.
2. **Critic** — attacks each option: hidden coupling, second-pattern
   invention, shallow abstraction, token leakage, RTL/a11y breakage,
   what breaks at 10x usage. Must name a concrete failure, not taste.
3. **Decider** — scores options (ripple risk, pattern fit, reversibility,
   user impact), picks one, writes the decision + rejected options + why
   (ADR-lite), and the verification checklist.

Rules: proposer never grades own work; critic sees the ripple report, not
the proposer's enthusiasm; decider may send back once for a missing lens.
Small change (risk ≤3, one file, no contract) skips council, ripple only.

## 3. Spec discipline (constitution → spec → plan → tasks → converge)

- **Constitution once:** project principles as testable rules (tokens only,
  RTL gate, state completeness), amended rarely.
- **Spec = what/why,** no implementation; ambiguity is named, never
  silently resolved by the builder.
- **Plan = how:** placement, contracts, ripple report attached.
- **Tasks:** dependency-ordered, exact file paths, verification per task.
- **Converge:** compare built vs spec; gaps become tasks; repeat until none.
- Brainstorm before code: intent questions first, design in digestible
  chunks, sign-off before building. TDD red→green for logic; visual states
  verified by screenshot, not assertion.

## 4. Harness hygiene (skills at scale)

- Install profiles, not catalogs: every loaded skill taxes context.
  One install method per harness; duplicates corrupt behavior.
- Loop: plan → test → implement → review → verify → remember → improve.
- Specialist agents (planner, architect, reviewer, security) beat one
  generalist for review; fresh context per task, two-pass review
  (spec compliance, then quality).
- Verification before completion: evidence (test output, screenshot,
  console=0), never "should work".

## Output template

```
Change: …  Risk: N/10 (scope/breaking/pattern/coverage/reversibility)
Blast radius: …  Impact set: file — why touched — breaking?
Horizontal deviations: …
Placement decision: …  Rejected: … because …
Verification: tests/states/screens to check
```

Sources studied in own words: obra/superpowers (MIT), github/spec-kit
(MIT), affaan-m/ECC (MIT), Parnas information hiding, Ousterhout deep
modules, Martin package principles. See research/AGENT-DESIGN-SYSTEMS.md.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill-Climb Contract

Core mechanics: [skills/bounded-hill-climbing/SKILL.md](../bounded-hill-climbing/SKILL.md). Apply them to **Ripple Design Council — decide placement before code** — Ripple Design Council — decide placement before code
- **Candidates:** generate diverse design candidates differing by concept, hierarchy, layout, type/colour, density, component states, and motion; screen cheaply before expensive production/judging.
- **Objective (frozen before scoring):** task comprehension 25, hierarchy 20, usability 20, trust/action 15, aesthetics/signature 10, RTL/accessibility 10.
- **Hard gates:** console clean; no overflow; contrast/focus/targets pass; all states designed; Arabic/RTL intact.
- **Evidence:** same-content mobile/desktop screenshots, task flow, deterministic checks, blind pairwise finalists; proposer and judge stay separate where feasible, with blind randomised pairwise finalists for subjective choices.
- **Budget:** micro = 3 candidates, beam 2, 1 refinement + 1 final round; standard = 5–8 screened to beam 3, max 2 refinement rounds here + max 3 final-whole rounds; deep only by explicit owner order with a written cap.
- **Refinement:** keep a diverse beam/Pareto set, change one lever at a time (declare coupled surfaces), accept only improvement above evaluator noise with no hard-gate/guardrail regression, and revert losers.
- **Stop:** target reached, 2 no-keep rounds, marginal gain inside noise/below threshold, evaluator disagreement dominates, or time/cost/render cap reached; one bounded bold jump only if budget remains.
- **Final whole:** verify the whole flow in the real browser/device sizes, including empty/error/loading states; then run the repo final-whole climb before ship/publish.
- **Ledger:** record candidate, lever, evidence, score, gates, cost, keep/revert/beam decision, and next hypothesis in the repo hill-climb ledger.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: truthful progress/task checklist; never fake incompleteness.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output here MUST pass the hook gate
(`skills/hook-taxonomy-mandatory/SKILL.md`, 36 hook types:
anticipation, fake-out, danger, curiosity gap, incomplete list,
process-first, before/after, impossible number, villain, confession,
wrong-answer, countdown, comparison, shock, question, pattern
interrupt, audio/text hooks, and more). No script/render without
declared hook: types, source scene, Frame 0, 0-4 word text, first
line, first sound, open question, stakes, partial/full payoff times.
STORY LAW: open at the MOST EXCITING scene (cold open / in medias
res), withhold its outcome, then rewind/continue and return to that
scene for payoff; never setup/greeting/logo/title/definition first.
Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES -> beam 3
-> blind pairwise; partial payoff ~25%, re-hook 40-60%, full payoff +
callback. Adaptation here: first screen = hook: topic+stakes+question visible, no splash/logo first. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.
Evidence: Sam Foundation reel anticipation/fake-out/danger (creator
claim, lead-magnet engagement, not proof); no hook guarantees virality.
