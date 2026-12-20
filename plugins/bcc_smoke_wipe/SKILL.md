---
name: mainfx-bcc-smoke-wipe
description: mainfx-bcc-smoke-wipe usage notes for the NinoCut MainFX suite.
---

# BCC+ Smoke Wipe

Use `com.themikudev.mainfx.bcc_smoke_wipe` for a clean-room BCC+ Smoke Wipe: a noise-distorted angled or gradient-shaped wipe front trailed by evolving procedural smoke. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both early-out).
- Main: `wipe_angle` -360..360 deg (0 left-to-right, 90 top-to-bottom).
- Gradient: `gradient_enable`; `gradient_type` Linear/Radial; `gradient_mode` Sweep/From Center/To Center; `gradient_intensity` 0..100%; `gradient_angle` -360..360; `gradient_center` [0.5,0.5].
- Matte: `matte_softness` 0..100%, `matte_choke` -100..100%, `matte_blur` 0..100%.
- Smoke: `smoke_sprite` Billows/Wispy/Dense/Turbulent; `smoke_speed` -4..4; `smoke_opacity`, `smoke_contrast`, `smoke_coherence`, `smoke_scale`, `sprite_softness` 0..100%; `smoke_density` int 1..8; `random_seed` 0..9999; `smoke_color`.
- Animation Tuning: `ease_in`, `ease_out` 0..100%.

## Presets
`classic_billows`, `diagonal_wisp`, `radial_dense`, `turbulent_iris`, `linear_sweep_eased`.

## Notes
- Single pass, nearest sampling only. Active cost: 8 nearest input samples, boundary warp fBm (2 octaves), smoke warp fBm (2 octaves), smoke fBm (1..8 octaves, style-biased), plus analytic band/edge functions.
- Clean-room approximations: four procedural smoke styles replace vendor sprites; `matte_blur` widens the analytic edge/holdback band rather than applying a blur kernel; Radial Sweep maps to From Center; Color Correct/View Matte/OSC controls are not modelled. Defaults/ranges are MainFX choices. See README.md.
- Fuel: host budget `min(2,000,000,000,200,000,000 + width*height*1024)`; exact 0/100 completion returns source/`to` immediately.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_smoke_wipe --effect-preset classic_billows --effect-params '{"completion":50}' --effect-input to=shot2.png`.
