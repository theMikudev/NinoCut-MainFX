---
name: mainfx-bcc-cross-melt
description: mainfx-bcc-cross-melt usage notes for the NinoCut MainFX suite.
---

# BCC Cross Melt

Use `com.themikudev.mainfx.bcc_cross_melt` for a clean-room BCC Cross Melt transition: underlying dissolve warped by a channel-driven displacement map, bounded 5-tap blur and Distant/Point surface lighting. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass everything).
- Displacement: `displacement_channel` Luma | Red | Green | Blue (default Luma); `smoothness` 0..100% (default 50); `displace_amount` 0..200 px (default 48, clean-room extension).
- Blur: `blur_amount` 0..100 px (default 16, clean-room extension); `blur_duration` 0..100% (default 100, centered active window).
- Light: `light_on` bool (default true); `light_type` Distant | Point (default Distant); `elevation` 0..90 degrees (default 45); `direction` -180..180 degrees (default 45, Distant azimuth); `light_start` / `light_end` vec2 defaults [0.15, 0.25] / [0.85, 0.75]; `light_position_animation` 0..100% (default 100); `light_color` #ffffff; `diffuse` 0..200% (default 100); `specular` 0..200% (default 60); `specular_spread` 0..100% (default 50); `metallic` 0..100% (default 20).
- Animation Tuning: `ease_in`, `ease_mid`, `ease_out` 0..100% (default 0); `blur_duration` and `dissolve_duration` 0..100% (default 100).

## Presets
`dreamy_melt`, `liquid_distant`, `point_glint`, `soft_dissolve_blur`, `breaks_mid`, `full`.

## Notes
- Single pass, no loops/passes; nearest sampling only. Worst case 22 nearest RGBA taps per pixel (center, 4 map neighbors, optional displaced tap, optional 5-tap cross blur). Blur is skipped below 0.5 px radius; unmoved displacement reuses the center. Early-outs 0/1 skip all taps. Constant per-pixel fuel.
- Clean-room approximations: map smoothing, diagonal displacement, 5-tap blur, gradient normals, ambient 0.35, lighting formulas and point-light height are MainFX choices; `displace_amount` and `blur_amount` are extensions; View Ease Curve and shared host controls are omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_cross_melt --effect-preset dreamy_melt --effect-params '{"completion":50}' --effect-input to=shot2.png`.
