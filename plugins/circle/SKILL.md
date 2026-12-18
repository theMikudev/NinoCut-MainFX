---
name: mainfx-circle
description: mainfx-circle usage notes for the NinoCut MainFX suite.
---

# Circle

Use `com.themikudev.mainfx.circle` to create a solid disk or ring matte from the source layer. With `blending_mode` = `None` the output is only the shaped cutout of the source (iris/ring reveal); `invert_circle` shows everything outside the shape instead. With a blend mode the shaped source is composited over the original layer.

Important: There is no Color parameter (After Effects documents none). The shape uses the source layer's own pixels: Multiply/Screen/Overlay/Add self-blend the source inside the matte, while Normal leaves an opaque source unchanged inside and outside the shape.

Key controls:
- `center` (normalized vec2, default [0.5, 0.5]); `radius` (px, default 100) is the outer radius for `edge` = `None` and the inner radius for rings.
- `edge`: `None` (solid disk), `Edge Radius` (ring between `radius` and `edge_radius`, thickness = |difference|), `Thickness` (ring from `radius` to `radius + thickness` px), `Thickness * Radius` (outer = `radius + thickness*radius`), `Thickness & Feather * Radius` (same thickness ratio and feather = `feather*radius`).
- `feather` is pixels for the first four Edge options and a ratio of Radius in `Thickness & Feather * Radius`. Ramps are linear and centered on each edge.
- `invert_circle` (bool) replaces coverage `m` with `1 - m`.
- `blending_mode`: `None`, `Normal`, `Add`, `Screen`, `Multiply`, `Overlay`, `Darken`, `Lighten`.

Presets: `solid_disk`, `iris_ring`, `self_multiply_ring`, `screen_disk`, `inverted_edge_ring`, `soft_vignette`.

Tips:
- Iris transition: `blending_mode` = `None`, `edge` = `None`, animate `radius` (and optionally `feather`); use `invert_circle` for a closing iris.
- Snappy ring matte: `edge` = `Thickness * Radius` with `thickness` 0.05-0.3; soften with `feather` 1-10 px.
- Self-blend looks: Multiply darkens inside the shape (`self_multiply_ring`, `soft_vignette`), Screen/Add brighten (`screen_disk`), Normal is a no-op on opaque footage.
- Animate `center`, `radius`, `edge_radius`, `thickness`, `feather`; `edge`, `invert_circle` and `blending_mode` are static.
- Output is RGBA8 premultiplied with the same dimensions as the source.
