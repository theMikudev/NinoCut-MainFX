---
name: mainfx-vr-color-gradients
description: mainfx-vr-color-gradients usage notes for the NinoCut MainFX suite.
---

# VR Color Gradients

Use `com.themikudev.mainfx.vr_color_gradients` for spherical distance-weighted color gradient overlays on VR footage.

- Key controls: `frame_layout`, `points_number` (1..4), `gradient_power` (0.05..8; higher = tighter color pools), `gradient_blend` (0..100; higher = softer, more mixed transitions), `point_1_color`/`point_1_position` .. `point_4_color`/`point_4_position` (eye-local normalized UV POIs, keyframeable), `opacity` (0..100), `blending_mode` (Normal, Add, Screen, Multiply, Overlay, Darken, Lighten), `horizontal_fov`/`vertical_fov` (360/180 default; 180/180 for VR180).
- Each active point colors a 90-degree spherical cap; coverage alpha fades to 0 at the cap edge and sums across overlapping points before Opacity is applied.
- Presets: `warm_cool`, `aurora_screen`, `neon_quad_add`, `hard_regions`, `soft_multiply`, `stereo_sbs_vr180`, `over_under_overlay`.
- Animate `point_*_position` or `points_number` for moving color washes; use Screen/Add for highlights, Multiply/Overlay to tint footage, Normal at low opacity for subtle washes.
