---
name: mainfx-universe-turbulence-noise
description: mainfx-universe-turbulence-noise usage notes for the NinoCut MainFX suite.
---

# Turbulence Noise

Clean-room remake of Universe — Turbulence Noise (catalog `fx-rg-universe-turbulence-noise`, Generators). Use `com.themikudev.mainfx.universe_turbulence_noise` for procedural noise textures, organic overlays, displacement-style maps and animated fractal patterns.

## Key parameters
- Pattern: `pattern` Perlin|Billowed|Ridged|Aero|Max|Plasma|Scramble|Default Positive|Max Positive; `interpolation` Advanced|Spline|Linear|Blocky Flat|Blocky Grad; `filter` cleans blocky modes.
- Appearance: `complexity` 1..16, `contrast` 0..400, `brightness` 0..400, `gamma` 0..10, `invert`, `output` HDR|Clipped|Soft Clamped.
- Animation: `evolution` (keyframe or let `auto_animate` drive it), `cycles`, `animation_speed` (100 = one evolution/sec at 30 fps).
- Transform: `zoom` 0.01..100, `aspect` 0.01..10, `center`, `rotate`.
- Advanced: `influence` 0..100 (33 neutral), `turbulence_factor` 0..400 (133 neutral), `seed`.
- Blend: `blend_mode` Normal|None|Multiply|Screen|Overlay|Soft Light|Add|Darken|Lighten, `opacity` 0..100%.

## Presets
`default`, `perlin_clouds`, `billowed_plasma`, `ridged_electric`, `blocky_retro`, `blocky_grad_smooth`, `linear_cells`, `plasma_zoom`, `scramble_grunge`, `aero_mist`, `positive_overlay`, `hdr_plasma`.

## Notes
- Default Normal + Opacity 100 replaces the layer with opaque gray noise; use Soft Light / Overlay / Screen + Opacity 30-70 for organic overlays on footage, or Blend Mode None for a transparent noise layer.
- Use Blocky Flat / Blocky Grad interpolation with `filter` on for retro mosaic looks; `filter` does nothing in other modes.
- Keyframe `evolution` manually with Auto Animate off, or leave Auto Animate on for a seamless loop (integer evolution repeats).
- Pattern math, defaults and interpolation are clean-room approximations; see README.md.
