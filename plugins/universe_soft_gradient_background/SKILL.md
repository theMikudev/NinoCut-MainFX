---
name: mainfx-universe-soft-gradient-background
description: mainfx-universe-soft-gradient-background usage notes for the NinoCut MainFX suite.
---

# Soft Gradient Background

Clean-room remake of Universe — Soft Gradient Background (catalog `fx-rg-universe-soft-gradient-background`, Generators). Use `com.themikudev.mainfx.universe_soft_gradient_background` to generate looping gradient backdrops from seamless fractal noise or processed source footage, with a four-color linear/radial gradient map, procedural textures and vignette.

## Key parameters
- Source Image: `source_image` Fractal Noise (default) or Source; Source Adjust: `source_blur`, `saturation`, `exposure`.
- Fractal Noise: `loop_duration` frames (default 90; seamless loop), `scale` (default 8, higher zooms out), `rotate`, `brightness`, `contrast` (default 0.5), `noise_aspect` (default 100), `animation_speed`, `complexity` 1..10 (clamped to 8 octaves), `invert`.
- Color Map: `gradient_type` Linear|Radial, `gradient_center` vec2, `gradient_scale`, colors `highlight`/`mid_high`/`mid_low`/`shadow`, `mid_high_adjust` (50), `mid_low_adjust` (35; inverted order creates a hard edge), `blend_mode` (Normal, Multiply, Screen, Overlay, Soft Light default, Add, Darken, Lighten), `color_mix` 0..100%.
- Texture: `texture` None|Texture 1..6 (clouds, grain, streaks, mosaic, painted strokes, linen), `texture_scale`, `texture_center`, `texture_opacity`, `texture_contrast`, `texture_blur`, `texture_colorize`, `texture_blend_mode`. Mask: `enable_mask` (default on, edge-biased), `mask_scale` 0..2000%, `mask_center`, `texture_aspect` 0..10, `texture_falloff`.
- Vignette: `vignette_center`, `vignette_radius`, `vignette_aspect` (default 0.8), `vignette_falloff`, `vignette_strength`, `vignette_color`. Finish: `post_contrast` -4..4.

## Presets
`pastel_default`, `sunset_backdrop`, `ocean_mist`, `clean_linear_pastel`, `textured_linen`, `edge_grunge`, `source_footage_grade`, `vogue_vignette`, `invert_hard_edge`, `blue_gold_linear`.

## Notes
- Output is opaque source-sized RGBA8 (a = 1); no optional image inputs.
- For title backdrops use Normal + Color Mix 100 (clean gradient); for organic backdrops keep Soft Light or Overlay + Color Mix ~90–100 with Fractal Noise. Source mode drives the gradient with footage luma.
- Palette, blend list, texture patterns and all undocumented defaults are clean-room choices; see README.md.
