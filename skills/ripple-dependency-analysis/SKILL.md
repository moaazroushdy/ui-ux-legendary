# ripple-dependency-analysis

Before designing/coding a screen or component, map what it touches.

Trace: routes, shared components, design tokens, state stores, API contracts, analytics events, RTL/a11y impact, bundle/perf ripple. Placement by ownership: feature folder owns its components; shared only after second real use. Blast radius score in the PR/spec before code.

## Verification
- Ripple + council recorded for high blast-radius changes.
- Spec-converge drift check before shipping.
