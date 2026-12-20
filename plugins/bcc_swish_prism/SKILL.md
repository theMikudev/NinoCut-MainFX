---
name: mainfx-bcc-swish-prism
description: mainfx-bcc-swish-prism usage notes for the NinoCut MainFX suite.
---

# BCC+ Swish Prism

Clean-room BCC+ Swish Prism transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_swish_prism`. Use it as a two-input transition: implicit `source` is the outgoing clip (exits left) and required `--effect-input to=<image>` is the incoming clip (enters from the right). Output `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact 0/1 early-outs). Animate 0 -> 100.
- **Prism Group:** `depth_delta` 35 (-100..100 %); `prism_shift` [0, 0] (normalized XY centre offset, clamped -1..1); `smooth_mode` Automatic (Automatic / Manual); `smoothness` 60 (0..100 %, Manual step count 3..24); `weight` 60 (0..100 %).
- **Prism Colors Group:** `short_color` #3366ff; `mid_color` #33cc66; `long_color` #ff4433; `falloff` 50 (0..100 %); `edge_mode` Repeat (Transparent / Repeat / Reflect).
- **Color Correct Group:** `hue` 0 (-180..180 deg); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red`/`green`/`blue` 100 (0..400 %).
- **Animation Tuning Group:** `ease_in` 20 (0..100 %); `ease_out` 20 (0..100 %).

## Presets

`classic_prism`, `dissolve_chroma`, `stepped_prism`, `smooth_glass`, `edge_shift`, `warm_prism_grade`.

## Notes

- Taps / fuel: single shader, no passes; worst case 5 taps x 2 clips x 4 channels = 40 nearest reads/pixel; fixed 5-tap binomial swish blur + 3-channel prism displacement; endpoints bypass everything.
- Approximations: defaults/ranges/radial and swirl formulas/quantization/fringe tint are clean-room choices; host-only OSC Enable, View Ease Curve and GPU Rendering omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_swish_prism --effect-preset classic_prism --effect-params '{"completion":50}' --effect-input to=shot2.png`.
