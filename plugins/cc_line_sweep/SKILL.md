---
name: mainfx-cc-line-sweep
description: mainfx-cc-line-sweep usage notes for the NinoCut MainFX suite.
---

# CC Line Sweep

Use `com.themikudev.mainfx.cc_line_sweep` for line-by-line wipes: pass `--effect-input to=shotB.png` and animate `completion` 0..100. `direction` (degrees, non-animatable) sets sweep angle (0 left-to-right, 90 top-to-bottom); `thickness` (1..512 px, non-animatable) sizes wiping lines; `slant` 0..99 sets overlap (0 sequential, 99 all lines start together); `flip_direction` reverses. Presets: sequential, diagonal_overlap, vertical_reverse, all_at_once, full.
