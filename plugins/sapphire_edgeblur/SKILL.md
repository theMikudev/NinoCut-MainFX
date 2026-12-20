---
name: mainfx-sapphire-edgeblur
description: mainfx-sapphire-edgeblur usage notes for the NinoCut MainFX suite.
---

# EdgeBlur

Use `com.themikudev.mainfx.sapphire_edgeblur` (EdgeBlur) to blur only the edges of a source: detects edges, grows a soft edge band, then replaces edges with a Gaussian-blurred copy.

- Blur: `blur_width` (default 0.112, fraction of frame dimension, capped 0..4), `subpixel` (default on: bilinear blur taps; off: rounded whole-pixel taps).
- Edges: `edge_threshold` (default 0, luma-gradient threshold), `edge_width` (default 0.112, fraction of frame dimension; soft 5-tap max-tent band), `edge_strength` (default 0.5; replace amount = clamp(grown_edge * edge_strength * 2, 0, 1)).
- `show` = Result | Edges (Edges previews the grown edge map as grayscale, alpha 1).
- Optional inputs: `edge_source` (`--effect-input edge_source=<image>`, edges from its luma instead of the main source) and `matte` (`--effect-input matte=<image>`, restricts the effect to bright matte areas). `matte_use` = Luma | Alpha.
- `opacity` = Normal (default) | All Opaque | As Premult. `show_blur_width` is a UI-only parity toggle.
- Presets: default_soft_edges, crisp_antialias, heavy_edge_soften, threshold_clean, edges_preview, premult_glow_edges, all_opaque_bloom.
- Limits: 5 passes + shader, fixed 5-tap kernels (no width-dependent tap count); Blur Width is a frame-fraction approximation, not Sapphire's pixel-exact kernel.
