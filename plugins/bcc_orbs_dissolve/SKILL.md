---
name: mainfx-bcc-orbs-dissolve
description: mainfx-bcc-orbs-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Orbs Dissolve

Clean-room BCC+ Orbs Dissolve transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_orbs_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact early-outs at 0 and 100). Animate 0 -> 100 over the transition.
- **Orbs Light Source Group:** `source_animation` Source (Source / Start -> End); `source_start` [0.2, 0.5] (normalized XY pair); `source_end` [0.8, 0.5] (normalized XY pair); `source_ease` 50 (0..100 %).
- **Orbs Group:** `count` 8 (1..24 orbs); `illumination_radius` 75 (0..200 %); `invert_illumination` false (-); `falloff` 50 (0..100 %); `depth_blur` 20 (0..100 %); `depth_blur_randomness` 50 (0..100 %); `intensity` 60 (0..200 %); `intensity_randomness` 30 (0..100 %); `scale` 12 (0..100 %); `scale_randomness` 50 (0..100 %); `color` #ffd9a0 (-); `color_randomness` 40 (0..100 %); `speed` 1 (0..20 x); `coherence` 60 (0..100 %); `flicker_amount` 30 (0..100 %); `flicker_speed` 3 (0..20 x); `flicker_randomness` 50 (0..100 %); `flicker_smoothness` 50 (0..100 %); `blend_mode` Screen (Screen / Add); `random_seed` 0 (0..9999 seed).
- **Prism Group:** `prism_enable` false (-); `prism_amount` 0 (0..100 %); `prism_weight` 50 (0..100 %); `prism_short_color` #3366ff (-); `prism_mid_color` #33cc66 (-); `prism_long_color` #ff4433 (-).
- **Color Correct Group:** `hue` 0 (-180..180 degrees); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red` 100 (0..400 %); `green` 100 (0..400 %); `blue` 100 (0..400 %); `mix_with_original` 0 (0..100 %).
- **Animation Tuning group:** `ease_in` 0 (0..100 %); `ease_mid` 0 (0..100 %); `ease_out` 0 (0..100 %); `dissolve_duration` 100 (0..100 %).

## Presets

`soft_dust_motes`, `bokeh_particles`, `golden_orbs`, `lens_droplets`, `flow_start_to_end`, `neon_club_add`, `prism_orbs`, `full`.

## Notes

- Fuel: two passes; bounded orb loop 1..24 with no image taps in the pass; final shader <= 8 input reads + 3 pass reads (+6 when prism enabled); endpoints skip everything.
- Approximations: 46 of 50 documented controls (OSC Enable/View Ease Curve/GPU Rendering omitted); analytic orbit/drift motion, Gaussian core+rim depth blur, channel-rotated color randomness, frame-center 3-tap radial prism; defaults and ranges are clean-room.
- Auto-animation: orb light and prism strength scale with the transition envelope; animate `completion` 0 -> 100.
- Color Correct Group applies to the composite; `mix_with_original` restores the plain dissolve.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_orbs_dissolve --effect-preset soft_dust_motes --effect-params '{"completion":50}' --effect-input to=shot2.png`.
