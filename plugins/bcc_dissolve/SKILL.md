---
name: mainfx-bcc-dissolve
description: mainfx-bcc-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Dissolve

Use `com.themikudev.mainfx.bcc_dissolve` for a clean-room BCC+ Dissolve: an auto-animated clip-to-clip dissolve with easing and a midpoint-weighted color grade. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass everything). Animate with keyframes, e.g. 0 to 100 over the cut.
- Color Correct Group (peaks mid-transition via envelope `4*d*(1-d)`): `hue` -180..180 (0), `saturation` 0..400 (100), `brightness` -100..100 (0), `contrast` 0..400 (100), `gamma` 0.1..4 (1), `temperature` -100..100 (0), `cyan_magenta` -100..100 (0), `red`/`green`/`blue` 0..400 (100).
- Animation Tuning Group: `ease_in`, `ease_mid`, `ease_out` 0..100 (0), `dissolve_duration` 0..100 (100; lower concentrates the dissolve around the midpoint).

## Presets
`halfway`, `soft_warm`, `cool_fade`, `gentle_ease`, `centered_cut`, `slow_start`, `full`.

## Notes
- Single shader pass, no loops, nearest sampling, 8 channel reads/pixel. Bounded fuel, inside the host budget.
- Clean-room approximations: easing hull, envelope-weighted grade, grade constants and numeric defaults/ranges are MainFX choices; OSC Enable, GPU Rendering and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_dissolve --effect-preset soft_warm --effect-params '{"completion":50}' --effect-input to=shot2.png`.
