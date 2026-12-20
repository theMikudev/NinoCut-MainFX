---
name: mainfx-sapphire-sketch
description: mainfx-sapphire-sketch usage notes for the NinoCut MainFX suite.
---

# Sketch

Use `com.themikudev.mainfx.sapphire_sketch` for a hand-drawn sketched look: cell-based pen lines aligned with image edges over a background colour (clean-room Sapphire Sketch remake).

- **Style/direction:** `style` Sketch (edge tangent) or Bumpy Sketch (edge-perpendicular gradient); negative `stroke_length` swaps styles and reverses anchors. `frequency` (1..200, default 50) sets cell spacing clamp(min(W,H)*0.9/(freq+8), 1, 96) px. `stroke_align` (0..1, default 0.2) mixes hashed cell angles toward the edge direction (more parallel strokes when higher). `seed` (0..9999), `jitter_frames` (0 = fixed, N = re-randomize every N frames).
- **Colours/lines:** `smooth_colors` (0..50 px, default 0) pre-blurs the straight source with a 5-point cross Gaussian. `background_color` default [0.8,0.8,0.8]; `line_thickness` (0..1 cell units, default 0.04; half-width = value*spacing*0.5 px); `line_strength` (0..4, default 0.3; ink opacity = clamp(strength*2,0,1), line brightness = 0.5+0.5*strength; 0 = flat background).
- **Opacity/mask:** `opacity` Normal/All Opaque/As Premult. Enable `use_mask` + `--effect-input mask=<image>`; `mask_use` Luma/Alpha, `blur_mask` (0..100 px, default 0.05), `invert_mask`. Missing mask with use_mask on applies the effect everywhere.
- **Presets:** default_sketch, bumpy_sketch, negative_swap, heavy_ink, pencil_light, smooth_charcoal, animated_boil, masked_sketch (needs mask input).
- **Limits:** RGBA8 premultiplied, same dimensions, 2 passes + shader, 4 prepared taps per pixel in shader, early-out when masked out; analytic cell-clipped tapered strokes (approximation), flat areas retain 40% ink; fuel `min(2B, 200M + px*1024)`.
