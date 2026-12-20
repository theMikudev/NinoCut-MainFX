---
name: mainfx-universe-prism-displacement
description: mainfx-universe-prism-displacement usage notes for the NinoCut MainFX suite.
---

# Prism Displacement

Clean-room remake of Universe — Prism Displacement (catalog `fx-rg-universe-prism-displacement`, Distortions). Use `com.themikudev.mainfx.universe_prism_displacement` for glass/prism refraction, oily opalescent distortion, chromatic fringing and displacement driven by a second layer or the image itself.

## Key parameters
- Map: `source` Luminance map|Alpha (premultiplied with gray)|Alpha (premultiplied with black), `soften_displacement_map` 0..50 px, `stretch_map_to_fit` (default on).
- Refraction: `glass_refraction` 0..10 (0 = source copy early-out), `refractive_index` 0.1..4, `legacy_mode`, per-channel `refraction_red`/`refraction_green`/`refraction_blue` 0..2.
- Map Levels: `map_black`, `map_white` 0..1, `map_gamma` 0.1..4.
- Lighting: `light_x`, `light_y` -1..1, `light_z` 0.1..4, `light_color`.
- Sampling / preview: `bicubic_sampling`, `wrap_mode` Border|Repeat|Mirror|Clamp, `view_displacement_map`.
- Optional input `displacement_map` (role map): when connected it guides the displacement, otherwise the layer itself guides it. 50% gray is neutral.

## Presets
`default`, `minor_refraction`, `major_refraction`, `reverse_color`, `prism_glass`, `oily_opalescent`, `lit_glass`, `legacy_dislocation`, `softened_map_view`.

## Notes
- With no map connected the layer's own luminance drives the refraction; for controlled glass looks connect a blurred/noise map via `--effect-input displacement_map=map.png`.
- Set `glass_refraction` to 0 for an exact source copy; use `view_displacement_map` to inspect the leveled/softened map while tuning Levels.
- `refraction_red/green/blue` all default to 1 (no color split); use presets `minor_refraction`, `major_refraction` or `reverse_color` for chromatic fringes.
- Presets `minor_refraction`, `major_refraction` and `reverse_color` mirror documented preset names; all formulas and defaults are clean-room approximations (see README.md).
