---
name: mainfx-bcc-mixed-colors
description: mainfx-bcc-mixed-colors usage notes for the NinoCut MainFX suite.
---

# BCC Mixed Colors

Use `com.themikudev.mainfx.bcc_mixed_colors` to generate a procedural color-noise map of distinct mixed color patches and composite it over footage.

Key controls:
- Pattern: `offset` vec2 (pattern tiles), `scale_x`/`scale_y` 0.05..8 with `lock_to_scale_x` (default true), `rotation` -180..180 degrees.
- Look: `brightness` -100..100, `contrast` 0..400 (100 neutral), `red_balance`/`green_balance`/`blue_balance` 0..200, `detail` 0..100 (boundary jaggedness, 1..4 octaves + warp), `coarseness` 0..100 (patch count/size), `mutation` 0..100 (Z-axis evolution).
- Compositing: `opacity` 0..100, `apply_mode` (Normal, Add, Screen, Multiply, Overlay, Darken, Lighten, Soft Light, Hard Light, Difference; default Overlay), `apply_mix` 0..100 (0 = Apply Mode has no effect / Normal layer only), `source_alpha` bool (default true = mask by source alpha and preserve it).
- For a pure full-frame color-noise generator use `apply_mode` = "Normal", `opacity` = 100, `source_alpha` = false (or preset `color_noise_map`).
- Presets: `color_noise_map`, `camouflage_patches`, `marble_flow`, `neon_mutation`, `tiny_tiles`, `soft_color_wash`.
- Animate `mutation` for evolving color patches, `offset` for panning, `rotation`/`scale_x`/`scale_y` for motion. All noise is deterministic (no ambient clock).
- Clean-room note: 3D fbm color fields quantized per channel into mixed patches; octaves capped 1..4; domain warp skipped at detail 0; opacity 0 and masked transparent pixels early-out. Formula and approximations in README.md.
