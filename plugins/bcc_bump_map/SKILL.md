---
name: mainfx-bcc-bump-map
description: mainfx-bcc-bump-map usage notes for the NinoCut MainFX suite.
---

# BCC Bump Map

Use `com.themikudev.mainfx.bcc_bump_map` to add embossed 3D relief from image luminance (brighter = higher), lit by a Point, Distance or Spot light, with rotated/scaled/tiled height-field placement and optional texture-color albedo.

## Key parameters
- Control Group: `offset_xy` vec2 [0,0], `rotation` -180..180 deg, `bump_height` 0..100 (default 35; gain = /100*6), `bump_smoothness` 0..100 (default 20; baseline 1..4 px), `tiling_style` "Symmetric" (mirror) | "Repeating", `lock_to_scale_x` (default true), `scale_x` / `scale_y` 10..400 (default 100).
- Lighting Group: `light_type` "Point" | "Distance" | "Spot"; `light_xy` [0.35, 0.25]; `light_z` 0.05..10 (default 1); `light_intensity` 0..400 (default 100); `light_color` #ffffff; `spot_xy` [0.5, 0.5]; `spotlight_angle` 1..89 (default 30); `spotlight_falloff` 0..100 (default 50); `use_texture_color` (default false); `white_in_specular` 0..100 (default 50); `ambient_intensity` 20, `diffuse_intensity` 80, `specular_intensity` 50 (0..100); `shininess` 1..100 (default 30).
- Apply Group: `source_alpha` (default false; masks texture to opaque regions, transparent pixels pass through), `opacity` 0..100 (default 100), `apply_mode` "Normal" | "Multiply" | "Screen" | "Overlay" | "Add" | "Soft Light", `apply_mix` 0..100 (default 100), `mix_with_original` 0..100 (default 0).

## Presets
`brushed_metal`, `paper_emboss`, `spotlight_relief`, `distant_sun`, `tiled_relief`, `glossy_plastic`, `multiply_relief`.

## Notes
- Single pass, source-sized premultiplied RGBA8; 3 nearest luma taps (9 scalar fetches; +1 alpha with `use_texture_color`); nearest sampling under rotation/scale. Heaviest kernel of the wave-3 BCC group: if HD fuel is tight, turn `use_texture_color` off and enable `source_alpha` for matted footage.
- Omitted: separate Image Layer controls, PixelChooser/Mocha, Compare Mode, GPU Rendering. Height gain 6.0, baseline smoothing, inverse-square coefficient 0.15, viewer distance 1.2, Spot cone mapping and blend set are clean-room approximations documented in README.md.
