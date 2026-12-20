---
name: mainfx-sapphire-halftone
description: mainfx-sapphire-halftone usage notes for the NinoCut MainFX suite.
---

# HalfTone

Use `com.themikudev.mainfx.sapphire_halftone` for a black-and-white halftone dot rendition of a clip.

- `dots`: `Black` (default, dark dots on bright paper) | `White` (bright dots on dark paper). With Black, paper is `color1` and dots are `color0`; with White the roles swap.
- `dots_frequency` (default 50, 0..500) sets cells across the short side (higher = finer); `dots_angle` (-360..360 deg) rotates the screen; `dots_rel_width` (0.01..8) stretches dots wider (>1) or taller (<1).
- `dots_sharpness` (0..100, default 4) hardens dot edges; `dots_lighten` (-2..2) lightens the pattern (fewer black dots or more white dots).
- `smooth_source` (0..100 frame fraction, default 0) pre-blurs with a 5-tap cross so dots stay round on detailed footage; `dots_shift` (vec2 frame fractions) translates the grid.
- `opacity`: `Normal` (preserve alpha) | `All Opaque` | `As Premult`.
- Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (white = halftone, black = source; `mask_use` Luma|Alpha, `blur_mask` 0..100 px, `invert_mask`). A missing mask applies the effect everywhere.
- Presets: newsprint_bw, white_chalk_dots, coarse_comic, fine_engraving, soft_news, high_contrast.
- Limits: 2 passes (mask + shader), 1 dot evaluation per pixel, optional 5-tap Smooth Source; clean-room analytic dot approximation of Sapphire's undocumented screener.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_halftone --effect-preset newsprint_bw`.
