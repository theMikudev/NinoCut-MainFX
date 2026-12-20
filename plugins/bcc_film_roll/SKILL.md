---
name: mainfx-bcc-film-roll
description: mainfx-bcc-film-roll usage notes for the NinoCut MainFX suite.
---

# BCC+ Film Roll

Use `com.themikudev.mainfx.bcc_film_roll` for a clean-room BCC+ Film Roll: an auto-animated grungy, damaged, glowing film-roll transition with gate weave, flicker, vignette and grain. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass passes/grunge/glow/grade).
- Film Grunge Group: `randomize` 0..100 (0). Dirt: `dirt_opacity` (35), `dirt_amount` (35), `dirt_size` 0.5..20 (4), `dirt_type` Positive (Black) | Negative (White). Hair: `hair_opacity` (25), `hair_amount` (25), `hair_size` (4), `hair_type`. Scratches: `scratches_opacity` (40), `scratches_amount` (30), `scratches_width` 0.5..20 (2), `scratches_length` (60), `scratches_variance` (40), `scratches_roughness` (30), `scratches_type` Negative (White) default. Stains: `stains_opacity` (25), `stains_amount` (30), `stains_size` (6), `stains_type`. Splotches: `splotches_opacity` (20), `splotches_amount` (25), `splotches_size` (5), `splotches_type`.
- Gate Weave Group: `weave_x` 0..100 (12; 100 = 2% width), `weave_y` (8), `weave_gang` (false), `weave_speed` 0.1..10 (1), `weave_autoscale` (true), `weave_edge_mode` Transparent | Repeat | Reflect (Repeat).
- Flicker Group: `flicker_amount` 0..100 (0), `flicker_speed` 0.1..20 (1).
- Vignette Group: `vignette_opacity` 0..100 (35), `vignette_color` (#000000), `vignette_position` vec2 ([0.5,0.5]), `vignette_roundness` 0..100 (50), `vignette_size` 0..200 (85), `aspect_ratio` -100..100 (0), `vignette_rotation` -180..180 (0), `vignette_distortion` (0), `distortion_size` (50), `vignette_randomize` (0), `vignette_softness` (50).
- Grain Group: `grain_enable` (true), `grain_monochrome` (true), `grain_size` 1..20 px (2), `red_amount`/`green_amount`/`blue_amount` 0..100 (35), `grain_softness` 0..100 (50), `response_position` (50), `response_range` (60), `response_minimum` (20).
- Film Glow Group: `pre_post` Pre Film Grunge | Post Film Grunge (Post), `view` Output | Glow | Threshold | Source, `glow_intensity` 0..400 (110), `glow_color` (#ffffff), `glow_radius` 1..200 px (24), `glow_radius_x`/`glow_radius_y` 0.1..4 (1), `glow_desaturation` 0..100 (0), `glow_threshold` 0..100 (55), `glow_from_alpha` Color | Alpha | Color and Alpha (Color), `glow_boost_alpha` (0), `glow_under_source` (0), `glow_edge_handling` Transparent | Repeat | Reflect (Repeat), `rgb_independent` (false), `red_scale`/`green_scale`/`blue_scale` 0.25..4 (1).
- Secondary Glow Group: `link_secondary` (false), `secondary_intensity` 0..400 (60), `secondary_color` (#ffffff), `secondary_radius` 1..400 px (48), `secondary_radius_x`/`secondary_radius_y` 0.1..4 (1), `secondary_desaturation` (30), `secondary_threshold` (50), `secondary_under_source` (0).
- Extras Group: `threshold_color` (#000000), `glow_apply_mode` Screen | Add | Lighten | Overlay (Screen).
- Blur Group: `blur_quality` Box | Pyramid | Pyramid Smoother | Gaussian (Pyramid), `blur` 0..100 (0), `blur_edge_mode` Transparent | Repeat | Reflect (Repeat), `perpendicular_blur` 0..100 (100).
- Color Correct Group (envelope-weighted): `hue` -180..180, `saturation` 0..400 (100), `brightness` -100..100 (0), `contrast` 0..400 (100), `gamma` 0.1..4 (1), `temperature` -100..100 (0), `cyan_magenta` -100..100 (0), `red`/`green`/`blue` 0..400 (100).
- Animation Tuning Group: `ease_in`, `ease_mid`, `ease_out` 0..100 (0), `dissolve_duration` 0..100 (100).

## Presets
`classic_roll`, `heavy_grunge`, `pristine_weave`, `weave_max`, `pre_glow_warm`, `post_glow_rgb`, `vignette_flicker`, `silent_grain`, `grade_only`, `full`.

## Notes
- Four passes (`fr_mix`, `fr_blur`, `fr_glow`, `fr_glow2`) + shader; bounded loops (9 blur taps, 3x3 primary glow, 5 secondary taps); direct FBM/hash grunge, vignette and grain; nearest pass reads only. Constant bounded fuel, inside the host budget.
- Clean-room approximations: all kernels, procedural grunge/vignette/grain formulas, weave/flicker curves, envelope scaling, per-axis RGB scales folded into uniform scales, always-on weave auto-scale and numeric defaults/ranges are MainFX choices; OSC Enable, GPU Rendering and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_film_roll --effect-preset heavy_grunge --effect-params '{"completion":50}' --effect-input to=shot2.png`.
