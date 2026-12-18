---
name: mainfx-ellipse
description: mainfx-ellipse usage notes for the NinoCut MainFX suite.
---

# Ellipse

Use `com.themikudev.mainfx.ellipse` to generate a soft ellipse shape, ring, outline, halo or spotlight, standalone (None) or composited over footage.

Key controls:
- `center` (normalized vec2, default [0.5, 0.5]) and `size` (radii as fractions of layer width/height, default [0.4, 0.4]; 0.5 = half the layer).
- `softness` 0..256 px: linear ramp width centered on each edge; 0 = crisp anti-aliased edge.
- `thickness` 0..512 px: outline band width; `inside_outside` = `Both` (centered), `Inside` or `Outside`.
- `inside_color`, `outside_color`, `stroke_color` are straight RGBA; `#00000000` is transparent.
- `blending_mode`: None, Normal, Add, Screen, Multiply, Overlay, Darken, Lighten.

Presets: `white_ellipse_matte`, `sunset_disc`, `neon_ring`, `inner_halo_screen`, `outer_outline_add`, `soft_spotlight_ellipse`.

Tips:
- For a matte, keep `blending_mode` = None and leave Outside/Stroke transparent.
- For a ring, set Inside/Outside colors to `#00000000` and give `stroke_color` an opaque color with `thickness` > 0.
- Animate `size`, `center`, `thickness` or `softness` with keyframes; `inside_outside` and `blending_mode` are static enums.
- Output is RGBA8 premultiplied at source dimensions.
