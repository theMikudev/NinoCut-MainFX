---
name: mainfx-bcc-radial-wipe
description: mainfx-bcc-radial-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Radial Wipe

Clean-room BCC+ Radial Wipe (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_radial_wipe`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact progress 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Transition:** `completion` 0 (0..100); `animation` Percent Done (Percent Done|Auto).
- **Wipe:** `invert_wipe` false; `center` [0.5,0.5]; `rotation` 0 (-180..180); `aspect` 100 (25..400); `softness` 8 (0..100).
- **Borders Group:** `enable_all` true; `animate_thickness` false.
- **Border 1:** `b1_enabled` true; `b1_thickness` 24 (0..200); `b1_softness` 2 (0..100); `b1_offset` 0 (-200..200); `b1_opacity` 100 (0..100); `b1_clip_edge` Off (Off|Inside|Outside); `b1_color` #ffffff.
- **Border 2:** `b2_enabled` false; `b2_thickness` 10 (0..200); `b2_softness` 3 (0..100); `b2_offset` 26 (-200..200); `b2_opacity` 70 (0..100); `b2_clip_edge` Inside (Off|Inside|Outside); `b2_color` #101418.
- **Border 3:** `b3_enabled` false; `b3_thickness` 6 (0..200); `b3_softness` 4 (0..100); `b3_offset` -26 (-200..200); `b3_opacity` 100 (0..100); `b3_clip_edge` Outside (Off|Inside|Outside); `b3_color` #ffc24a.
- **Color Correct:** `hue` 0 (-180..180); `saturation` 100 (0..400); `brightness` 0 (-100..100); `contrast` 100 (0..400); `gamma` 1 (0.1..4); `temperature` 0 (-100..100); `cyan_magenta` 0 (-100..100); `red` 100 (0..400); `green` 100 (0..400); `blue` 100 (0..400).
- **Animation Tuning Group:** `ease_in` 0 (0..100); `ease_mid` 0 (0..100); `ease_out` 0 (0..100).

## Presets

7 presets: `start`, `half_circle`, `triple_frame`, `oval_spin`, `invert_gold`, `cool_grade`, `full`.

## Clean-room notes

- Documentation lists 26 main controls across 4 groups plus working controls without defaults, ranges, formulas or presets; defaults, bounds and the exact radial/aspect/border equations are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls are omitted; the reveal layer is always the required `to` input.
- Border distance is measured radially as `(rho - edge) * rmax`, an approximate pixel distance that stretches slightly along diagonals for non-circular Aspect values.
- Each border group has its own Border N Enable bool in addition to the master Enable All switch; spacing between borders is controlled by per-border Offset, Thickness and Softness.
- Auto animation uses NinoCut sequence length (duration x fps).

## Fuel notes

Single pass, no buffers/passes/loops. Active pixels take 5 nearest channel taps (source + `to`) and closed-form wipe/border masks; endpoint early-outs skip all work. Well inside 200M base + 1024 per source pixel.

See README.md for behavior details, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_radial_wipe --effect-preset half_circle --effect-params '{"completion":50}' --effect-input to=shot2.png`.
