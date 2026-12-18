---
name: mainfx-displacement-map
description: mainfx-displacement-map usage notes for the NinoCut MainFX suite.
---

# Displacement Map

Use `com.themikudev.mainfx.displacement_map` to warp the source by a control map supplied with `--effect-input map=<image>` (required). Map R drives horizontal and G vertical displacement; 0 -> -max, 128 -> neutral, 255 -> +max (10 px default each, range -1000..1000). `displacement_map_behavior` is Centered, Stretched (both clamped 1:1 map sampling) or Tiled (repeat wrap); NinoCut cannot read map dimensions, so pre-size the map to the layer. `expand_output` clamps out-of-bounds source samples to the edge; `wrap_pixels_around` repeats source pixels across edges and overrides Expand Output. Bilinear sampling. Presets: default, subtle_centered, strong_horizontal, vertical_ripple, wrap_tiles, expanded_edges.
