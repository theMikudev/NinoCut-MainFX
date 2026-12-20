---
name: mainfx-glow
description: mainfx-glow usage notes for the NinoCut MainFX suite.
---

# Glow

Use `com.themikudev.mainfx.glow` for thresholded bloom. Key controls: `glow_based_on` Color|Alpha, `glow_threshold` 0..100%, `glow_radius` 0..100 px, `glow_intensity` 0..5, `composite_original` On Top|Behind|None, `glow_operation` Screen/Add/Lighten/Overlay/Soft Light/Multiply/Normal, `glow_colors` Original Colors|A & B Colors with `color_a`/`color_b`/`color_looping`/`color_loops`/`color_phase`/`midpoint`, and `glow_dimensions`. Presets: soft_bloom, neon_ab, glow_only.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0 / 1.8.0)
- **NinoCut SDK 1.8.0** scales the per-call image fuel budget to `min(2,000,000,000, 200,000,000 + source_pixels * 1024)` (1080x1080 = 1,394,393,600). Zero-sample passthroughs now pass full-frame HD, but the glow blur kernel still exceeds the scaled budget at full-frame.
- **Verified failures with SDK/CLI 1.8.0:** default `glow` and `soft_bloom` at 1080x1080 exhaust the 1.394B budget (MainFX issue #4, upstream NinoCut issue #20).
- Blur kernel: **5-tap** separable Gaussian per axis for layers <=10,000 pixels; **3-tap** per axis for larger layers (>10,000 pixels).
- SDK 1.7.0 verified maximum square layer at glow_radius 26, glow_intensity 1.1, glow_threshold 35: **144x144 ok; 160x160 fails** at 200M fuel. These maxima remain safe lower bounds under 1.8.0; for full-frame 1080x1080 groups use NinoCut's built-in `glow` on smaller leaf nodes/regions or reduce the padded region.
- `glow_dimensions` Horizontal or Vertical limits blur to one pass (cheaper). Output `rgba8`, dimensions same.
