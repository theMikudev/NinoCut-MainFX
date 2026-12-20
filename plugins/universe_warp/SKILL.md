---
name: mainfx-universe-warp
description: mainfx-universe-warp usage notes for the NinoCut MainFX suite.
---

# Warp (transition)

Clean-room Universe Warp transition (`com.themikudev.mainfx.universe_warp`). Inputs: implicit `source` (clip A) and required `to` (clip B, role image). Output `rgba8`, same dimensions.

- Animate `completion` 0..100; 0 returns source, 100 returns to exactly.
- `transition_type`: Zoom Forward (A zooms in, B grows from far), Zoom Backward (A recedes, B sweeps in from large), Slide (A exits along `slide_direction` Right/Left/Down/Up; B enters opposite). `scale` 100..2000% sets max zoom; `focus_position` (vec2, default [0.5,0.5]) is the zoom centre; `rotation` -180..180 deg tilts clips during the warp.
- `lens_distortion` 0..100 (default 20) bends sampling radially; `red_distortion` / `green_distortion` / `blue_distortion` -100..100 shift each colour channel radially (grows with radius).
- Blur controls are single-sample dispersion shortcuts, not multi-tap blurs: `radial_blur` 0..100, `zoom_blur` 0..700 (zoom types, default 10), `slide_blur` 0..100 (Slide only).
- Timing: `animation_curve` (Ease In Out Cubic default, Ease In Out Quintic, Ease Out Cubic, Linear) and `dissolve_start` / `dissolve_end` (percent of Mix completion, smoothstepped).
- Presets: `zoom_forward_swirl`, `zoom_backward_pull`, `slide_right_clean`, `slide_up_rgb`, `slide_left_swirl`.
- Fuel: single nearest sample per channel per clip (max 8 nearest samples/pixel mid-transition); endpoints one copy.
