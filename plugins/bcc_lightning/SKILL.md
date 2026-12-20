---
name: mainfx-bcc-lightning
description: mainfx-bcc-lightning usage notes for the NinoCut MainFX suite.
---

# BCC Lightning

Use `com.themikudev.mainfx.bcc_lightning` for clean-room Continuum 2027 BCC Lightning (BCC Lights): procedural jagged bolts, forks, twigs and plasma-like glow over the source. No required input; optional `obstacle` image for Obstacle Type Alpha/Luma. Output rgba8, same dimensions.

## Key parameters
- **Main / placement**: `bolts` 1..4 (default 2), `seed` 0..10000 (default 0.123), `start` / `end` normalized vec2 (default [0.12, 0.25] -> [0.88, 0.75]).
- **Motion Control Group**: `oscillation` 0..100% (default 35) arc swing width, `speed` 0..20 (default 2), `strike_on` (default false), `duration` 1..1000 frames (default 24, total strike-on + fade-off).
- **Fork Control Group**: `max_level` 0..6 forks (default 4), `max_length` 0..100%, `max_width` 0..100%, `max_density` 0..100% (tertiary twigs, up to 6), `max_angle` 0..180 deg, `wiggliness` 0..100%, `wiggly_amount` 0..100%.
- **Glow Control Group**: `inner_width` 0.05..200 px, `inner_color` #eef4ff, `inner_opacity` 0..100%, `outer_width` 0.05..400 px, `outer_color` #4f7cff, `outer_opacity` 0..100%.
- **Obstacle Control Group**: `obstacle_type` None/Alpha/Luma (default None), `obstacle_amount` 0..100%, `luma_threshold` 0..100%, `mix_with_original` 0..100% (0 = effect, 100 = source).
- **Apply Group**: `source_alpha` (default false), `apply_mode` Normal/Add/Screen/Overlay/Lighten (default Add), `apply_mix` 0..100% (0 = Normal, 100 = selected mode).

## Presets
`classic_storm`, `single_bolt`, `forked_thunder`, `plasma_stream`, `timed_strike`, `obstacle_luma`, `soft_overlay`.

## Notes
- `strike_on` uses frame/duration: bolt grows from Start to End in the first 62% of Duration and fades off to 100%; stills at frame 0 are mostly dark, so keep it off for static bolts.
- Obstacle attenuation suppresses glow where the obstacle channel (Alpha/Luma) is above `luma_threshold`; without an `obstacle` input the source clip is used.
- Clean-room approximations: segment caps 4 bolts x 8, 6 forks x 3, 6 twigs x 2 (max 62 segments); noise, glow falloff, obstacle attenuation and apply formulas are documented in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_lightning --effect-preset forked_thunder --effect-params '{"bolts":2,"seed":42}' --effect-input obstacle=matte.png`.
