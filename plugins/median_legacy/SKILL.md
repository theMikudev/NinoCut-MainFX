---
name: mainfx-median-legacy
description: mainfx-median-legacy usage notes for the NinoCut MainFX suite.
---

# Median (Legacy)

Use `com.themikudev.mainfx.median_legacy` for the obsolete After Effects Median (Legacy) noise/grain reduction with an optional alpha filter.

- Controls: `radius` int 0..6 (default 1, animatable; NinoCut cap) and `operate_on_alpha_channel` bool (default false).
- Sampling: 0 = identity; 1 = exact 3x3 (9 taps); 2 = exact 5x5 (25 taps); 3..6 = 5x5 grid at offsets {-r,-r/2,0,r/2,r} nearest-sampled, clamped at edges. At most 25 taps per pixel.
- Formula: per-channel median of straight RGB via exact Batcher odd-even merge networks. Alpha off: alpha preserved, RGB re-premultiplied. Alpha on: alpha median-filtered over the same taps, RGB median re-premultiplied by the filtered alpha.
- Differences from Median: adds `operate_on_alpha_channel` and defaults to radius 1 (Median defaults to radius 2 and preserves alpha). Adobe does not document further Legacy differences; NinoCut uses the same bounded sampler for both.
- Presets: `legacy_1`, `legacy_2`, `legacy_4`, `legacy_6`, `alpha_1`, `alpha_3`. No extra inputs; output rgba8 same dimensions.
