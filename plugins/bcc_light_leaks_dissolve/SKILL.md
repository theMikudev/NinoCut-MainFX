---
name: mainfx-bcc-light-leaks-dissolve
description: mainfx-bcc-light-leaks-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Light Leaks Dissolve

Clean-room BCC+ Light Leaks Dissolve transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_light_leaks_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact early-outs at 0 and 100). Animate 0 -> 100 over the transition.
- **Geometry Group:** `position` [0.5, 0.5] (normalized XY pair); `rotation` 0 (-180..180 degrees); `scale_master` 1 (0.1..4 x); `scale_x` 1 (0.1..4 x); `scale_y` 1 (0.1..4 x).
- **Stylize Group:** `opacity` 85 (0..100 %); `exposure` 110 (0..400 %); `leak_hue` 0 (-180..180 degrees); `leak_saturation` 100 (0..200 %); `blur_master` 25 (0..100 %); `glow_intensity` 45 (0..300 %); `glow_radius` 35 (0..100 %); `glow_threshold` 45 (0..100 %); `flicker_amount` 12 (0..100 %); `flicker_speed` 2.5 (0..20 x); `flicker_randomness` 50 (0..100 %); `texture_mutation_rate` 0.8 (0..10 x); `random_seed` 23 (0..999 seed); `use_source_alpha` false (-); `blend_mode` Screen (Screen / Add / Normal / Lighten / Overlay / Soft Light); `blend_mix` 100 (0..100 %).
- **Generator Groups:** `gen1_enable` true (-); `gen2_enable` true (-); `gen3_enable` false (-); `gen4_enable` false (-); `gen1_shape` Ellipse (None / Ellipse / Parabola); `gen2_shape` Parabola (None / Ellipse / Parabola); `gen3_shape` Ellipse (None / Ellipse / Parabola); `gen4_shape` Ellipse (None / Ellipse / Parabola); `gen1_opacity` 110 (0..200 %); `gen2_opacity` 95 (0..200 %); `gen3_opacity` 85 (0..200 %); `gen4_opacity` 85 (0..200 %); `gen1_threshold` 30 (0..100 %); `gen2_threshold` 34 (0..100 %); `gen3_threshold` 30 (0..100 %); `gen4_threshold` 30 (0..100 %); `start_color` #1a0602 (-); `mid_color` #ff5a1e (-); `end_color` #fff1c4 (-); `mid_color_position` 50 (0..100 %); `generator_scale` 1 (0.1..4 x); `generator_rotation` 0 (-180..180 degrees); `texture_amplitude` 100 (0..200 %); `texture_offset` 0 (-100..100 %); `texture_frequency` 12 (1..100 scale); `texture_aspect` 1 (0.25..4 x); `texture_detail` 4 (1..8 octaves).
- **Color Correct Group:** `hue` 0 (-180..180 degrees); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red` 100 (0..400 %); `green` 100 (0..400 %); `blue` 100 (0..400 %); `mix_with_original` 0 (0..100 %).
- **Animation Tuning group:** `ease_in` 0 (0..100 %); `ease_mid` 0 (0..100 %); `ease_out` 0 (0..100 %); `dissolve_duration` 100 (0..100 %).

## Presets

`warm_film_burn`, `cool_edge_leak`, `double_generator_gold`, `overlay_vintage`, `quick_flicker_flash`, `soft_parabola`, `full`.

## Notes

- Fuel: single pass, 4 bounded generator iterations, one FBM (1..8 octaves) per active generator, zero spatial blur loops; endpoints skip everything.
- Approximations: 64 parameters covering the documented control families (Blur X/Y, View Shape, Shape Width/Height/Fade, per-generator position/rotation/scale/blur sliders, OSC/View Ease Curve/GPU Rendering omitted; leak_hue/leak_saturation/blend_mix/completion added); Blur Master is analytic threshold-edge softness, glow is an analytic halo boost; generator placement is hash-driven from `random_seed`/`generator_scale` (no per-generator position sliders); Blur X/Y, View Shape, OSC Enable, View Ease Curve and GPU Rendering are omitted.
- Blend: `blend_mode` Screen/Add/Normal/Lighten/Overlay/Soft Light with `blend_mix` toward Normal; `use_source_alpha` controls alpha behavior.
- Color Correct Group applies to the composite; `mix_with_original` restores the plain dissolve.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_light_leaks_dissolve --effect-preset warm_film_burn --effect-params '{"completion":50}' --effect-input to=shot2.png`.
