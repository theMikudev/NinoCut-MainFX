---
name: mainfx-bcc-multi-stretch-wipe
description: mainfx-bcc-multi-stretch-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Multi-Stretch Wipe

Use `com.themikudev.mainfx.bcc_multi_stretch_wipe` for a clean-room BCC Multi-Stretch Wipe transition. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `progress` 0..1 (default 0; 0 = source, 1 = `to`, exact endpoints); `center` normalized vec2 (default [0.5, 0.5]); `ease_in` / `ease_out` 0..100.
- Taffy Stretch Group: `radius` 1..200% (default 100), `softness` 0..100% (default 15), `taffy_stretch` -100..100% (default 25), `taffy_angle` -360..360 deg, `taffy_rot_rate` -10..10 turns/s, `scale_controls_to_radius` (default true).
- Gradient Group: `gradient_on` (default false), `gradient_amount` 0..100%, `gradient_angle` -360..360 deg.

## Presets
`center_burst`, `taffy_swirl`, `negative_flower`, `gradient_sweep`, `soft_eased`, `full`.

## Notes
- Single pass, no loops; default active path uses 4 nearest `to` taps and closed-form trig/harmonic math. Exact progress 0/1 bypass gradient, ease, radius and softness.
- Clean-room approximations: harmonic taffy lobes, radial range normalization, gradient bias and ease curve are documented in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_multi_stretch_wipe --effect-preset taffy_swirl --effect-params '{"progress":0.55}' --effect-input to=shot2.png`.
