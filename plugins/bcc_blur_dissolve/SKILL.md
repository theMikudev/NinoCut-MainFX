---
name: mainfx-bcc-blur-dissolve
description: mainfx-bcc-blur-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Blur Dissolve

Use `com.themikudev.mainfx.bcc_blur_dissolve` for a clean-room BCC+ Blur Dissolve: an auto-animated channel blur obscures the dissolve between clips, followed by color correction. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass blur/grading).
- Channel Blur Group: `blur_quality` Box | Pyramid | Pyramid Smoother | Gaussian (Pyramid), `blur` 0..100 (10; radius 0.35% of frame dimension per unit at the midpoint, capped at 12%), `blur_x`/`blur_y` 0..4 (1), `blur_red`/`blur_green`/`blur_blue`/`blur_alpha` 0..4 (1), `edge_mode` Transparent | Repeat | Reflect (Repeat).
- Color Correction Group: `hue` -180..180 (0), `saturation` 0..400 (100), `brightness` -100..100 (0), `contrast` 0..400 (100), `gamma` 0.1..4 (1), `temperature` -100..100 (0), `cyan_magenta` -100..100 (0), `red`/`green`/`blue` 0..400 (100).
- Animation Tuning Group: `ease_in`, `ease_mid`, `ease_out` 0..100 (0; shape the blur hump peaking mid-transition), `dissolve_duration` 0..100 (100; lower concentrates the dissolve around the midpoint).

## Presets
`pyramid_half`, `gauss_heavy`, `box_soft`, `vertical_smoother`, `rgb_split`, `transparent_edges`, `warm_soft`, `full`.

## Notes
- Three passes (mix, blur, final grade). The blur pass uses a bounded 5-tap (Box) or 9-tap (Pyramid/Pyramid Smoother/Gaussian) nearest cross per channel: at most 36 pass reads per pixel. Constant bounded fuel, inside the host budget.
- Clean-room approximations: weights (Box 1-1, Pyramid 2-2-1, Smoother 4-2-1, Gaussian 0.30/0.13/0.045), radius 0.35% per unit, cross-only kernel, ease hump and grade constants are MainFX choices; View Ease Curve/OSC Enable/GPU Rendering and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_blur_dissolve --effect-preset gauss_heavy --effect-params '{"completion":50}' --effect-input to=shot2.png`.
