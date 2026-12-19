---
name: mainfx-gaussian-blur
description: mainfx-gaussian-blur usage notes for the NinoCut MainFX suite.
---

# Gaussian Blur

Use `com.themikudev.mainfx.gaussian_blur` for separable Gaussian blur on premultiplied RGBA (sigma = `blurriness / 2`, blurriness 0..30). `blur_dimensions` selects Horizontal and Vertical, Horizontal only (cheaper, single pass) or Vertical only; `repeat_edge_pixels` clamps out-of-range samples (true) or treats them as zero (false). Presets: soft_5, strong_20.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0)
- Host limit: **200,000,000 WASM fuel per image effect call**; it does **not** scale with resolution. Even a zero-sample passthrough fails above roughly 500k pixels (`invert` passes 800x450, fails 960x540), so **full-frame 1920x1080 or 1080x1080 cannot run for any plugin** under the current SDK. This is tracked upstream in NinoCut issue #11 (fuel scaling).
- **blurriness: 0** is a zero-sample early-out passthrough. It passes up to the host pixel-loop limit (verified 800x450 ok; 960x540/1080p fail due host fuel, not plugin sampling).
- Kernel: **5-tap** Gaussian per axis for layers with width*height <= 10,000 pixels; **3-tap** Gaussian per axis for larger layers (>10,000 pixels).
- Verified maximum square layer at blurriness 5, both axes, repeat edges on: **128x128 ok; 144x144 fails** at 200M fuel. Safe guidance: up to ~128x128 with the 3-tap path (up to ~96x96 with the 5-tap path); larger layers/full-frame HD require NinoCut's built-in `node effect add --type blur` or rendering smaller regions.
- Output format `rgba8`, dimensions same; alpha is blurred together with premultiplied RGB.
