---
name: mainfx-sapphire-median
description: mainfx-sapphire-median usage notes for the NinoCut MainFX suite.
---

# Median

Use `com.themikudev.mainfx.sapphire_median` (clean-room Sapphire 2027 S_Median remake) to remove isolated spots/noise with a per-channel median filter.

- `mode`: `Median` (default; same window for every channel) or `MedianChannels` (per-channel `red_rel_size_x/y`, `green_rel_size_x/y`, `blue_rel_size_x/y`, `alpha_rel_size_x/y`, each 0..2, default 1; 0 = that axis collapses to 1 tap).
- `size` (default 1, 0.1..40 px half-width) x `size_rel_x`/`size_rel_y` (0.1..5). `subpixel` default false (nearest + integer radius); true enables bilinear fractional taps for smooth animation. Radius 1 = exact 3x3 (9 taps); larger radii (including radius 2 = 5x5 window) use a sparse 3x3 grid spanning the window at offsets -radius, 0, +radius per axis (clean-room fuel-bounded approximation).
- Straight RGB is median-filtered (unpremultiplied taps), alpha is median-filtered separately, then RGB is re-premultiplied by the filtered alpha.
- Optional mask input: pass `--effect-input mask=<image>` AND set `use_mask` true (default false = Mask None). White = median result, black = source. `mask_use` Luma (default) or Alpha; `invert_mask` flips; `blur_mask` Gaussian sigma px (default 0.05, 5-tap separable, capped 100).
- Presets: `noise_3x3`, `noise_5x5`, `spot_removal_7`, `subpixel_soft`, `wide_painterly`, `aniso_rgb_stretch`, `alpha_only_smooth`, `masked_luma_5x5` (needs mask input).
- Fuel: all sizes use at most 9 taps/channel and pass default + all presets at 64x64 on CLI 1.8.0; large frames/regions remain fuel-limited (sampling medians), so prefer small regions/layers. See README for caps and approximations.
