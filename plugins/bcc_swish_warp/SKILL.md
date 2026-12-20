---
name: mainfx-bcc-swish-warp
description: mainfx-bcc-swish-warp usage notes for the NinoCut MainFX suite.
---

# BCC+ Swish Warp

Clean-room BCC+ Swish Warp transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_swish_warp`. Two-input transition: implicit `source` is the outgoing clip (exits left) and required `--effect-input to=<image>` is the incoming clip (enters from the right). Output `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact 0/1 early-outs). Animate 0 -> 100.
- **Warp Group:** `distortion` 35 (-100..100 %, signed radial lens warp peaking mid-transition); `x_and_y_correction` [1, 1] (centered X/Y compensation scale, clamped 0.25..4); `warp_edge_mode` Repeat (Transparent / Repeat / Reflect).
- **Blur Group:** `blur_quality` Pyramid (Box / Pyramid / Pyramid Smoother / Gaussian); `blur` 35 (0..100 %, horizontal pan-axis blur); `blur_edge_mode` Repeat (Transparent / Repeat / Reflect); `perpendicular_blur` 0 (0..100 %, vertical blur).
- **Color Correct Group:** `hue` 0 (-180..180 deg); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red`/`green`/`blue` 100 (0..400 %).
- **Animation Tuning Group:** `ease_in` 20 (0..100 %); `ease_out` 20 (0..100 %).

## Presets

`classic_swish`, `fisheye_whip`, `squash_wide`, `squeeze_tall`, `transparent_box`, `warm_cine`.

## Notes

- Taps / fuel: single shader, no passes; worst case 9 taps x 2 clips x 4 channels = 72 nearest reads/pixel; each tap is warped then sampled nearest; endpoints bypass everything.
- Approximations: defaults/ranges/kernel weights/radial lens formula/correction interpretation are clean-room choices; Blur Edge Mode acts in layer space before the warp, Warp Edge Mode acts on warped sample coordinates; host-only OSC Enable, View Ease Curve and GPU Rendering omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_swish_warp --effect-preset classic_swish --effect-params '{"completion":50}' --effect-input to=shot2.png`.
