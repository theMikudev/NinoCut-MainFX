---
name: mainfx-universe-fractal-background
description: mainfx-universe-fractal-background usage notes for the NinoCut MainFX suite.
---

# Fractal Background

Clean-room remake of Universe — Fractal Background (catalog `fx-rg-universe-fractal-background`, Generators). Use `com.themikudev.mainfx.universe_fractal_background` to generate seamlessly looping, colorful fractal backdrops, title plates and lower-third bands.

## Key parameters
- Loop & transform: `loop_duration` (frames, seamless loop), `animation_speed`, `scale` (20..500), `angle` + `rotations` (degrees), `aspect` (0.05..10), `scroll_x`, `scroll_y`.
- Noise: `fractal_type` Billowed|Ridged|Perlin|Cellular|Warp|IQ, `complexity` 1..10 (clamped to 8 octaves), `invert`, `contrast` 0..8, `brightness` -100..100, `blur_horizontal`, `blur_vertical`.
- Color Map: `color_dark`, `color_mid`, `color_light`.
- Text Area: `text_area_preset` None|Hard Backdrop|Soft Fuzz|Lower Third, `height`, `feather`, `opacity`, `color` (outside veil), `vertical_offset`, `horizontal_offset`, `shape` Rectangular|Elliptical, `mask_invert`, `cutout`, `point_a`, `point_b`.
- Composite: `blend_mode` Normal|Multiply|Screen|Overlay|Soft Light|Add|Darken|Lighten, `blend_with_original` (0 = background only, 100 = original only).

## Presets
`default`, `neon_dusk`, `solar_ridges`, `cellular_lagoon`, `warp_aurora`, `iq_plasma`, `hard_backdrop_title`, `soft_fuzz_lower_third`, `lower_third_cutout`, `footage_overlay`.

## Notes
- For a pure opaque background use Blend Mode Normal and Blend with Original 0 (defaults) with Text Area Preset None.
- Use `cutout` with Lower Third/Hard Backdrop to punch a pattern band over footage; with blend_with_original 0 the revealed area shows the original layer.
- Animate `angle`, `scale` or `brightness` for slow-motion loops; loop seam is exact at frame = loop_duration / animation_speed.
- Noise math, palettes, defaults and Text Area math are clean-room approximations; see README.md.
