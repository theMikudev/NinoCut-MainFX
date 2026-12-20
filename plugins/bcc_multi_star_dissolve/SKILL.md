---
name: mainfx-bcc-multi-star-dissolve
description: mainfx-bcc-multi-star-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Multi-Star Dissolve

Clean-room BCC+ Multi-Star Dissolve transition (BCC Transitions). Plugin id: `com.themikudev.mainfx.bcc_multi_star_dissolve`. Use it as a two-input transition: implicit `source` is the outgoing clip and required `--effect-input to=<image>` is the incoming clip. Output is `rgba8` at source dimensions. Exact `completion` 0 returns source and 100 returns `to` via early-outs.

## Key parameters

- `completion` 0..100 (default 0; exact early-outs at 0 and 100). Animate 0 -> 100 over the transition.
- **Multi-Star Group:** `blend` Screen (Screen / Add); `star_brightness` 120 (0..400 %); `spokes` 6 (2..8 spokes); `size` 35 (0..100 %); `angle` 0 (-180..180 degrees); `color` #ffffff (-).
- **Matte Group:** `matte_position` 70 (0..100 %); `matte_range` 35 (0..100 %); `star_under_source` false (-).
- **Color Correct Group:** `hue` 0 (-180..180 degrees); `saturation` 100 (0..400 %); `brightness` 0 (-100..100 %); `contrast` 100 (0..400 %); `gamma` 1 (0.1..4); `temperature` 0 (-100..100 %); `cyan_magenta` 0 (-100..100 %); `red` 100 (0..400 %); `green` 100 (0..400 %); `blue` 100 (0..400 %); `mix_with_original` 0 (0..100 %).
- **Animation Tuning group:** `ease_in` 0 (0..100 %); `ease_mid` 0 (0..100 %); `ease_out` 0 (0..100 %); `dissolve_duration` 100 (0..100 %).

## Presets

`six_point_screen`, `add_warm_glint`, `cool_cross`, `under_source_title`, `eight_spoke_gold`, `magenta_grade`, `full`.

## Notes

- Fuel: two passes; highlight matte pass + bounded <= 32 nearest matte taps (spokes 2..8 x 2 radii x 2 directions), skipped when brightness/size is zero; endpoints skip everything.
- Approximations: 25 controls total (docs list 25); star Brightness is `star_brightness` to avoid collision with Color Correct `brightness`; OSC Enable/View Ease Curve/GPU Rendering omitted; star gather uses 2 radial steps per spoke direction and nearest matte taps.
- Auto-animation: star brightness and reach scale with the transition envelope; animate `completion` 0 -> 100 with linear or ease keyframes.
- Color Correct Group applies to the composite; `mix_with_original` restores the plain dissolve.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_multi_star_dissolve --effect-preset six_point_screen --effect-params '{"completion":50}' --effect-input to=shot2.png`.
