---
name: mainfx-universe-quantum
description: mainfx-universe-quantum usage notes for the NinoCut MainFX suite.
---

# Quantum

Clean-room remake of Universe — Quantum (Blurs and Glows effect). Effect id `com.themikudev.mainfx.universe_quantum`.

## Key parameters
- Main: `position` vec2 (default [0.5,0.5]), `input_channel` (Alpha/Luminance/Lightness/Red/Green/Blue, default Alpha), `threshold` 0..100, `threshold_softness` 0..100, `threshold_blur` 0..100, `streak_length` -100..100, `boost_light` 0..100.
- Glow 1/2/3 (groups `Glow 1`, `Glow 2`, `Glow 3`): `glowN_enable`, `glowN_length` 0..100, `glowN_intensity` 0..100, `glowN_highlights`/`glowN_midtones`/`glowN_shadows` colors.
- Shimmer: `shimmer_amount` 0..100, `shimmer_scale` 0.1..20, `shimmer_complexity` 1..5, `shimmer_speed` 0..400, `shimmer_loop` 0.05..30 s.
- Post Glow: `postglow_threshold` 0..100, `postglow_mix` 0..100, `postglow_radius` 0..100, `inner_radius` 0..100, `inner_mix` 0..100, `inner_color`.
- Mask: `use_mask`, `show_masked_area`, `mask_shape` (Elliptical/Rectangular), `mask_position` vec2, `mask_width`/`mask_height` 0..200 %, `link_width_height`, `mask_rotation` -360..360, `mask_feather` 0..100, `invert_mask`.
- Composite: `quantum_opacity` 0..100, `source_opacity` 0..100, `blend_mode` (Screen/Add/Normal/Lighten/Overlay, default Screen).

## Presets
`blue_hyperstreak`, `magenta_warp`, `luminous_title`, `reverse_amber`, `masked_halo`, `inverted_soft_trail`.

## Notes
- Clean-room from the public help-page description only. Undocumented defaults/ranges (positions, thresholds, glow lengths/intensities, color swatches, shimmer values, mask values) and the vendor's Color Map preset names are approximated with documented defaults; five standard Blend Modes are offered because the vendor list is unpublished.
- Tap budget: 6 streak emission taps + 2 post-glow taps + 1 inner-glow tap = 9 nearest samples of the source, plus the source pixel itself. Every emission sample evaluates the Input Channel (up to 4 source reads), so fuel use is higher than the raw tap count. HD frames are near the default fuel budget; prefer disabling unused glows or using lower resolutions for heavy parameter combinations.
