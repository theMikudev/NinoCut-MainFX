---
name: mainfx-bcc-swish-pan
description: mainfx-bcc-swish-pan usage notes for the NinoCut MainFX suite.
---

# BCC+ Swish Pan

Clean-room BCC+ Swish Pan transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_swish_pan`. Use it as a two-input transition: implicit `source` is the outgoing clip (exits left) and required `--effect-input to=<image>` is the incoming clip (enters from the right). Output `rgba8`, same dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact 0/1 early-outs). Animate 0 -> 100 over the transition.
- **Blur Group:** `blur_quality` Pyramid (Box / Pyramid / Pyramid Smoother / Gaussian); `blur` 35 (0..100 %, horizontal pan-axis blur); `edge_mode` Repeat (Transparent / Repeat / Reflect); `perpendicular_blur` 0 (0..100 %, vertical blur across the pan axis).
- **Color Correct Group:** `hue` 0 (-180..180 deg); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red`/`green`/`blue` 100 (0..400 %).
- **Animation Tuning Group:** `ease_in` 20 (0..100 %); `ease_out` 20 (0..100 %).

## Presets

`classic_swish`, `hard_box`, `gaussian_soft`, `warm_broadcast`, `cool_whip`, `chroma_pop`.

## Notes

- Taps / fuel: single shader, no passes; worst case 9 taps x 2 clips x 4 channels = 72 nearest reads/pixel, fewer with Perpendicular Blur = 0, endpoints bypass everything.
- Approximations: defaults/ranges/kernels are clean-room choices (research publishes control names and purpose only); Perpendicular Blur is applied vertically; host-only OSC Enable, View Ease Curve and GPU Rendering omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_swish_pan --effect-preset classic_swish --effect-params '{"completion":50}' --effect-input to=shot2.png`.
