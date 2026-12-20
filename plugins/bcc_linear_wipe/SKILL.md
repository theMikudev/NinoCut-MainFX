---
name: mainfx-bcc-linear-wipe
description: mainfx-bcc-linear-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Linear Wipe

Use `com.themikudev.mainfx.bcc_linear_wipe` for a clean-room BCC Linear Wipe transition. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; 0 = source, 100 = `to`, exact endpoints early-out); `wipe_angle` -360..360 degrees (default 0, left-to-right; 90 = top-to-bottom); `feather` 0..1000 pixels (default 0).
- `ease_in` / `ease_out` 0..100 (default 0): quadratic ease blends on the completion ramp.
- Borders: `enable_all` (default false), `border_thickness` 0..500 px, `border_softness` 0..100 px, `border_offset` -500..500 px, `border_opacity` 0..100%, `clip_edge` "Off"|"Inside"|"Outside", `border_color` #000000.
- Color Correct (active transition only, neutral defaults): `hue` -180..180, `saturation` 0..400, `brightness` -100..100, `contrast` 0..400, `gamma` 0.1..4, `temperature` -100..100, `cyan_magenta` -100..100, `red`/`green`/`blue` 0..400.

## Presets
`quarter_left`, `half_feathered`, `inside_border`, `outside_border`, `warm_grade`, `full`.

## Notes
- Single pass, no loops/passes; default active path uses 4 nearest `to` taps, color grade only when non-neutral. 0/100 completion return raw source/to and bypass border/grade.
- Clean-room approximations: color grade constants, ease curve and border softness band are documented in README.md. Research notes do not specify internal formulas/defaults; numeric defaults were chosen for MainFX.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_linear_wipe --effect-preset half_feathered --effect-params '{"completion":50,"wipe_angle":30}' --effect-input to=shot2.png`.
