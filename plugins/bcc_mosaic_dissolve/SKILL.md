---
name: mainfx-bcc-mosaic-dissolve
description: mainfx-bcc-mosaic-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Mosaic Dissolve

Clean-room BCC+ Mosaic Dissolve transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_mosaic_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact early-outs at 0 and 100). Animate 0 -> 100 over the transition.
- **Channel Blur Group:** `blur_quality` Pyramid (Box / Pyramid / Pyramid Smoother / Gaussian); `blur` 10 (0..100 %); `blur_x` 1 (0.1..4 x); `blur_y` 1 (0.1..4 x); `blur_luma` 1 (0.1..4 x); `blur_u` 1 (0.1..4 x); `blur_v` 1 (0.1..4 x); `blur_alpha` 1 (0.1..4 x); `edge_mode` Repeat (Transparent / Repeat / Reflect).
- **Mosaic Group:** `color_smoothness` 0 (0..64 %); `size` 24 (1..512 pixels); `size_x` 1 (0.25..4 x); `size_y` 1 (0.25..4 x); `shift_x` 0 (-512..512 pixels); `shift_y` 0 (-512..512 pixels); `shift_drift_x` 0 (-512..512 pixels); `shift_drift_y` 0 (-512..512 pixels); `scramble` 0 (0..100 %); `scramble_seed` 1 (0..9999 seed); `blend_mode` Normal (Normal / Add / Multiply / Screen / Overlay / Soft Light / Hard Light / Darken / Lighten / Difference); `blend_mix` 100 (0..100 %).
- **Prism Group:** `prism_enable` false (-); `prism_depth_delta` 20 (-100..100 %); `prism_angle_delta` 0 (-360..360 degrees); `prism_smooth_mode` Automatic (Automatic / Manual); `prism_smoothness` 50 (0..100 %); `prism_weight` 60 (0..100 %); `prism_falloff` 50 (0..100 %); `prism_edge_mode` Repeat (Transparent / Repeat / Reflect); `prism_center_start` [0.5, 0.5] (normalized XY pair); `prism_center_end` [0.5, 0.5] (normalized XY pair); `prism_scale_start` 1 (0.1..4 x); `prism_scale_end` 1 (0.1..4 x); `prism_angle_start` 0 (-360..360 degrees); `prism_angle_end` 0 (-360..360 degrees); `prism_offset_start` 0 (-100..100 %); `prism_offset_end` 0 (-100..100 %).
- **Prism Colors Group:** `prism_short_color` #3366ff (-); `prism_mid_color` #33cc66 (-); `prism_long_color` #ff4433 (-).
- **Color Correct group:** `hue` 0 (-180..180 degrees); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red` 100 (0..400 %); `green` 100 (0..400 %); `blue` 100 (0..400 %); `mix_with_original` 0 (0..100 %).
- **Animation Tuning group:** `ease_in` 0 (0..100 %); `ease_mid` 0 (0..100 %); `ease_out` 0 (0..100 %); `dissolve_duration` 100 (0..100 %).

## Presets

`classic_mosaic`, `scrambled_blocks`, `fine_pixelate`, `prismatic_glass`, `overlay_mosaic`, `soft_shift_gauss`, `full`.

## Notes

- Fuel: two passes, bounded 5-tap cross channel blur per pixel, 4-cell-channel nearest inputs, optional 2 extra prism pass taps; endpoints skip everything.
- Approximations: 56 representative controls of the 69 documented; cross-only blur weights, U/V mapped to blue/red, scramble remaps whole cells at 10 Hz slots, prism is 3 nearest pass taps with radial color fringe rather than a 3D prism projection; OSC/View Ease Curve/GPU Rendering/Lock Center Start-End omitted.
- Mosaic cell size peaks mid-transition via the animated envelope; set `size` 10..40 for typical pixel looks, `scramble` 60..90 for shuffled blocks.
- Color Correct group applies after the prism stage; `mix_with_original` restores the plain mosaic dissolve.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_mosaic_dissolve --effect-preset classic_mosaic --effect-params '{"completion":50}' --effect-input to=shot2.png`.
