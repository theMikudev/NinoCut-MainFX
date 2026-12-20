---
name: mainfx-rowbyte-dot-pixels
description: mainfx-rowbyte-dot-pixels usage notes for the NinoCut MainFX suite.
---

# Rowbyte Dot Pixels

Use `com.themikudev.mainfx.rowbyte_dot_pixels` to pixelate footage into shaded circles or rings (LED matrix, halftone, porous overlay looks).

- Pixels: `dimension_factor` (1..128 px, default 16), `outer_radius` (0..95%, default 30; higher = smaller dots), `inner_radius` (0..100%, default 0 = solid dots, higher = thinner rings).
- Shading: `shading_type` (Spherical / Ring), `shading` (0..100%, default 0 = no shading).
- Background: `fill_background` (default false = transparent gaps), `bg_color` (`#rrggbb` or `#rrggbbaa`, alpha sets gap opacity).
- Mix: `blend_original` (0 = pixelated result, 100 = untouched source).
- Presets: `led_matrix`, `porous_rings`, `classic_halftone`, `bold_circles_dark_bg`, `fine_led_dots`, `ring_overlay_blend`, `white_portholes`.
- Output: premultiplied RGBA8, source-sized; cell color is a nearest sample at the block center. For overlays keep `fill_background` off and composite the transparent gaps; use `blend_original` ~10-30 for subtle screen-door looks.
- Fuel: single shader, 4 nearest taps, no passes/loops; shading is analytic. No CLI renders were run in this wave.
- Clean-room approximation of Rowbyte Dot Pixels; defaults/ranges/formulas are explicit NinoCut definitions.
