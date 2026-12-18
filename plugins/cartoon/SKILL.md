---
name: mainfx-cartoon
description: mainfx-cartoon usage notes for the NinoCut MainFX suite.
---

# Cartoon

Use `com.themikudev.mainfx.cartoon` for clean-room After Effects-style Cartoon simplification: bilateral-style smoothing, edge strokes and posterized shading.

Stages and key controls:
- `render`: `Fill & Edges` (default), `Fill` (flat quantized fills only, tune colours first), `Edges` (grayscale stroke drawing only).
- Detail group: `detail_radius` (px, blur radius, default 8) and `detail_threshold` 0..100 (lower preserves fine detail, higher gives simpler flatter shapes; blur radius automatically shrinks near strong edges).
- Fill group: `shading_steps` (luminance levels, default 5) and `shading_smoothness` 0..100 (0 = crisp posterization, higher = gradual transitions and preserved gradients; already-smooth areas are boosted up to 1.5x).
- Edge group: `threshold` 0..100 (higher = more pixels detected as edges), `edge_width` (px stroke thickness, default 2), `softness` 0..100, `opacity` 0..100.
- Advanced group: `edge_enhancement` -100..100 (positive sharpens/warps toward edges, negative spreads), `edge_black_level` 0..100 (Edges view: 0 = black strokes on white, 100 = white strokes on black), `edge_contrast` 0..400%.
- All parameters except `render` are animatable.

Presets: `subtle_cartoon`, `bold_cartoon`, `fills_only`, `sketch_edges`, `ink_outline`, `chalk_edges`.

Tips:
- Start with `render = Fill` to tune `shading_steps`/`shading_smoothness`, then switch to `Fill & Edges` and tune `threshold`/`edge_width`.
- For a low-frame-rate cartoon feel, animate parameters on 2s/3s or combine with frame-rate reduction workflows; the effect itself is temporally stable (no per-frame noise).
- Output is premultiplied RGBA8 at source size; source alpha is preserved.
