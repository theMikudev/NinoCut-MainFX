---
name: mainfx-bcc-bulge
description: mainfx-bcc-bulge usage notes for the NinoCut MainFX suite.
---

# BCC+ Bulge

Use `com.themikudev.mainfx.bcc_bulge` (clean-room BCC+ Bulge) to bulge, pinch or spherize pixels around a Center Point with one nearest-neighbour lookup per moved pixel.

- `view` (`Output` | `Grid` | `Grid over Source`, default `Output`): diagnostic warp grid costs zero source lookups; Grid over Source overlays grid lines.
- `distortion_type` (`Bulge` | `Spherize`, default `Bulge`), `center` (vec2, default [0.5, 0.5]), `radius` (1..4096 px, default 220).
- `amount` (-100..100 %, default 60): positive bulges outward, negative pinches inward; `amount` 0 is neutral.
- `falloff` (0..100 %, default 25), `depth` (0..200 %, default 100), `taper` (0..100 %, default 35): perspective curvature, apparent depth and outer-boundary fade.
- `stretch` (-90..400 %, default 0), `stretch_angle` (-180..180 deg, default 0): elongated/squeezed distortion region.
- Light Group: `light_level` (0..200 %, default 0 = off), `light_color`, `light_angle`, `light_elevation`, `light_width`, `light_focus`, `ambient_light`, `light_blend` (`Screen` | `Add`). Lighting is analytic dome shading and adds no lookups.
- Pinning Group: `edge_pin` (`None`/`All`/`Left`/`Right`/`Top`/`Bottom`), `edge_pin_width` (px), `pin1_position`/`pin2_position`, `pin1_strength`/`pin2_strength` (default 0 = off), `pin1_radius`/`pin2_radius`, `pin1_hardness`/`pin2_hardness`.
- `edge_mode` (`Repeat` | `Transparent` | `Reflect` | `Wrap`, default `Repeat`), `mix_with_original` (0..100 %, default 0; > 0 adds one source read).
- Omitted: Chromatic Separation (needs multiple lookups), GPU Rendering and shared host controls.
- Fuel: 0 lookups outside Radius / neutral / transparent / Grid; at most 1 nearest lookup (`filter = 0`) otherwise; HD-safe within 1.8.0 (default 1024 fuel/pixel).
- Presets: classic_bulge, spherize, pinch, wide_bulge, lit_bulge, pinned_edges, grid_preview.
- Example: `--effect-preset lit_bulge` or `--effect-params '{"distortion_type":"Spherize","amount":100,"radius":260,"center":[0.4,0.45]}'`.
