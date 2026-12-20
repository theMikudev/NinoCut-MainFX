---
name: mainfx-bcc-rectangular-wipe
description: mainfx-bcc-rectangular-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Rectangular Wipe

Clean-room BCC+ Rectangular Wipe (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_rectangular_wipe`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact progress 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Transition:** `completion` 0 (0..100); `animation` Percent Done (Percent Done|Auto).
- **Wipe:** `invert_wipe` false; `center` [0.5,0.5]; `rotation` 0 (-180..180); `aspect` 100 (25..400); `scale_aspect_to_image` true; `roundness` 0 (0..100); `scale_override` 100 (10..300); `softness` 6 (0..100).
- **Borders Group:** `enable_all` true; `animate_thickness` true; `join` Miter (Miter|Bevel|Round).
- **Border 1:** `b1_enabled` true; `b1_thickness` 20 (0..200); `b1_softness` 2 (0..100); `b1_offset` 0 (-200..200); `b1_opacity` 100 (0..100); `b1_clip_edge` Off (Off|Inside|Outside); `b1_color` #ffffff.
- **Border 2:** `b2_enabled` false; `b2_thickness` 10 (0..200); `b2_softness` 3 (0..100); `b2_offset` 24 (-200..200); `b2_opacity` 80 (0..100); `b2_clip_edge` Inside (Off|Inside|Outside); `b2_color` #101418.
- **Border 3:** `b3_enabled` false; `b3_thickness` 6 (0..200); `b3_softness` 4 (0..100); `b3_offset` -24 (-200..200); `b3_opacity` 100 (0..100); `b3_clip_edge` Outside (Off|Inside|Outside); `b3_color` #ffc24a.
- **Color Correct:** `hue` 0 (-180..180); `saturation` 100 (0..400); `brightness` 0 (-100..100); `contrast` 100 (0..400); `gamma` 1 (0.1..4); `temperature` 0 (-100..100); `cyan_magenta` 0 (-100..100); `red` 100 (0..400); `green` 100 (0..400); `blue` 100 (0..400).
- **Animation Tuning Group:** `ease_in` 0 (0..100); `ease_mid` 0 (0..100); `ease_out` 0 (0..100).

## Presets

7 presets: `start`, `half_miter`, `triple_bevel`, `round_gold`, `soft_square`, `invert_dark`, `full`.

## Clean-room notes

- Documentation lists 30 main controls across 4 groups plus working controls without defaults, ranges, formulas or presets; defaults, bounds and the exact rotated rounded-box/joins SDF equations are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering), the host Layer to Reveal popup and Continuum shared host controls are omitted; the reveal layer is always the required `to` input.
- The Invert Wipe help text in the public docs mentions both edge-to-centre and centre-to-edge directions; this implementation uses the consistent convention: default = centre-to-edge reveal, Invert Wipe = edge-to-centre reveal.
- Bevel and Round border joins are computed on each border's own thickness (chamfer/radius derived from thickness and current shape size), so all three borders follow the selected Join with their own geometry.
- Each border group has its own Border N Enable bool in addition to the master Enable All switch.
- Auto animation uses NinoCut sequence length (duration x fps).

## Fuel notes

Single pass, no buffers/passes/loops. Active pixels take 5 nearest channel taps (source + `to`) and closed-form rounded-box/join SDF masks; endpoint early-outs skip all work. Well inside 200M base + 1024 per source pixel.

See README.md for behavior details, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_rectangular_wipe --effect-preset half_miter --effect-params '{"completion":50}' --effect-input to=shot2.png`.
