---
name: high-fidelity-ui-replication
description: Use when you need high-fidelity recreation of a reference UI, chart, animation, or interaction from screenshots, videos, or live products. Produces a replication spec, motion/state breakdown, implementation plan, and artifact-based acceptance process focused on timing, easing, spacing, responsive behavior, and interaction details.
license: MIT
---

# High-Fidelity UI Replication

Use this skill when “close enough” is not enough and the target is a near-match to a reference surface.

## What This Skill Optimizes For

- animation and motion parity, not just static layout
- reproducible breakdown of interaction states
- artifact-based acceptance instead of subjective “looks similar” claims
- implementation guidance that separates layout, state, and motion work

## Required Inputs

Before implementation, lock as many of these as possible:

- reference surface: URL, video, screenshots, or all three
- exact target area: page section, modal, chart, hover card, sheet, etc.
- viewport(s): desktop/mobile widths
- theme: light/dark if relevant
- critical states: idle, hover, pressed, loading, empty, error, success
- fidelity bar: acceptable deltas for spacing, timing, and interaction feel

If the ask is specifically about animation, do **not** treat a single screenshot as sufficient evidence. Use video/live capture or multi-frame capture.

## Core Workflow

### 1. Freeze the target

Write down the exact surface to replicate and the acceptance states.

Minimum capture set:
- idle screenshot
- one interaction recording or multi-frame capture
- mobile and desktop if both matter
- the exact text/data state shown in the reference

### 2. Build a replication spec

Split the reference into 4 layers:

1. **Static surface**
   - layout, spacing, radius, shadows, borders, typography, colors
2. **State machine**
   - idle, hover, active, loading, error, empty, expanded, collapsed
3. **Motion timeline**
   - duration, easing, delay, transform, opacity, stagger, clipping, interpolation
4. **Data coupling**
   - what user/system event triggers each visual transition

When helpful, express motion like this:

```text
Element: tooltip
Trigger: hover datapoint
Enter: 140ms, ease-out, opacity 0→1, translateY 6px→0
Exit: 100ms, ease-in, opacity 1→0
```

### 3. Implement in passes

Do not jump straight into “perfect animation.” Use this order:

1. static parity
2. state parity
3. motion parity
4. responsive parity
5. polish/perf cleanup

This prevents motion work from hiding simpler layout/state mismatches.

### 4. Validate with artifacts

A high-fidelity claim should usually include:

- side-by-side screenshots for key states
- one recording/GIF for the critical interaction
- frame checkpoints for animation-heavy transitions
- notes on remaining deltas, if any

If exact parity is not achieved, describe the remaining gap precisely:
- spacing delta
- timing delta
- easing mismatch
- data/interaction mismatch
- mobile-only difference

## Output Contract

When using this skill, prefer returning work in this order:

1. **Target summary** — what surface is being replicated
2. **Replication spec** — static/state/motion/data layers
3. **Execution plan** — the smallest implementation steps
4. **Acceptance pack** — screenshots, recording, frame checks, known gaps

## Practical Rules

- Separate “visual match” from “behavior match.” Both matter.
- For charts, capture hover, range switch, loading, and empty/error behavior.
- For overlays/sheets, validate open and close motion separately.
- For micro-interactions, timing/easing usually matter more than raw pixel detail.
- Do not call something “high fidelity” if you only matched the idle frame.

## Extra References

Read these only when needed:
- `references/replication-spec-template.md` — reusable spec template
- `references/acceptance-checklist.md` — artifact checklist for signoff
- `examples/chart-motion.md` — example for chart/tooltip/range-switch work
