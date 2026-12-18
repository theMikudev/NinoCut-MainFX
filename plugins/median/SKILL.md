---
name: mainfx-median
description: mainfx-median usage notes for the NinoCut MainFX suite.
---

# Median

Use `com.themikudev.mainfx.median` for noise reduction and painterly smoothing (After Effects Median, Noise & Grain).

- Control: `radius` int 0..6 (default 2, animatable). NinoCut caps radius at 6 for bounded fuel: at most 25 sampled taps per pixel.
- Sampling: 0 = identity; 1 = exact 3x3 (9 taps); 2 = exact 5x5 (25 taps); 3..6 = 5x5 grid at offsets {-r,-r/2,0,r/2,r} nearest-sampled and clamped at edges.
- Formula: per-channel median of straight RGB (premul tap / tap alpha), alpha preserved, RGB re-premultiplied. Exact Batcher odd-even merge sorting networks per channel; no median approximation beyond the 5x5 grid for radius > 2.
- Differences from Median (Legacy): Median preserves alpha and does not offer an alpha toggle; Legacy adds `operate_on_alpha_channel` and defaults to radius 1.
- Presets: `radius_1`, `radius_2`, `radius_3`, `radius_4`, `radius_6`. No extra inputs; output rgba8 same dimensions.
