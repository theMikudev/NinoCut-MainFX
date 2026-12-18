---
name: mainfx-key-cleaner
description: mainfx-key-cleaner usage notes for the NinoCut MainFX suite.
---

# Key Cleaner

Use `com.themikudev.mainfx.key_cleaner` after a keyer (for example Keylight with `indeterminate_result` true) to recover and clean alpha detail from an already-keyed premultiplied image.

- Purpose: recovers edge alpha detail, suppresses compression/block noise in alpha, optionally feathers/thresholds the matte, and decontaminates semi-transparent edge color. Place before a spill suppressor.
- Key controls: `detail_recovery` (default 60%), `detail_radius` (2 px), `compression_cleanup` (40%), `edge_feather` (0 px), `edge_threshold` (0.02), `alpha_gamma` (1.0), `edge_color_recovery` (50%), `blend_with_original` (0%), `view` (Final Output / Matte).
- Presets: gentle_recovery, compression_cleanup, compressed_hair_detail, soft_edges_feather, strong_detail_boost, alpha_gamma_boost, matte_view, half_blend.
- Behavior: 3x3 bilateral alpha mean at detail_radius (sigma 0.12) -> cleaned alpha -> detail boost; local opacity-squared neighbor color for edge decontamination; re-premultiplied RGBA output. `edge_threshold` soft-removes low-opacity noise; `alpha_gamma` > 1 lifts wispy alpha.
- Limits: fixed 3x3 stencil, 5-tap cross feather, 2 passes, no masks/inputs, RGBA8 output. All controls are clean-room NinoCut choices because Adobe does not document Key Cleaner's individual parameters.
