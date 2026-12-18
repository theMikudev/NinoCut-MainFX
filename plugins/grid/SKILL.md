---
name: mainfx-grid
description: mainfx-grid usage notes for the NinoCut MainFX suite.
---

# Grid

Use `com.themikudev.mainfx.grid` to draw a rectangular grid: either a standalone grid on transparent (`blending_mode` = `None`) for mattes/design elements, or lines composited over footage with a blending mode. With `invert_grid` = true the cells become filled and the grid lines become transparent gaps.

Key controls:
- `anchor` (normalized vec2, default [0.5, 0.5]) moves the pattern; grid lines pass through Anchor.
- `size_from`: `Width Slider` (square cells = `width`, default 64 px), `Width & Height Sliders` (`width` x `height`), or `Corner Point` (normalized `corner` relative to `anchor`). Cells clamp to at least 1 px.
- `border` (0..512 px, default 2): line thickness; 0 hides the grid. With `invert_grid` on and `border` 0 the whole layer fills with Color.
- `feather` (0..512 px): linear softness ramp centered on each border edge; 0 = crisp.
- `invert_grid` (bool): swaps opaque lines/cells and transparent gaps.
- `color`, `opacity` (0..100), `blending_mode`: `None`, `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`.

Presets: `white_grid`, `thin_overlay`, `blueprint`, `soft_matte`, `inverted_cells`, `multiply_lines`.

Tips:
- For a clean matte use `white_grid` or `soft_matte` with `blending_mode` = `None`.
- For subtle screen overlays use `thin_overlay` (Normal, opacity 20-40) or `blueprint` (Screen).
- `inverted_cells` is an easy way to get an opaque panel with transparent grid gaps.
- Animate `anchor`, `width`, `height`, `border`, `feather` or `opacity`; `size_from`, `invert_grid` and `blending_mode` are static.
- Output is RGBA8 premultiplied with the same dimensions as the source.
