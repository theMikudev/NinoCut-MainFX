---
name: mainfx-bilateral-blur
description: mainfx-bilateral-blur usage notes for the NinoCut MainFX suite.
---

# Bilateral Blur

Use `com.themikudev.mainfx.bilateral_blur` for edge-preserving smoothing that keeps edges slightly softer than Smart Blur. `radius` 0..10 px (default 3) sets a 5x5 25-tap grid spanning -radius..+radius; `threshold` 0..1 (default 0.1) is the range Gaussian sigma for straight-color differences (lower = keeps more detail, higher = smoother; 1.0 approaches Gaussian blur); `colorize` false = Rec.709 luminance mode with monochromatic gray output, true = per-channel color output. Alpha stays premultiplied-valid (opaque layers keep alpha 1). Single pass, 25-tap cap. Presets: default_soft, dreamy_color, edge_preserve, subtle_color, strong_smooth, max_radius_color, wide_painterly, threshold_full_blur, hard_edges.
