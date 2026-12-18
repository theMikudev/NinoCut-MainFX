---
name: mainfx-cc-light-sweep
description: mainfx-cc-light-sweep usage notes for the NinoCut MainFX suite.
---

# CC Light Sweep

Use `com.themikudev.mainfx.cc_light_sweep` to add a moving streak of light across text, logos, titles or footage, with optional alpha-edge embossing and cutout reception.

Key controls:
- `center` (normalized vec2, default [0.5, 0.5]) anchors the streak; `direction` 0..360 degrees sets the streak axis and emboss angle.
- `shape`: `Linear`, `Smooth` or `Sharp`; `width` (px, full beam width, default 80) sets the streak thickness.
- `sweep_intensity` 0..500 (default 100) and `edge_intensity` 0..500 (default 25; 0 disables emboss) plus `edge_thickness` (px, default 2).
- `light_color` (straight RGBA) and `light_reception`: `Add` (adds light), `Composite` (alpha-composites light over source), `Cutout` (beam cuts the source out).

Presets: `white_add_sweep`, `diagonal_cyan_sharp`, `golden_scan_composite`, `linear_magenta`, `embossed_edges`, `cutout_shimmer`.

Tips:
- Animate `center` horizontally and set `direction` = 90 for a vertical beam sweeping left-to-right; use other directions with perpendicular Center motion.
- Edge embossing reads source alpha gradients, so it shines on text/logo layers with transparency and does nothing on fully opaque flat footage.
- Output is RGBA8 premultiplied at source dimensions.
