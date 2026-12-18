---
name: mainfx-cc-vignette
description: mainfx-cc-vignette usage notes for the NinoCut MainFX suite.
---

# CC Vignette

Use `com.themikudev.mainfx.cc_vignette` to darken edges (positive `amount`) or brighten existing vignetting away (negative `amount`). `angle_of_view` (degrees, 0..178) sets falloff curvature via a cos^4 lens law around normalized `center`; `pin_highlights` (0..100) keeps bright pixels unchanged, with higher values pinning more highlights. Alpha is preserved. Presets: subtle_darken, strong_vignette, brighten_edges, pinned_highlights, off_center.
