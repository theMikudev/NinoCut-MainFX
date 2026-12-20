---
name: mainfx-bcc-grain
description: mainfx-bcc-grain usage notes for the NinoCut MainFX suite.
---

# BCC+ Grain

Use `com.themikudev.mainfx.bcc_grain` to add procedural RGB or monochrome film grain with hard/soft character and tonal control.

## Key parameters (all in "Effect controls")
- `monochrome` (default false): one shared noise value; only Red Size, Red Amount and Softness are read.
- `size` 0.25..8 px (default 1.5): master grain cell size.
- `red_size` / `green_size` / `blue_size` 0.25..4x (default 1): per-channel size multipliers (green/blue ignored in monochrome).
- `red_amount` / `green_amount` / `blue_amount` 0..200% (default 50).
- `softness` 0..1 (default 0.25): 0 = hard lattice grain, 1 = soft clumps.
- `response_position` 0..100% (default 0), `response_range` 0..100% (default 80), `response_minimum` 0..100% (default 10): luminance window controlling where grain appears.
- `animate` (default true) re-seeds grain every frame; `random_seed` 0..10000.
- `mix_with_original` 0..100%; `gpu_rendering` is a parity no-op.

## Presets
`classic_35mm`, `fine_16mm`, `heavy_8mm`, `rgb_video_grain`, `mono_soft`, `clean_highlights`.

## Notes
- Single pass, procedural, 4 taps per channel, source-sized RGBA8 output, premultiplied alpha preserved.
- Early-out: all channel amounts 0 or `mix_with_original = 100` returns the source untouched.
- Hash-based value-noise approximation; ranges/defaults are documented clean-room choices (see README.md).
