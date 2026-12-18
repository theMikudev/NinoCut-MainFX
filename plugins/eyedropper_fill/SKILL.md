---
name: mainfx-eyedropper-fill
description: mainfx-eyedropper-fill usage notes for the NinoCut MainFX suite.
---

# Eyedropper Fill

Use `com.themikudev.mainfx.eyedropper_fill` to pick a representative average color from one spot of a layer and flood the layer with it, to create solid color cards, sampled-color transitions, or stenciled color fills from a sampled layer.

Key controls:
- `sample_point` (normalized vec2, default [0.5, 0.5]) and `sample_radius` (px, default 8, 0..512): center and radius of the sampled circle (9x9 capped bilinear grid, evaluated once per frame).
- `average_pixel_color`: `Skip Empty` (straight RGB of non-transparent pixels only), `All` (straight RGB of all pixels), `All Premultiplied` (premultiplied average), `Including Alpha` (average RGB + alpha; sampled color carries average transparency).
- `maintain_original_alpha`: on = fill is stenciled by the original layer alpha; off = fill is opaque (or average alpha for Including Alpha).
- `blend_with_original` 0..100%: 0% = fill only, 100% = original only, intermediate = crossfade.

Presets: `point_center`, `soft_average`, `premult_average_fade`, `including_alpha_stencil`, `half_blend_original`, `keep_alpha_fill`, `mostly_original`.

Tips:
- Animate `sample_point` to "drip" the sampled color across the layer over time, or animate `blend_with_original` 0 -> 100 to fade the fill back into the original picture.
- Use `Skip Empty` with cut-out layers so transparent pixels do not darken the sample; use `Including Alpha` + `maintain_original_alpha` when sampling semi-transparent areas.
- Output is premultiplied RGBA8 at source dimensions.
