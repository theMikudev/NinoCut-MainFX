---
name: mainfx-cc-tiler
description: mainfx-cc-tiler usage notes for the NinoCut MainFX suite.
---

# CC Tiler

Use `com.themikudev.mainfx.cc_tiler` to shrink and repeat a layer into a tile grid. `scale` 1..1000% (100 = identity, 50 = half-size tiles, default 50); `center` normalized vec2 anchor (default [0.5,0.5]); `blend_with_original` 0..100% (0 = tiled result, 100 = original source only, 50 = even blend). Sampling is bilinear with repeat wrapping: `q = C + (p - C) / (scale/100)`. Presets: identity, tile_2x2, tile_3x3, tile_4x4, off_center, half_blend, original_only.
