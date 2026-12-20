---
name: mainfx-bcc-rack-focus-dissolve
description: mainfx-bcc-rack-focus-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Rack Focus Dissolve

Clean-room BCC+ Rack Focus Dissolve (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_rack_focus_dissolve`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact progress 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Transition:** `completion` 0 (0..100); `animation` Percent Done (Percent Done|Auto).
- **Rack Focus Group:** `blur_x` 24 (0..100); `blur_y` 24 (0..100); `blur_gang` true.
- **Aperature Group:** `bokeh_blend` Screen (Add|Screen); `bokeh_brightness` 140 (0..400); `bokeh_facets` 6 (3..12); `bokeh_curvature` 80 (0..100); `bokeh_angle` 0 (-180..180); `bokeh_color` #ffffff; `bokeh_blur` 25 (0..100).
- **Matte Group:** `matte_position` 78 (0..100); `matte_range` 35 (0..100).
- **Color Correct:** `hue` 0 (-180..180); `saturation` 100 (0..400); `brightness` 0 (-100..100); `contrast` 100 (0..400); `gamma` 1 (0.1..4); `temperature` 0 (-100..100); `cyan_magenta` 0 (-100..100); `red` 100 (0..400); `green` 100 (0..400); `blue` 100 (0..400).
- **Animation Tuning Group:** `ease_in` 0 (0..100); `ease_mid` 35 (0..100); `ease_out` 0 (0..100).

## Presets

7 presets: `start`, `half_rack`, `anamorphic_bokeh`, `soft_defocus`, `warm_grade`, `cool_cinema`, `full`.

## Clean-room notes

- Documentation lists 28 controls in 5 groups without defaults, ranges, formulas or presets; defaults, bounds, tap weights and the bell/defocus model are clean-room choices.
- HUD/host-only controls (OSC Enable, View Ease Curve, GPU Rendering) and Continuum shared host controls (Mix with Original, Preserve Alpha, Mocha, Compare Mode) are omitted.
- The defocus is a bounded 9-tap aperture gather per clip (nearest sampling) rather than a true lens simulation; alpha is dissolved but not blurred, so transparent edges do not bleed.
- Matte Position maps to a luminance window midpoint that shifts from shadows (0) to highlights (100); Range widens the window symmetrically around the mapped midpoint.
- Auto animation uses NinoCut sequence length (duration x fps).

## Fuel notes

Single pass, no buffers/passes. Active pixels take 18 nearest taps total (centre + 8-tap ring for source and for `to`); endpoint early-outs skip all work. Closed-form grade/bokeh math; well inside 200M base + 1024 per source pixel.

See README.md for behavior details, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_rack_focus_dissolve --effect-preset half_rack --effect-params '{"completion":50}' --effect-input to=shot2.png`.
