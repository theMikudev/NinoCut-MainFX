---
name: mainfx-sapphire_wipepointalize
description: mainfx-sapphire_wipepointalize usage notes for the NinoCut MainFX suite.
---

# WipePointalize

Use `com.themikudev.mainfx.sapphire_wipepointalize` for a brush-polygon / pointalize wipe. Required input: `--effect-input to=<image>` (source = foreground, `to` = background/revealed).

- `progress` 0..1 (Sapphire Wipe Percent range; NOT 0..100). "Wipe Off to Bg" (default) wipes source -> `to`; "Wipe On from Bg" reverses. `auto_trans=true` ramps by frame position. Exact 0/1 early-outs return raw source/`to` without shapes.
- During 0 < progress < 1 the frame is filled with flat-colour Voronoi polygon shapes: `frequency` 5..100 cells per frame width (20), `angle` -360..360 deg (0 = left-to-right, 90 vertical, 180 right-to-left), `seed` 0..1000 (0.23).
- `edge_width` 0.05..8 (2): scatter half-band of shape switch times around the wipe front (+/-0.25*edge_width in normalized span); default 2 scatters across the whole frame, 0.1 is nearly crisp. `chunky` 0..10 (0): clusters the random ordering.
- Strokes: `stroke_length` -8..8 (0 = regular polygons; >0 elongates shapes 1+3*length; <0 turns strokes +90 deg; non-zero animates shapes over time), `stroke_align` 0..1 (0.5; 1 = all strokes parallel to the wipe direction).
- `opacity`: All Opaque|Normal|As Premult (All Opaque unpremultiplies and outputs alpha 1).
- Presets: start, quarter, half, crisp_polygons, chunky_brushes, long_strokes, cross_strokes, fine_confetti, vertical_sweep, reverse, full.
- Limits: single-pass direct shader; bounded 3x3 Voronoi search (9 candidates); shapes take nearest samples of the chosen clip at the owning feature point; no border/glow controls are documented for this effect.
