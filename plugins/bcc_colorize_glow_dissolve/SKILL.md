---
name: mainfx-bcc-colorize-glow-dissolve
description: mainfx-bcc-colorize-glow-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Colorize Glow Dissolve

Use `com.themikudev.mainfx.bcc_colorize_glow_dissolve` for a clean-room BCC Colorize Glow Dissolve transition: a channel-driven colorized gradient glow spreads through a Circle or Line region over an underlying dissolve. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass every effect).
- Region Animation: `animation_type` None | Out | In | Out & In | In & Out (default None = whole image pulses at once); `region_type` Circle | Line (default Circle); `direction` -180..180 degrees (Line front angle; 0 = x, 90 = y); `softness` 0..100% (default 35); `center_point` vec2 default [0.5, 0.5].
- Color: `glow_channel` Luma | Red | Green | Blue | Max RGB (default Luma); `glow_gradient` 2..8 stop gradient (default deep blue -> blue -> cyan -> warm sand -> white); `brightness_peak` 0..200% (default 60); `contrast_peak` 0..100% (default 30).
- Animation Tuning: `glow_ease_in`, `glow_ease_mid`, `glow_ease_out` 0..100% (default 0); `dissolve_duration` 0..100% (default 100 = dissolve across full transition, lower = concentrated mid-transition).

## Presets
`soft_circle_glow`, `line_sweep`, `rebound_halo`, `letterbox_intro`, `electric_blue`, `full`.

## Notes
- Single pass, no loops/passes; active path samples a 5-point nearest cross (center + 4 neighbors, radius max(2 px, 2.5% of min side)) for source and `to`, colorizes through the gradient and adds the glow. Constant per-pixel fuel.
- Clean-room approximations: glow is an additive 5-point cross halo; the gradient/channel picker are MainFX extensions; region units are normalized by the farthest corner from Center Point; View Ease Curve and shared host controls are omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_colorize_glow_dissolve --effect-preset soft_circle_glow --effect-params '{"completion":50}' --effect-input to=shot2.png`.
