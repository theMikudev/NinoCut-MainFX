---
name: mainfx-sapphire-halftonerings
description: mainfx-sapphire-halftonerings usage notes for the NinoCut MainFX suite.
---

# HalfToneRings

Use `com.themikudev.mainfx.sapphire_halftonerings` for a duotone halftone look built from repeating concentric rings.

- `center`: `Black` (default, dark rings on bright paper) | `White` (bright rings on dark paper). With Black, paper is `color1` and rings are `color0`; with White the roles swap.
- `rings_frequency` (default 20, 0..500) sets tiles across the short side; `rings_angle` (-360..360 deg) rotates the grid; `rings_rel_width` (0.01..8) stretches tiles/rings wider (>1) or taller (<1).
- `ring_number` (int 1..32, default 2) packs concentric rings into each tile; `ring_phase` (-100..100 cycles) shifts rings in/out; `rings_sharpness` (-1..100, default 2) sharpens when positive and softens when negative; `rings_lighten` (-2..2) lightens the pattern.
- `smooth_source` (0..100 frame fraction, default 0) pre-blurs with a 5-tap cross for steadier ring shapes; `rings_shift` (vec2 frame fractions) translates the pattern.
- `opacity`: `Normal` | `All Opaque` | `As Premult`. Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (white = rings, black = source; `mask_use` Luma|Alpha, `blur_mask` px sigma, `invert_mask`). Missing mask = effect everywhere.
- Presets: black_rings_default, white_rings_dark, fine_target, fat_torus, soft_vinyl, two_tone_pop.
- Limits: 2 passes (mask + shader), 1 analytic ring evaluation per pixel, optional 5-tap Smooth Source; clean-room approximation of Sapphire's undocumented ring screener.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_halftonerings --effect-preset black_rings_default`.
