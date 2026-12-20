---
name: mainfx-universe-spectralicious
description: mainfx-universe-spectralicious usage notes for the NinoCut MainFX suite.
---

# Spectralicious

Clean-room remake of Universe — Spectralicious (catalog `fx-rg-universe-spectralicious`, Generators). Use `com.themikudev.mainfx.universe_spectralicious` to build a full-frame six-color spectrum, backdrop or footage grade from six control points.

## Key parameters
- Points: `point_01`..`point_06` (normalized vec2), `color_01`..`color_06`, `opacity_01`..`opacity_06` (0..100%).
- Spectrum: `master_spread` 1..500% (low = crisp expanded regions, high = soft diffusion), `lighten_blend`, `noise` 0..100%.
- Crop: `preview_crop`, `crop_01`, `crop_02`.
- Post: `post_saturation` 0..400%, `post_exposure` -8..4 EV.
- Output: `blend_mode` None|Normal|Multiply|Screen|Overlay|Soft Light|Add|Darken|Lighten, `opacity` 0..100%, `show_overlays`.

## Presets
`default`, `rainbow_dawn`, `neon_night`, `pastel_candy`, `sunset_film`, `lighten_prism`, `color_fields_crop`, `monochrome_amber`, `overlay_footage`, `three_color_trio`.

## Notes
- For a standalone opaque spectrrum backdrop keep Blend Mode None and Opacity 100; lower Opacity to let layers beneath show through. Use Soft Light/Overlay + Opacity 60-80 to grade footage.
- Enable `show_overlays` while placing points (white ring/crosshair markers with 1-6 pips above encode point numbers); always disable it for final renders.
- Set `opacity_0N` to 0 to remove a point from the blend (e.g. `three_color_trio`).
- Formulas, defaults and ranges are clean-room approximations; see README.md.
