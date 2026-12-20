---
name: mainfx-gaussian-blur
description: mainfx-gaussian-blur usage notes for the NinoCut MainFX suite.
---

# Gaussian Blur

Use `com.themikudev.mainfx.gaussian_blur` for separable Gaussian blur on premultiplied RGBA (sigma = `blurriness / 2`, blurriness 0..30). `blur_dimensions` selects Horizontal and Vertical, Horizontal only (cheaper, single pass) or Vertical only; `repeat_edge_pixels` clamps out-of-range samples (true) or treats them as zero (false). Presets: soft_5, strong_20.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1920x1080 = 2,000,000,000; 1080x1080 = 1,394,393,600; 320x320 = 304,857,600). Zero-sample passthroughs (`blurriness: 0`, `invert`) now pass full-frame 1920x1080.
- **Sampling kernels remain fuel-limited under 1.8.0:** verified failures with SDK/CLI 1.8.0: default blurriness 10 at 1920x1080 (budget 2B) and `strong_20` at 320x320 (budget 304.9M). Multitap RGBA sampling costs more than the scaled 1024 fuel/px (upstream NinoCut issue #20; MainFX issue #3).
- **blurriness: 0** is a zero-sample early-out passthrough (passes full-frame 1920x1080 under 1.8.0).
- Kernel: **5-tap** Gaussian per axis for layers with width*height <= 10,000 pixels; **3-tap** Gaussian per axis for larger layers (>10,000 pixels).
- SDK 1.7.0 verified maximum square layer at blurriness 5, both axes, repeat edges on: **128x128 ok; 144x144 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0 (which only raises the budget); for larger/HD layers use NinoCut's built-in `node effect add --type blur` or render smaller regions. Re-measure for exact 1.8.0 boundaries if needed.
- Output format `rgba8`, dimensions same; alpha is blurred together with premultiplied RGB.
