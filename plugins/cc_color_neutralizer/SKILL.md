---
name: mainfx-cc-color-neutralizer
description: mainfx-cc-color-neutralizer usage notes for the NinoCut MainFX suite.
---

# CC Color Neutralizer

Use `com.themikudev.mainfx.cc_color_neutralizer` to remove color casts separately from shadows, midtones and highlights while preserving lightness. Three linked pairs: `shadows_unbalance`/`midtones_unbalance`/`highlights_unbalance` color pickers (neutral #808080; picking a tint removes it via zero-luma correction) and `shadows_r/g/b`, `midtones_r/g/b`, `highlights_r/g/b` additive sliders (-100..100%). `pinning` 0..100 keeps black/white pinned; `black_point`/`white_point` (0..1) redefine the zone range; `blend_with_original` 0..100 (100 = original). `view` = Final Result, View Correction B to W, or View Correction Stair (opaque diagnostics). Presets: neutralize_blue_shadows, neutralize_warm_highlights, cool_shadows_warm_highlights, pinned_green_cast, view_curves, view_stair, points_midtones.
