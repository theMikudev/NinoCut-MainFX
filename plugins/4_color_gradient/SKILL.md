---
name: mainfx-4-color-gradient
description: mainfx-4-color-gradient usage notes for the NinoCut MainFX suite.
---

# 4-Color Gradient

Use `com.themikudev.mainfx.4_color_gradient` for full-frame four-color gradient fields, animated color blobs, or gradient overlays blended onto footage.

Key controls:
- `point1_position`..`point4_position` (normalized vec2, 0..1 of layer) and `point1_color`..`point4_color`; defaults are the four corners red/yellow/green/blue.
- `blend` 0..100 (default 50): higher = more gradual transitions (Shepard exponent 3.0 -> 1.0).
- `jitter` 0..100 (default 0): small deterministic dither that reduces banding.
- `opacity` 0..100 (default 100) scales the gradient by source alpha (layer opacity).
- `blending_mode`: None (gradient only), Normal, Add, Screen, Multiply, Overlay, Darken, Lighten.

Presets: `classic_four_color`, `sunset_bloom`, `neon_quad_screen`, `soft_pastel_normal`, `emerald_multiply`.

Tips:
- Animate point positions and colors with keyframes for drifting plasma-like gradients.
- Use `Screen` or `Add` with opacity 40-85 to tint footage; use `Multiply` for colored shadows.
- Output is RGBA8 premultiplied at source dimensions; the gradient alpha is `opacity * source_alpha`.
