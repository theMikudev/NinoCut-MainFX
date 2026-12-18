---
name: mainfx-cc-flo-motion
description: mainfx-cc-flo-motion usage notes for the NinoCut MainFX suite.
---

# CC Flo Motion

Use `com.themikudev.mainfx.cc_flo_motion` for a two-knot vortex pull/push distortion. `knot1`/`knot2` are normalized vec2 positions (default [0.3,0.5] and [0.7,0.5]); `amount1`/`amount2` -10..10 (positive pulls content into the knot, negative pushes it out; `finer_controls` multiplies both by 20); `falloff` 0..10 (0 = concentrated, 10 = nearly uniform); `tile_edges` mirror-wraps samples (on by default), off clips to transparent; `antialiasing` Low/Medium/High = 1/4/5 sub-taps. Bilinear premultiplied RGBA sampling. Presets: default, pull_left, push_left, twin_vortex, gentle_spread, finer_swirl, clipped_edges.
