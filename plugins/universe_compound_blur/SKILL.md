---
name: mainfx-universe-compound-blur
description: mainfx-universe-compound-blur usage notes for the NinoCut MainFX suite.
---

# Compound Blur

Clean-room remake of Universe - Compound Blur (catalog `fx-rg-universe-compound-blur`, Blurs and Glows). Use `com.themikudev.mainfx.universe_compound_blur` to blur pixels according to the luminance of a guiding layer (smudges, heat haze, depth-like focus pulls).

## Inputs and output
- Implicit `source`; optional `blur_map` (role `map`) via `--effect-input blur_map=map.png`. Without a map, source luminance drives the blur.
- Output `rgba8`, same dimensions; premultiplied RGBA8.

## Key parameters
- Driver: `maximum_blur_size` 0..500 px (default 50; step = 0.25*size*shaped, std ~= step), `quality` 1..10 (default 2; higher spreads blur into mid-tones more evenly), `apply_linear` (works in Rec.709 linear, output stays linear).
- `blur_channels`: RGB (default), Red, Green, Blue, Alpha, HSL, Hue, Saturation, Lightness.
- Mask Controls: `soften_mask` px (5-tap cross), `mask_channel` Luma/Red/Green/Blue/Alpha (from blur_map, else source), `mask_scale` 0..800%, `mask_position` vec2, `invert_mask`, `show_mask` (matte preview).
- Finish: `blend_mode` (Normal, Add, Screen, Multiply, Overlay, Soft Light, Lighten, Darken) and `opacity` 0..100%.

## Presets
`lightness` (Lightness channel, size 50, quality 4), `soft_15`, `medium_50`, `strong_500`, `hue_linear`, `masked_center`.

## Clean-room notes
- Bright pixels of `blur_map` produce more blur; dark pixels less. Attach a noise/gradient image as `blur_map` and animate `maximum_blur_size`, `mask_position` or `opacity` for evolving smudges.
- Kernel: two separable 5-tap passes (weights 0.06/0.24/0.40/0.24/0.06) at k*step; step < 0.01 px copies. Quality shapes the driver curve, not the tap count. Defaults, kernel, HSL math, blend list and presets are clean-room choices; see README.md.
