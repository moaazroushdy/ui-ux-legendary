# UI/UX Legendary — Values, Not Adjectives

![Hero](assets/hero.png)

**Your AI site looks like everyone else's because the prompt had adjectives, not values.**
This repo distills the **top 10 GitHub UI/UX repos** (stars/licenses verified 2026-12-15) and the **top 10 prompt/template sites** into **11 skills**, a pipeline, spec prompts, and QC gates — with Arabic RTL as a first-class gate.

![Skill map](assets/skill-map.png)

## Before / After
| Before (template-look) | After (this system) |
|---|---|
| "make it modern and clean" | Hex + font names + spacing scale + motion timing |
| 6 effects competing | One signature moment, rest quiet |
| Happy-state screenshots | Every state: loading/empty/error/success |
| RTL added at the end | RTL + accessibility as gates from brief |

## The 11 skills
1. [design-direction](skills/design-direction/SKILL.md) — concept, persona, signature moment
2. [typography-system](skills/typography-system/SKILL.md) — fluid scale, Arabic pairing
3. [color-and-tokens](skills/color-and-tokens/SKILL.md) — role palette, contrast floors
4. [layout-grid-spacing](skills/layout-grid-spacing/SKILL.md) — grid, rhythm, density
5. [components-and-states](skills/components-and-states/SKILL.md) — copy-and-own, headless a11y
6. [motion-and-interaction](skills/motion-and-interaction/SKILL.md) — one motion verb, springs
7. [ux-flows-and-forms](skills/ux-flows-and-forms/SKILL.md) — one action per screen
8. [accessibility-and-rtl](skills/accessibility-and-rtl/SKILL.md) — WCAG AA + Arabic RTL
9. [ai-prompt-to-site](skills/ai-prompt-to-site/SKILL.md) — spec prompts for v0/Lovable/Bolt/Framer
10. [design-qc-gates](skills/design-qc-gates/SKILL.md) — mobile/desktop/console/contrast gates
11. [ripple-design-council](skills/ripple-design-council/SKILL.md) — ripple dependency/blast-radius analysis + proposer/critic/decider council before code

## Research (essence, own words, attributed)
- [Top 10 GitHub repos](research/TOP10-GITHUB-REPOS.md) — shadcn/ui 130k★, Ant Design 100k★, MUI 99k★, Tailwind 99k★, Storybook 91k★, Penpot 63k★, Motion 36k★, Lucide 26k★, Magic UI 24k★, Radix 19k★
- [Top 10 prompt/template sites](research/TOP10-PROMPT-TEMPLATE-SITES.md) — v0, Lovable, Bolt, Framer, Webflow, 21st.dev, Magic UI, Aceternity, Figma Kits, MotionSites
- [Agent design systems](research/AGENT-DESIGN-SYSTEMS.md) — ECC, Superpowers, Spec Kit, ripple analysis essence
- [Design systems essence](research/DESIGN-SYSTEMS-ESSENCE.md) · [Award-level essence](research/AWWWARDS-ESSENCE.md)

## Quickstart (60 seconds)
1. Copy [prompts/MASTER-PROMPT.md](prompts/MASTER-PROMPT.md), fill values not adjectives.
2. Fill [templates/DESIGN.md](templates/DESIGN.md) before building.
3. Build section by section; run [PIPELINE.md](PIPELINE.md) QC gates before shipping.
4. See [examples/demo.html](examples/demo.html) for the system applied.

## Honest limits
No design system guarantees awards or conversion. Stars/prices change — re-verify. Unlicensed sources were studied for essence only, never copied. Marketing plan: [marketing/LAUNCH.md](marketing/LAUNCH.md) (built with the ads-legendary system, no fake proof).

MIT — star it if it saves you one redesign ⭐

## Agent system layer (ECC / Superpowers / Spec Kit essence)
- [design-decision-council](skills/design-decision-council/SKILL.md) — multi-agent propose/analyze/critique
- [ripple-dependency-analysis](skills/ripple-dependency-analysis/SKILL.md) — blast radius before code
- [spec-driven-design](skills/spec-driven-design/SKILL.md) — constitution to converge
- [Agent systems essence](research/AGENT-SYSTEMS-ESSENCE.md)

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
