---
name: mainfx-bcc-turbulence
description: mainfx-bcc-turbulence usage notes for the NinoCut MainFX suite.
---

# BCC Turbulence

Use `com.themikudev.mainfx.bcc_turbulence` (clean-room BCC Turbulence) for a displacement-map warp driven by an internal layered 3D noise field, with one nearest-neighbour source lookup per moved pixel.

- `view_texture` (bool, default false): shows the X noise field as opaque grayscale without sampling the source.
- Noise: `scale` (1..800 %, default 100; cell = 160 px * value/100), `intensity` (0..400 %, default 100), `reference_level` (0..100 %, default 50), `noise_type` (`Smooth` | `Fractal` | `Turbulent` | `Ridged` | `Cells`), `seed` (int 0..9999).
- Distortion: `master` (0..400 %, default 100), `x_displacement` / `y_displacement` (0..500 px, default 30), `x_reference` / `y_reference` (0..100 %, default 50; 0 pushes left/up, 100 right/down), `process_alpha_only` (default false).
- Geometry: `aspect` (10..400 %, default 100), `offset` (vec2 in noise-space units, default [0,0]), `anchor` (vec2, default [0.5,0.5]), `rotation` (-360..360 deg).
- Turbulence layers: `turbulence` (int 1..6, default 3), `feedback` (0..100 %, default 0), `sub_scaling` (10..200 %, default 55), `turbulence_aspect` (10..400 %, default 100), `turbulence_rotation` (-180..180 deg), `turbulence_offset` (vec2), `turbulence_mix` (0..100 %, default 50).
- Animation: `flow_rate` (-10..10), `flow_direction` (deg), `morph_start` (-100..100), `morph_rate` (-10..10).
- Advanced: `edge_mode` (`Repeat` | `Transparent` | `Reflect` | `Wrap`), `mix_with_original` (0..100 %, default 0; > 0 adds one source read).
- Omitted: Modulation Group (shapes/layer picker), Interpolation menu, GPU Rendering and shared host controls.
- Fuel: 2 3D noise evaluations per layer (Turbulence capped at 6; Fractal/Turbulent use 2 octaves) + at most 1 nearest lookup (`filter = 0`); zero lookups for View Texture / neutral / Transparent-outside pixels. Default 3 Smooth layers are HD-safe; reduce `turbulence` at high HD resolutions if fuel is exhausted.
- Presets: gel_warp, liquid_flow, morph_cloud, ridged_glass, cells_drift, texture_preview.
- Example: `--effect-preset texture_preview` or `--effect-params '{"turbulence":4,"x_displacement":45,"y_displacement":45,"flow_rate":0.8}'`.
