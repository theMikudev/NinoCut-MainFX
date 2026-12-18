---
name: mainfx-scatter
description: mainfx-scatter usage notes for the NinoCut MainFX suite.
---

# Scatter

Use `com.themikudev.mainfx.scatter` to smear a layer by randomly redistributing intact pixels within a limited region. No inputs required. Key params: `scatter_amount` 0..100 px (jitter radius; 0 = exact source), `grain` None (uniform disk, all directions), Horizontal or Vertical (one-axis jitter), `scatter_randomness` 0..9999 (integer hash seed; keyframe it to animate), `randomize_every_frame` (seed advances by frame * 97). Source pixels are copied nearest-neighbor with clamped edges, so colors and alpha stay intact. Presets: default, subtle_2d, light_2d, heavy_2d, extreme_2d, horizontal_streak, vertical_streak, subtle_horizontal, animated_random, alt_seed.
