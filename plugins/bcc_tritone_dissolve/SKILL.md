---
name: mainfx-bcc-tritone-dissolve
description: mainfx-bcc-tritone-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC Tritone Dissolve

Use `com.themikudev.mainfx.bcc_tritone_dissolve` for a clean-room BCC Tritone Dissolve: a tritone tint + levels/gamma + Apply Mode blend rises and falls over an underlying dissolve. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass all tinting).
- Tritone: `shadow_color` (#13294b), `midpoint_color` (#c0563c), `highlight_color` (#f6e7c8), `midpoint` 0.05..0.95 (0.5), `input_channel` Luma | Red | Green | Blue | Luma Inverse | Red Inverse | Green Inverse | Blue Inverse (Luma).
- Extras Group: `reverse_colors` (false), `input_black` 0..100 (0), `input_white` 0..100 (100), `gamma` 0.1..4 (1), `apply_mode` Normal | Multiply | Screen | Overlay | Soft Light | Hard Light | Darken | Lighten (Normal), `filter_apply_mix` 0..100 (100), `apply_tint_to` Both | Source | Reveal (Both).
- The Color Group (auto-animated hump, 0 at ends, peak mid): `brightness_peak`, `contrast_peak`, `saturation_peak` -100..100 (0).
- Animation Tuning Group: `ease_in`, `ease_mid`, `ease_out` 0..100 (0); `dissolve_duration` 0..100 (100; lower concentrates the dissolve around the midpoint).

## Presets
`warm_sepia`, `cold_cyan`, `neon_night`, `reverse_gold`, `multiply_mood`, `source_only`, `full`.

## Notes
- Single shader, no passes or image taps; pure per-pixel color math with constant low fuel.
- Clean-room approximations: tritone color/midpoint/input-channel controls are MainFX extensions modeled on BCC Tritone; Apply Mode list and ease/hump curves are original choices; View Ease Curve and shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_tritone_dissolve --effect-preset warm_sepia --effect-params '{"completion":50}' --effect-input to=shot2.png`.
