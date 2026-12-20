---
name: mainfx-bcc-prism-dissolve
description: mainfx-bcc-prism-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Prism Dissolve

Clean-room BCC+ Prism Dissolve transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_prism_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact early-outs at 0 and 100). Animate 0 -> 100 over the transition.
- **Center Point Group:** `point_animation` Center (Center / Start -> End); `center` [0.5, 0.5] (normalized XY pair); `center_start` [0.25, 0.5] (normalized XY pair); `center_end` [0.75, 0.5] (normalized XY pair); `center_ease` 50 (0..100 %).
- **Prism Group:** `depth_delta` 35 (-100..100 %); `angle_delta` 60 (-360..360 degrees); `smear_offset` [0, 0] (normalized XY pair); `apply_prism_to` Dissolve (Dissolve / Outgoing / Incoming / Incoming & Outgoing / Off); `reverse_depth_on_reveal` false (-); `reverse_angle_on_reveal` false (-); `smooth_mode` Automatic (Automatic / Manual); `smoothness` 60 (0..100 %); `weight` 60 (0..100 %).
- **Prism Colors Group:** `short_color` #3366ff (-); `mid_color` #33cc66 (-); `long_color` #ff4433 (-); `falloff` 50 (0..100 %); `edge_mode` Repeat (Transparent / Repeat / Reflect).
- **Color Correct group:** `hue` 0 (-180..180 degrees); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red` 100 (0..400 %); `green` 100 (0..400 %); `blue` 100 (0..400 %); `mix_with_original` 0 (0..100 %).
- **Animation Tuning group:** `ease_in` 0 (0..100 %); `ease_mid` 0 (0..100 %); `ease_out` 0 (0..100 %); `dissolve_duration` 100 (0..100 %).

## Presets

`classic_prism`, `dissolve_chroma`, `outgoing_only`, `incoming_mirror`, `manual_steps`, `travel_prism`, `warm_prism_grade`, `full`.

## Notes

- Fuel: single pass, no loops, no pass reads; <= 8 nearest input reads per pixel in the active path (4 base + 4 prism taps; the local center G read is a cheap clamped sample), skipped when prism is Off or depth/weight is zero; endpoints skip everything.
- Approximations: 35 representative controls of 46 documented; Dissolve and Incoming & Outgoing are equivalent here (both clips prism-tapped before mixing); prism is 3-tap radial chromatic displacement with radial Short/Mid/Long tint; smear_offset shifts the prism axis by up to 50% of the frame; OSC/View Ease Curve/GPU Rendering omitted.
- Auto-animation: prism depth, axis smear, fringe tint and spin scale with the transition envelope; animate `completion` 0 -> 100.
- Color Correct group applies after the prism; `mix_with_original` restores the plain dissolve.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_prism_dissolve --effect-preset classic_prism --effect-params '{"completion":50}' --effect-input to=shot2.png`.
