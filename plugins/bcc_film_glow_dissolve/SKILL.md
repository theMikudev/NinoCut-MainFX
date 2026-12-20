---
name: mainfx-bcc-film-glow-dissolve
description: mainfx-bcc-film-glow-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Film Glow Dissolve

Use `com.themikudev.mainfx.bcc_film_glow_dissolve` for a clean-room BCC+ Film Glow Dissolve: a timed dissolve masked by an auto-animated film glow that peaks at the midpoint. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass passes/glow/grade).
- Film Glow Group: `view` Output | Glow | Threshold | Dissolve (Output), `glow_intensity` 0..400 (120), `glow_color` (#ffffff), `glow_radius` 1..200 px (20), `glow_radius_x`/`glow_radius_y` 0.1..4 (1), `glow_desaturation` 0..100 (0), `glow_threshold` 0..100 (50), `glow_from_alpha` Color | Alpha | Color and Alpha (Color), `glow_boost_alpha` 0..100 (0), `glow_under_source` 0..100 (0), `edge_handling` Transparent | Repeat | Reflect (Repeat), `rgb_independent` (false), `red_scale`/`green_scale`/`blue_scale` 0.25..4 (1) with `*_scale_x`/`*_scale_y` 0.1..4 (1), `glow_matte_type` Luma | Red | Green | Blue | Alpha (Luma).
- Extras Group: `threshold_color` (#000000), `glow_apply_mode` Screen | Add | Lighten | Overlay (Screen).
- Color Correct Group (weighted by the midpoint envelope, Output view only): `hue` -180..180, `saturation` 0..400 (100), `brightness` -100..100, `contrast` 0..400 (100), `gamma` 0.1..4 (1), `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400 (100).
- Animation Tuning Group: `ease_in`, `ease_mid`, `ease_out` 0..100 (0), `dissolve_duration` 0..100 (100).

## Presets
`film_mid`, `soft_halation`, `heavy_bloom`, `anamorphic_blue`, `rgb_split_glow`, `under_source_fade`, `glow_only`, `warm_film`, `full`.

## Notes
- Two passes (`fg_mix`, `fg_glow`) + shader; bounded 3x3 nearest glow taps (<= 27 pass reads/pixel). Constant bounded fuel, inside the host budget.
- Clean-room approximations: View four-way modes, 3x3 kernel with 4/2/1 weights, threshold softness 0.25, envelope scaling and numeric defaults/ranges are MainFX choices; OSC Enable, GPU Rendering and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_film_glow_dissolve --effect-preset anamorphic_blue --effect-params '{"completion":50}' --effect-input to=shot2.png`.
