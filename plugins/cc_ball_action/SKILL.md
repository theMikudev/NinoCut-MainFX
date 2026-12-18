---
name: mainfx-cc-ball-action
description: mainfx-cc-ball-action usage notes for the NinoCut MainFX suite.
---

# CC Ball Action

Use `com.themikudev.mainfx.cc_ball_action` (clean-room remake) to transform a layer's fully opaque areas into a 3D array of shaded balls.

- `grid_spacing` 2..400 px (default 16): cell size; lower = more, smaller balls. `ball_size` 1..300% of spacing (default 80): 100% fills each cell, >100% overlaps (frontmost Z wins).
- `coloring`: Crisp (1 nearest tap), Medium (4 bilinear taps), Smooth (5 bilinear taps). Every tap must be fully opaque (alpha >= 0.999) or that cell produces no ball.
- `shading` -100..100 (default 40): positive darkens rims, negative brightens rims; factor 1 - shading/100 at the silhouette.
- `scatter` 0..100% (100% = 0.5 cell) pushes balls in random 3D directions; animate `scatter_motion` (-3600..3600 deg) for instability (needs non-zero scatter).
- `displace` 0..200% with `displace_property`: Red, Green, Blue, Brightness, Saturation, Radius, Diamond (Z-axis), RGB (X/Y/Z), Spherize (Z dome).
- `twist_angle` (-3600..3600 deg) with `twist_property`: X Axis, Y Axis, Center-X, Center-Y, Radius, Random, Red, Green, Blue, Brightness, Diamond, Rectangle, Fast Top. `rotation` rotates the whole array around `rotation_axis` (X, Y, Z, XY, XZ, YZ, XYZ Axis, X15Z Axis, XY15Z Axis).
- Output is premultiplied RGBA8 balls on transparent background; the source layer is only read for ball colors/properties. Bounded source-cell search (3x3 = 9 candidates normally, 5x5 = 25 when twist is non-zero or the reach estimate exceeds one cell) and orthographic projection; extreme Random/Fast Top twist or 15x rotations can thin the field. Color-based twist/RGB displacement pre-sample one center tap per candidate; final ball color/opacity always uses the full Coloring footprint.

Presets: `classic_grid`, `dense_beads`, `mosaic_domed`, `rgb_scatter`, `twist_swirl`, `spherize_dome`, `smooth_tilt`, `galaxy_whirl`.
