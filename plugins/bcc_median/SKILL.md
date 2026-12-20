---
name: mainfx-bcc-median
description: mainfx-bcc-median usage notes for the NinoCut MainFX suite.
---

# BCC Median

Use `com.themikudev.mainfx.bcc_median` for smeary painterly smoothing, directional brush-like medians and salt-and-pepper noise removal with Continuum BCC Median controls (BCC Art Looks).

## Key parameters
- `mode` Pixel Selected by Channel | Selected Channel Only | RGBA Separately | Most Common Pixel (default Pixel Selected by Channel); `channel` Luminance | Lightness | Brightness | Hue | Saturation | Alpha | Red | Green | Blue (default Luminance).
- `preserve_alpha` bool (default true); `median_length` / `median_width` 1..64 px (default 9 / 9); `median_angle` -180..180 deg; `enable_fractional` bool (default false: rounded nearest taps; true: bilinear fractional taps).
- `median_level` 0..100 (default 100; 0 = identity early-out); `softness` 0..100 (default 0; blends the 5th order statistic toward mean of 4th and 6th); `compositing` None | Under | Over | Apply Modes (default Over); `mix_with_original` 0..100.
- Output rgba8, source dimensions.

## Presets
`default_painterly`, `salt_pepper_rgba`, `directional_brush`, `poster_blocks`, `hue_brush`, `soft_matte_under`, `fine_denoise`, `apply_outliers`.

## Notes
- Fuel bound: the neighborhood is always a rotated 3x3 grid of exactly 9 taps (spacing Length/2, Width/2), with exact 28-comparator sorting networks and no loops or buffers. Enable Fractional uses bilinear taps (4x cost of nearest), so prefer it off for heavy sequences.
- Under compositing only shows through transparent regions with opaque sources; use Over or Apply Modes for regular footage. Clean-room approximations (softness formula, Most Common 4x4x4 bins, Apply Modes weight, Under compositing) are documented in README.md. Omitted shared controls: GPU Rendering, PixelChooser/Mocha, Compare Mode.
