---
name: mainfx-bcc-mosaic
description: mainfx-bcc-mosaic usage notes for the NinoCut MainFX suite.
---

# BCC+ Mosaic

Use `com.themikudev.mainfx.bcc_mosaic` to pixelate footage into square, rectangular, shifted, fitted or scrambled mosaic tiles with optional color pre-blur, blend mode and mix.

- `size` (px, 1..512, default 16) is the master cell size; `size_x` / `size_y` (0.25..4, default 1) are axis multipliers (`cell = size * size_x/y`).
- `scale_to_fit`: Off (default), Horizontal (whole number of cells spans the width; height scales along), Vertical (whole number of cells spans the height; width scales along). `horizontal` / `vertical` (0..512 px, 0 = auto) override the opposite axis when Scale to Fit is Vertical / Horizontal.
- `shift_x` / `shift_y` (-512..512 px) move the grid; `scramble` (0..100%) + `scramble_seed` (int 0..9999) deterministically jitter each cell's sampling point.
- `color_smoothness` (px, 0..64, default 0): <= 0.5 = one nearest tap per cell; > 0.5 = 3-tap diagonal average (center 0.5, taps at ±`color_smoothness/2` px along the main diagonal, 0.25 each) for softer cell colors.
- `blend_mode`: Normal (default), Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference. `mix_with_original`: 0 = full mosaic, 100 = original. `gpu_rendering` is a parity-only no-op.
- Presets: `classic_mosaic`, `soft_pixelate`, `fit_horizontal`, `fit_vertical`, `wide_tiles`, `tall_tiles`, `shifted_grid`, `scrambled_mosaic`, `overlay_blend`, `fine_mosaic`, `half_mix`.
- Fuel: single shader, no passes/loops, nearest taps only: 4 source fetches per pixel when `color_smoothness` <= 0.5, 12 fetches when > 0.5 (3 taps x 4 channels), plus 2 2-arg `hash2` calls when scramble > 0. Verified OK at 64x64 and 512x288; fails the 2B fuel cap at 1920x1080 (~2,000-2,900 fuel/px). See README for details.
- Output: premultiplied RGBA8 at source dimensions. Clean-room approximation, not pixel-identical to Continuum.
