---
name: mainfx-cc-pixel-polly
description: mainfx-cc-pixel-polly usage notes for the NinoCut MainFX suite.
---

Use `com.themikudev.mainfx.cc_pixel_polly` to shatter a layer into flying polygon or square shards.

## Recommended settings

- `object`: Polygon / Textured Polygon / Square / Textured Square (non-animatable). Textured modes keep the source pixels; untextured modes use source colours as a flat map.
- Physics: `force` (negative = implode then burst outward), `gravity` (negative lifts), `spinning` (deg/s), `force_center` (normalized vec2). Randomness: `direction_randomness`, `speed_randomness` (0..100%).
- `grid_spacing` (px, non-animatable) sets shard size; `enable_depth_sort` approximates 3D depth ordering with pseudo-depth scaling and nearest-z selection.
- Presets: shatter_polygon, textured_squares, implosion, heavy_gravity, depth_sorted_prism, frozen_facets.
- Animate force/gravity/spinning/force_center with keyframes; motion is active from frame 0. Output is premultiplied RGBA8 at the same dimensions.