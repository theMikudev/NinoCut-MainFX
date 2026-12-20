---
name: mainfx-sapphire-crosshatch
description: mainfx-sapphire-crosshatch usage notes for the NinoCut MainFX suite.
---

# Crosshatch

Use `com.themikudev.mainfx.sapphire_crosshatch` for a four-band luma-driven pen/chalk crosshatch sketch with overlapping strokes.

- `mode`: `CrosshatchPencil` (default; dark strokes on light paper, darkest source areas get dense overlapping strokes) | `CrosshatchChalk` (light strokes on dark paper, brightest source areas get dense chalk). For chalk set `back_style` `Solid Color` with a dark `solid_color` and a light `stroke_color` (see `chalk_board`).
- Strokes: `stroke_frequency` (default 100, 1..500, higher = finer), `stroke_length` (default 10, 0.1..100 = length relative to width), `stroke_strength` (0.55, 0..1; 0 vanish, 1 fills everywhere), `stroke_softness` (0.1, 0.001..1), `stroke_angle` (45 deg), `stroke_shift` (vec2 frame fractions), `animate_speed` (1, 0 = static), `seed` (0.123).
- Tone bands: `threshold_darks` 0.15, `threshold_mids` 0.35, `threshold_brights` 0.6 (0..1), `thresholds_add` (-1..1), `mix_threshold` (0.005, 0..0.1 softens band borders).
- Colors: `stroke_color` (default black), `strokes_use_source` (0..1 blends stroke color toward source color), `back_style` `Solid Color` | `Source`, `solid_color` (default white), `pre_blur_bg` (0..100 frame fraction 5-tap source blur). `posterize_amount` (0..1), `posterize_smooth`, `posterize_phase` affect source-colored strokes/background only.
- Edges: `edge_strength` (default 0, 0..8; >0 adds cartoon outlines), `edge_width` (0.002), `edge_threshold` (0.5), `edge_color`, `suppress_small_edges` (0.5), `edge_sharpen` (0).
- Grade/mix: `saturation` (1), `scale_lights` (1), `offset_darks` (0, -2..2), `tint_lights` (#ffffff), `tint_darks` (#000000), `mix_with_source` (0..1). Alpha: `use_source_alpha` (1 cuts strokes by alpha in Normal mode; 0 draws everywhere), `opacity` `Normal` | `All Opaque` | `As Premult`.
- Optional mask: enable `use_mask` and pass `--effect-input mask=<image>` (white = crosshatch, black = source; `mask_use` Luma|Alpha, `blur_mask` px sigma, `invert_mask`). Missing mask = effect everywhere.
- Presets: pencil_default, chalk_board, fine_ink, bold_sketch, over_source, sepia_engraving.
- Limits: 2 passes (mask + shader), 4 hashed stroke layers per pixel, optional 5-tap Pre Blur Bg and 2-tap gradient edges (each skipped when disabled). Clean-room approximation of Sapphire's undocumented pen rasterizer.
- Example: `--effect-plugin com.themikudev.mainfx.sapphire_crosshatch --effect-preset pencil_default`.
