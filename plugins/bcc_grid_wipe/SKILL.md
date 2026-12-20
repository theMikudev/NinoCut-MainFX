---
name: mainfx-bcc-grid-wipe
description: mainfx-bcc-grid-wipe usage notes for the NinoCut MainFX suite.
---

# BCC Grid Wipe

Use `com.themikudev.mainfx.bcc_grid_wipe` for a clean-room BCC cross-hatched grid wipe that opens cross-shaped holes inside grid cells and orders them outward from Center. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; 0 = source, 100 = `to`, exact endpoints early-out); `center` vec2 [0.5,0.5]; `tiles` int 2..64 (default 10, cells along longer frame side); `rotation` -360..360 degrees; `spread` 0..100% (default 80, outward radial ordering); `softness` 0..100% (default 10).
- Animation Tuning: `ease_in` / `ease_out` 0..100% (default 0): quadratic ease blends on completion.
- Drop Shadow Group: `drop_shadow_on` (default false), `drop_shadow_color` #000000, `drop_shadow_strength` 0..100% (default 50), `drop_shadow_direction` -360..360 degrees (default 45; 0 right, 90 down), `drop_shadow_distance` 0..500 px (default 8), `drop_shadow_softness` 0..200 px (default 12).

## Presets
`cross_hatch_half`, `fine_grid_quarter`, `rotated_cross`, `shadowed_grid`, `eased_center`, `full`.

## Notes
- Single pass, no loops/noise; active path uses direct arithmetic, optional closed-form shadow coverage (no extra image taps), and up to 4 nearest `to` taps only where reveal mask is nonzero. 0/100 completion are raw source/to early-outs that bypass shadow.
- Clean-room approximation: within each cell `q=min(|fx|,|fy|)` opens as a cross; threshold `(q + r*spread)/(1+spread)` orders cells outward from Center. Drop shadow re-evaluates coverage at the offset point rather than blurring; Softness approximates defocus in pixel-derived threshold units. Details in README.md.
