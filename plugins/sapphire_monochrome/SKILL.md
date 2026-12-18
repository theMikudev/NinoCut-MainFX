---
name: mainfx-sapphire-monochrome
description: mainfx-sapphire-monochrome usage notes for the NinoCut MainFX suite.
---

# Monochrome

Use `com.themikudev.mainfx.sapphire_monochrome` to turn color footage into black-and-white with custom red/green/blue channel weights (Sapphire Monochrome-style lens-filter simulation).

- Weights (`weight_red` 0.3, `weight_green` 0.5, `weight_blue` 0.2; range -1..1) are normalized to sum to 1. Set `weight_red` 1 and green/blue 0 for a red-filter look that darkens blue sky; use the `green_filter` or `blue_filter` presets for the other primaries.
- `brightness` (default 1, 0..10) scales the result; `mix_with_source` (0..1) blends back toward the original color (0 = full mono, 1 = original).
- Optional mask: set `use_mask` true and pass `--effect-input mask=mask.png`; white mask areas get the monochrome result, black areas keep the source. `mask_use` selects Luma (default) or Alpha; `blur_mask` (default 0.05, 0..100 px Gaussian sigma; <= 0.05 = no blur) softens the mask with a 3-tap separable Gaussian (effective sigma ~0.94 x blur_mask); `invert_mask` swaps inside/outside.
- Presets: `classic`, `red_filter`, `green_filter`, `blue_filter`, `bright_clean`, `soft_mix`, `masked_luma`, `inverted_alpha_mask`.
- Example: `--effect-preset red_filter` or `--effect-params {"weight_red":1,"weight_green":0,"weight_blue":0,"brightness":1.1}`.
- Alpha is preserved; RGB is re-premultiplied by the unchanged source alpha. Output is RGBA8 (premultiplied).
