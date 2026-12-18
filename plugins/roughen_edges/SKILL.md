---
name: mainfx-roughen-edges
description: mainfx-roughen-edges usage notes for the NinoCut MainFX suite.
---

# Roughen Edges

Use `com.themikudev.mainfx.roughen_edges` to make alpha edges rough and add rust/corrosion color to text, logos or cutouts. Key params: `border` (0..500 px inward band), `fractal_influence` (0..3, 0 = off), `scale` (px), `edge_sharpness` (0.1..10, low = soft), `complexity` (1..8), `edge_type` Roughen Color / Rusty Color / Photocopy Color, `edge_color`, `stretch_width`/`stretch_height`, `offset`, `rotation`, `evolution` (+ `cycle_evolution`, `cycle`), `random_seed`. Source alpha drives the effect; a fully opaque frame without alpha edges passes through unchanged. Presets: roughen_default, rusty_heavy, rusty_animated, photocopy, soft_fine.
