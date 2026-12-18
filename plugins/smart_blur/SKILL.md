---
name: mainfx-smart-blur
description: mainfx-smart-blur usage notes for the NinoCut MainFX suite.
---

# Smart Blur

Use `com.themikudev.mainfx.smart_blur` for edge-preserving smoothing or edge extraction. `radius` 0..12 px (default 3) sets the 5x5 neighborhood span with sigma = radius/2; `threshold` 0..1 (default 0.1) is the max straight-RGBA difference for a neighbor tap to be averaged and the contrast needed to count as an edge; `mode` is Normal (smooth, preserve edges), Edge Only (white edges on black, alpha kept) or Overlay Edge (source with white edges blended over). 25-tap cap, single pass. Presets: soft_smooth, strong_smooth, tight_poster, edge_only, overlay_edges, wide_edge_only.
