---
name: mainfx-bcc-ribbon-wipe
description: mainfx-bcc-ribbon-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Ribbon Wipe

Use `com.themikudev.mainfx.bcc_ribbon_wipe` for a clean-room BCC Ribbon Wipe transition. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `progress` 0..1 (default 0; exact 0 = source, 1 = `to`); `ribbons` 1..64 (default 8); `ribbon_angle` -360..360 deg; `ribbon_wave` 0..100% (default 15); `softness` 0..100% (default 12); `ease_in`/`ease_out` 0..100.
- Gradient Group: `gradient_on` (default false), `gradient_amount` 0..100%, `gradient_angle` -360..360 deg.

## Presets
`classic_ribbons`, `diagonal_silk`, `vertical_curtain`, `horizontal_blinds`, `gradient_ribbons`, `full`.

## Notes
- Single pass, no loops; default active path uses 4 nearest `to` taps and closed-form trig. Exact progress 0/1 bypass gradient, ease and softness.
- Clean-room approximations: ribbon count/angle/wave/softness are MainFX layout parameters because the notes only document Gradient and Ease; formulas are in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_ribbon_wipe --effect-preset diagonal_silk --effect-params '{"progress":0.55}' --effect-input to=shot2.png`.
