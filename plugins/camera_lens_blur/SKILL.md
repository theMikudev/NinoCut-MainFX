---
name: mainfx-camera-lens-blur
description: mainfx-camera-lens-blur usage notes for the NinoCut MainFX suite.
---

# Camera Lens Blur

Use `com.themikudev.mainfx.camera_lens_blur` for lens/bokeh defocus. Core: `blur_radius` 0..50 px (default 10); Iris Properties `shape` (Circle, Triangle, Square, Pentagon, Hexagon, Heptagon, Octagon), `roundness` -1..1 (blade curvature; +1 = circle, -1 = pinched star), `aspect_ratio` 0.25..4, `rotation` degrees, `diffraction_fringe` 0..500 (100 halo, 500 catadioptric ring). Highlight: `highlight_gain` 0..10, `highlight_threshold` 0..1 (default 0.8), `highlight_saturation` 0..100 (0 = white boosted energy, 100 = keep color). Edge/color: `repeat_edge_pixels` (off fades borders), `use_linear_working_space` (gamma-2.0 approximation). Optional depth-of-field: select `depth_map_channel` (None, Luminance, Color, Alpha) and pass `--effect-input depth=<image>` (pre-sized to the layer); local radius = Blur Radius * clamp(|M - focal| / max(focal, 1-focal), 0, 1) with `blur_focal_distance` 0..1. Fixed 18 radial taps, 1 pass. Presets: default_soft, bokeh_hex, bokeh_octagon_halo, diffraction_halo, catadioptric_ring, square_anamorphic, white_specular_bokeh, triangle_star_pinch, heavy_defocus_50, dof_luma_map, dof_alpha_hex, dof_color_soft, no_repeat_edges.
