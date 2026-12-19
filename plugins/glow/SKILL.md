---
name: mainfx-glow
description: mainfx-glow usage notes for the NinoCut MainFX suite.
---

# Glow

Use `com.themikudev.mainfx.glow` for thresholded bloom. Key controls: `glow_based_on` Color|Alpha, `glow_threshold` 0..100%, `glow_radius` 0..100 px, `glow_intensity` 0..5, `composite_original` On Top|Behind|None, `glow_operation` Screen/Add/Lighten/Overlay/Soft Light/Multiply/Normal, `glow_colors` Original Colors|A & B Colors with `color_a`/`color_b`/`color_looping`/`color_loops`/`color_phase`/`midpoint`, and `glow_dimensions`. Presets: soft_bloom, neon_ab, glow_only.

## Fuel budget and verified region limits (NinoCut SDK 1.7.0)
- Host limit: **200,000,000 WASM fuel per image effect call**, fixed per call. A zero-sample passthrough fails above ~500k pixels (`invert` passes 800x450, fails 960x540), so full-frame 1080x1080/1920x1080 cannot run for any plugin (NinoCut issue #11, fuel scaling).
- Blur kernel: **5-tap** separable Gaussian per axis for layers <=10,000 pixels; **3-tap** per axis for larger layers (>10,000 pixels).
- Verified maximum square layer at glow_radius 26, glow_intensity 1.1, glow_threshold 35: **144x144 ok; 160x160 fails** at 200M fuel. Full-frame 1080x1080 logo/dots/pills groups exceed the budget; use NinoCut's built-in `glow` on smaller leaf nodes/regions (as in the v1.7.0 workaround) or reduce the padded region.
- `glow_dimensions` Horizontal or Vertical limits blur to one pass (cheaper). Output `rgba8`, dimensions same.
