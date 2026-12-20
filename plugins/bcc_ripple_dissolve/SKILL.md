---
name: mainfx-bcc-ripple-dissolve
description: mainfx-bcc-ripple-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Ripple Dissolve

Clean-room BCC Ripple Dissolve (BCC Transitions) transition. Plugin id: `com.themikudev.mainfx.bcc_ripple_dissolve`. Implicit `source` is outgoing; required `--effect-input to=<image>` is incoming/reveal. Output is `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Parameters

- **Transition:** `completion` 0..100% (default 0); `animation` Percent Done|Auto; `radius_peak` 100 (1..300%); `center` [0.5,0.5]; `height` 35 (0..300%); `perpendicular_height` 0 (0..300%); `wave_width` 30 (1..200%); `width_pct_increase` 25 (0..300%); `speed` 50 (-300..300%); `speed_decel` 35 (0..100%); `phase` 0 (-360..360 deg); `inside_radius` 0 (0..100%); `falloff` 55 (0..100%).
- **Light Parameter Group:** `light_level` 70 (0..400%); `light_color` #fff4d6; `light_width` 35 (0..100%); `light_focus` 55 (0..100%); `light_angle` 45 (-360..360 deg); `light_elevation` 70 (0..200%); `apply_mode` Screen (Add|Screen|Multiply|Overlay|Soft Light|Hard Light); `pin_width` 20 (0..100%).
- **Color Group:** `brightness_peak` 108; `contrast_peak` 108 (0..200%).
- **Extras Group:** `apply_ripple_to` Dissolve (Dissolve|Source Layer|Reveal Layer|Source and Reveal|Off); `a_height_scale`/`b_height_scale` 100 (0..300%); `a_width_scale`/`b_width_scale` 100 (10..300%); `a_speed_scale`/`b_speed_scale` 100 (0..300%).
- **The Animation Tuning Group:** `ease_in` 0; `ease_out` 0; `dissolve_duration` 100.

## Presets

Eight presets: `start`, `quarter_pond`, `half_pool`, `source_waves`, `reveal_waves`, `twin_ripples`, `no_distortion`, `full`.

## Clean-room notes

- 26 documented controls/notes in 4 groups plus working controls; no published defaults, ranges, formulas or presets. Defaults, bounds and the analytic wave/crest-light model are clean-room approximations.
- `View Ease Curve` (HUD-only) and Continuum shared host controls are omitted.
- A/B scale controls apply only in modes that warp the corresponding layer separately (Source, Reveal, Source and Reveal); plain Dissolve warps both clips with the master wave.
- Apply Mode covers six representative blend modes.

## Fuel notes

Single pass, no buffers/passes/loops. Each active pixel takes one branch with exactly 8 nearest channel taps (source and `to`); all analytic math is closed-form. Endpoints skip all work. Well inside 200M base + 1024 per source pixel.

See README.md for behavior details, parameter table, approximation list and build commands. Example: `--effect-plugin com.themikudev.mainfx.bcc_ripple_dissolve --effect-preset twin_ripples --effect-params '{"completion":50}' --effect-input to=shot2.png`.
