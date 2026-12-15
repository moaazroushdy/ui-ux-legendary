# Agent design systems — essence (own words, attributed)

Studied 2026-12-15. Essence only; no text/code copied.

## ECC — affaan-m/ECC (MIT, formerly Everything Claude Code)
Huge bundle: ~71 agents, ~314 skills, hooks, rules, memory, security
scanner. Loop: plan→test→implement→review→verify→remember→improve.
Best ideas: specialist reviewer agents; skills load on use (body not in
context until invoked); install profiles not whole catalog (context tax);
one install method per harness (duplicates corrupt); official channels
only (re-uploads may carry malware); doctor/repair/uninstall lifecycle.
Warning taken: catalog size is a cost, not a feature.

## Superpowers — obra/superpowers (MIT)
Methodology as composable skills. Best ideas: brainstorm intent before
code, design shown in digestible chunks for sign-off; plan tasks of
2–5 minutes with exact paths + verification; fresh subagent per task
with two-pass review (spec compliance, then quality); strict
red-green-refactor; YAGNI/DRY; verification-before-completion gate;
1% rule — if a skill might apply, invoke it; design doc + plan committed
as artifacts. Weakness: ceremony cost on tiny changes — scale by risk.

## Spec Kit — github/spec-kit (MIT)
Spec-driven development. Best ideas: constitution once (testable
principles every phase is judged against); spec owns what/why, plan owns
how, tasks dependency-ordered per user story; clarify/checklist/analyze
as quality gates; converge loop — compare code vs spec, gaps become
tasks, repeat until converged; ambiguity as explicit named state.
Weakness: artifact overhead; use short path for small features.

## Ripple / impact analysis (practice literature + skills)
Vertical dependency tracing L0–L3 with confidence decay; horizontal
pattern-consistency check; blast radius vs symbol-filtered impact set;
weighted risk score; cascade analysis for second-order effects
(feedback loops, shared resources, service boundaries); four lenses
static/runtime/contract/historical. Trigger: shared module 5+
dependents, 3+ files, new pattern, AI-written change to core.

## Code design canon (YouTube/books essence)
Parnas: decompose by secrets likely to change, hide each behind a
module. Ousterhout: deep modules (small interface, much hidden work),
complexity is the enemy, strategic 10–20% design investment per change.
Martin: acyclic dependencies, depend toward stability, stable =
abstract; consumer defines the abstraction in its own vocabulary
(dependency inversion); construct concretes only at entry point.
Cohesion by reason-for-change; coupling minimum necessary, weakest type.

## Synthesis used here
skills/ripple-design-council: ripple report + proposer/critic/decider
council + constitution/spec/plan/tasks/converge + harness hygiene,
scaled by measured risk so small changes stay fast.
