---
name: mainfx-levels
description: mainfx-levels usage notes for the NinoCut MainFX suite.
---

# Levels

Use `com.themikudev.mainfx.levels` for standard single-control Levels (AE "Levels").

- `channel` enum: RGB (all three color channels), Red, Green, Blue, or Alpha (remaps alpha and re-premultiplies RGB). Static, not animatable.
- Numeric controls: `input_black` (0..1, default 0), `input_white` (0..1, default 1), `gamma` (0.1..10, default 1), `output_black` (0..1, default 0), `output_white` (0..1, default 1). All animatable.
- `clip_to_output_black` / `clip_to_output_white` (bool, default true): turn off to let values extrapolate past the output range.
- Presets: `identity`, `crush_blacks`, `lifted_blacks`, `gamma_bright`, `invert`, `alpha_matte_cleanup`, `red_channel_gamma`.
- Example: `--effect-params '{"channel":"Alpha","input_black":0.1,"input_white":0.9}'`.
- For simultaneous master RGB + per-channel R/G/B + Alpha level sets, use `com.themikudev.mainfx.levels_individual_controls` instead.
