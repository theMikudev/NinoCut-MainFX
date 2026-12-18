---
name: mainfx-checkerboard
description: mainfx-checkerboard usage notes for the NinoCut MainFX suite.
---

# Checkerboard

Use `com.themikudev.mainfx.checkerboard` to generate a transparent/colored checkerboard pattern, either as a standalone alpha pattern (`blending_mode` = `None`) or composited over footage with a blending mode.

Key controls:
- `anchor` (normalized vec2, default [0.5, 0.5]) moves the pattern origin; the cell extending right/down from Anchor is colored.
- `size_from`: `Width Slider` (square cells = `width`, default 64 px), `Width & Height Sliders` (`width` x `height`), or `Corner Point` (normalized `corner` relative to `anchor`). Cells are clamped to at least 1 px.
- `feather` (0..512 px) softens edges by exact box-filtering the checkerboard; 0 = crisp.
- `color` + `opacity` style the colored cells; the other half is transparent.
- `blending_mode`: `None` (pattern only), `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`.

Presets: `classic_checker`, `soft_pastel`, `white_overlay`, `multiply_dark`, `cyan_corner_screen`, `brick_rows`.

Tips:
- For a matte or transparent pattern, keep `blending_mode` = `None` and color `#ffffff`.
- To overlay a subtle pattern on footage, use `white_overlay` or `Screen`/`Multiply` with opacity 20-60.
- Animate `anchor`, `feather`, `opacity`, `width` or `height` with keyframes; `size_from` and `blending_mode` are static enums.
- Output is RGBA8 premultiplied with the same dimensions as the source.
