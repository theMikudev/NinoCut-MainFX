---
name: mainfx-brush-strokes
description: mainfx-brush-strokes usage notes for the NinoCut MainFX suite.
---

# Brush Strokes

Use com.themikudev.mainfx.brush_strokes for painterly, pointillist, or directional painted looks.

- Key controls: stroke_angle (-180..180 deg, default -45), brush_size (1..100 px, default 8), stroke_length (0..100 px, default 12), stroke_density (0..100, default 50), stroke_randomness (0..100, default 20), paint_surface (Paint On Original Image | Paint On Transparent | Paint On White | Paint On Black), blend_with_original (0..100%, default 0).
- Pointillist style: stroke_length 0 and stroke_density 90-100 with brush_size 3-6.
- Isolate strokes for compositing: paint_surface = Paint On Transparent; for a full painted canvas use Paint On White or Paint On Black.
- The effect shifts pixels along stroke_angle, so expect clamped edges at layer borders; Grow Bounds/padded precomp is recommended upstream.
- Presets: oil_paint, pointillism, dry_brush, transparent_strokes, white_canvas, black_canvas, half_blend.
