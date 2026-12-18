---
name: mainfx-card-wipe
description: mainfx-card-wipe usage notes for the NinoCut MainFX suite.
---

# Card Wipe

Use `com.themikudev.mainfx.card_wipe` for card-flip grid transitions: pass `--effect-input to=shotB.png` and animate `transition_completion` 0..100. Grid: `rows_columns` (Independent / Columns Follows Rows), `rows`, `columns` (1..1000). Look: `card_scale` (<1 gaps show to, >1 mosaic), `flip_axis` (Y Axis / X Axis), `flip_direction` (Right/Left/Down/Up), `flip_order` (Left to Right, Right to Left, Top to Bottom, Bottom to Top, Random), `timing_randomness`, `transition_width` (soft overlapping flip band, 0 = card by card). Optional per-card motion: `x_jitter`, `y_jitter`, `jitter_speed`, `rotation_jitter`, `rotation_jitter_speed`. Presets: quarter, half_down, random_spaced, square_bottom_up, jitter_show, full. Simplified orthographic model; see README for formulas and limits.
