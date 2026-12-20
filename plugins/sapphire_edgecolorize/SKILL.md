---
name: mainfx-sapphire-edgecolorize
description: mainfx-sapphire-edgecolorize usage notes for the NinoCut MainFX suite.
---

# EdgeColorize

Use `com.themikudev.mainfx.sapphire_edgecolorize` (Sapphire 2027 EdgeColorize, clean-room remake) to colour edges by the direction they face.

- **Main:** `edge_smooth` (0..4, default 0.0224 = fraction of min(W,H); reach `d = max(1, 1 + edge_smooth * min(W,H))` px), `subpixel_smooth` (default true: fractional bilinear reach; false: rounded reach + nearest taps).
- **Appearance:** `brightness` (0..10, default 1) scales edge colour; `rotate_colors` (-360..360 deg, default 0; positive rotates palette clockwise, Top colour moves toward right-facing edges).
- **Colors:** `top` [1,0.85,0.5], `right` [0,0.1,0.5], `bottom` [0.3,0.3,0.3], `left` [0.5,0,0] are blended by edge gradient direction; `background` ([0,0,0] default) is added beneath edge colour. Flat pixels output Background.
- **Opacity:** Normal (default: straight detection, output premultiplied by source alpha), All Opaque (alpha 1), As Premult (stored RGB detection, result clamped to alpha).
- **Mask:** enable `use_mask` and pass `--effect-input mask=<image>`; `mask_use` Luma/Alpha, `blur_mask` (0.05 * min(W,H), 0..4, 5-tap cross), `invert_mask`; white = effect, black = source. With use_mask on and no mask, output stays source unless inverted.
- **Presets:** `default_direction_colors`, `neon_direction_pop`, `rotated_palette_90`, `pastel_over_charcoal`, `thin_crisp_edges`, `soft_warm_glow`, `masked_alpha_edges` (needs mask input).
- **Limits:** RGBA8 premultiplied, same dimensions. Clean-room 4-tap diagonal luminance stencil (not a Gaussian/Sobel match); additive Background; caps edge_smooth/blur_mask 0..4, brightness 0..10. No Mocha/OCIO/host widgets. Fuel: 12 RGB reads + up to 4 alpha reads, optional mask 5/15 reads; no loops, under SDK 1.8.0 fuel.
