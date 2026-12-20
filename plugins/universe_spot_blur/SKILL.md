---
name: mainfx-universe-spot-blur
description: mainfx-universe-spot-blur usage notes for the NinoCut MainFX suite.
---

# Spot Blur

Clean-room remake of Universe — Spot Blur (Blurs and Glows effect). Effect id `com.themikudev.mainfx.universe_spot_blur`.

## Key parameters
- `blur_size` 0..500 px (default 50; research compares 25 and 250), `shape` (Ellipse/Rectangle), `feather_size` 0..100 % (0 = hard edge), `position` vec2, `width`/`height` 1..200 % of frame, `angle` -180..180 deg, `invert` bool, `show_mask` bool (red preview tint).

## Presets
`soft_spotlight`, `hard_tile_blur`, `inverted_focus`, `rotated_diamond`, `letterbox_band`, `mask_preview`.

## Notes
- Clean-room from the public help-page description only. The vendor's eight bundled preset names and all numeric defaults/ranges are unpublished, so defaults and ranges here are clean-room choices; the eight vendor presets are approximated by six clean-room presets.
- Compact approximation: the blur is a fixed 9-tap cross+diagonal kernel with nearest sampling and a radius proportional to Blur Size (not a true Gaussian and not iterative), so large sizes look like ghosted copies of the source. Fuel: 9 RGBA taps per affected pixel (~36 source reads) plus 4 reads for the untouched branch; HD frames are comfortable but blur-size extremes are identical in cost.
