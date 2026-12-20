---
name: mainfx-bcc-rings-wipe
description: mainfx-bcc-rings-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Rings Wipe

Clean-room BCC Rings Wipe (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_rings_wipe`. Implicit `source` is the outgoing clip; required `--effect-input to=<image>` is the incoming/reveal clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` (swapped when `reverse_transition` is on) through early-outs.

## Parameters

- **Transition:** `completion` 0..100% (default 0); `animation` Percent Done|Auto; `reverse_transition` bool; `invert_wipe` bool; `center` [0.5,0.5]; `ring_count` 6 (1..24); `ring_offset` 0 (-100..100%); `softness` 15 (0..100%); `stretch` 1 (0.25..4); `stretch_angle` 0 (-360..360 deg).
- **The Gradient Group:** `gradient_on` bool; `gradient_amount` 45 (0..100%); `gradient_angle` 45 (-360..360 deg).
- **The Drop Shadow Group:** `drop_shadow_on` bool; `shadow_color` #000000; `shadow_strength` 70 (0..100%); `shadow_direction` 135 (-360..360 deg); `shadow_distance` 18 (0..300 px); `shadow_softness` 30 (0..100%).
- **The Animation Tuning Group:** `ease_in` 0; `ease_out` 0 (both 0..100%).

## Presets

Eight presets: `start`, `quarter_rings`, `half_soft`, `dense_rings`, `inward_half`, `gradient_half`, `shadowed_half`, `full`.

## Clean-room notes

- Official documentation lists 12 controls in 3 groups plus the working controls; no defaults, ranges or formulas are published. Defaults, bounds, the ring-band stagger, gradient coupling and shadow offset evaluation are clean-room approximations.
- The HUD-only `View Ease Curve` is omitted; shared Continuum host controls are omitted.
- Drop shadow is intended for opaque clips, matching the documented caveat.

## Fuel notes

Single pass, no buffers/loops. At most one nearest `to` tap; the ring mask is closed-form and the optional shadow re-evaluates that mask once (no extra image taps). Endpoints skip all work. Inside the host fuel budget (200M base + 1024 per source pixel).

See README.md for behavior details, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_rings_wipe --effect-preset half_soft --effect-params '{"completion":50}' --effect-input to=shot2.png`.
