---
name: mainfx-bcc-color-paste
description: BCC+ Color Paste (bcc_color_paste) usage notes for the NinoCut MainFX suite.
---

# BCC+ Color Paste

Use `com.themikudev.mainfx.bcc_color_paste` - Treats the source layer as a foreground, derives its luminance, tints it with `color`, and pastes that colored foreground over the optional `background` input (or transparency when omitted). Coverage = luminance * foreground alpha (optional) * `opacity`; `mix_with_original` blends back toward the source.

## Quick use

- Presets: `neutral_luma_paste`, `warm_paste`, `cool_steel_paste`, `gold_screen`, `half_opacity_average`, `soft_mix_original`.
- Params: `opacity`, `color`, `luminance_mode`, `respect_alpha`, `mix_with_original`, `gpu_rendering`.
- Input: `background` (background, optional; `--effect-input background=<image>`). Output: `rgba8`, dimensions `same`, premultiplied RGBA.

## Notes

- `luminance_mode`: Rec.709 Luma (default, 0.2126R + 0.7152G + 0.0722B), Average RGB, or Max RGB on unpremultiplied straight foreground RGB.
- Pasting: `coverage = clamp(luma * (respect_alpha ? source_alpha : 1) * opacity/100, 0, 1)`; pasted premultiplied RGB = `color` * coverage, alpha = coverage. Bright foreground areas paste strongly, dark areas weakly; hue comes entirely from `color`.
- With `background` input: premultiplied `over` composite (nearest sampled), output alpha = `coverage + bg_alpha*(1 - coverage)`. Without background: pasted foreground over transparency. `opacity` 0 leaves only the background (or transparent), then `mix_with_original` applies.
- `mix_with_original` mixes the final result (RGB and alpha) toward the original premultiplied source (100 = original untouched). `gpu_rendering` is compatibility-only.
- Clean-room approximation: gamma-encoded Rec.709 luminance, tinted luminance silhouette over background; vendor internal math is undocumented. `luminance_mode`, `respect_alpha`, `mix_with_original` and `background` are NinoCut practical extensions. Fuel: single shader, ≤ 6 taps per pixel, no passes/loops.
