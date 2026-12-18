---
name: mainfx-caustics
description: mainfx-caustics usage notes for the NinoCut MainFX suite.
---

# Caustics

Use `com.themikudev.mainfx.caustics` to simulate sunlight caustics and refraction at the bottom of water. A Water Surface height map (luminance; white high, black low) distorts a Bottom layer and produces lensing caustic highlights; an optional Sky layer and tinted water surface can be blended on top.

## Inputs

- `bottom` (`--effect-input bottom=<png>`, optional): bottom image; absesnt/transparent samples fall back to the implicit `source`.
- `water_surface` (`--effect-input water_surface=<png>`, optional): height map driving refraction and caustics; when absent a deterministic procedural wave field is used.
- `sky` (`--effect-input sky=<png>`, optional): sky layer visible through/reflected by the surface; when absent a procedural gradient is used.
- Pre-size extra inputs to the layer. Alpha channels are ignored; output is always opaque.

## Controls and formulas

- Water: `wave_height` (default 1) scales height `H=(L-0.5)*wave_height*100` px; `smoothing` (0..100) widens the stencil `d = 1 + 24*smoothing/100`; `refractive_index` (default 1.2; 1 = no distortion) and `water_depth` (default 50) set `kf = depth*(n-1)*0.1`; refraction offset `(-gx*kf, -gy*kf)`.
- Caustics: `focus = clamp(1/max(1 - kf*lap, 0.2), 0.25, 5)`; `caust = clamp(1 + caustics_strength*(focus-1), 0, 8)` when `render_caustics` is on and strength > 0, else 1. Bottom light = `light_intensity*(sh*caust + sp)` with `sh = ambient_light + diffuse_reflection*ndl`, `sp = specular_reflection*ndh^exp`.
- Lighting: `light_type` (Distant Source, Point Source, First Comp Light -> Point Source controls), `light_intensity`, `light_color`, `light_position` [0.5,0.5], `light_depth` 500 (negative = behind layer), `ambient_light`, `diffuse_reflection`, `specular_reflection`, `highlight_sharpness`.
- Bottom: `bottom_scaling` (default 1), `bottom_repeat_mode` (Once/Tiles/Reflected), `bottom_if_layer_differs` (Center/Stretch/Top Left), `blur` (0..20 px, 5-tap weighted cross, grows with depth), `render_caustics`.
- Surface & Sky: `surface_color` (#2f7fa8), `surface_opacity` 0..100 (0 = clear liquid, 100 = sky/surface only), `sky_scaling`, `sky_repeat_mode`, `sky_if_layer_differs`, `sky_intensity`, `convergence` (sky distortion relative to bottom). Final: `mix(bottom_lit, sky * surface_color * light_color * intensity * (sh+sp), so)`, alpha 1.
- Presets: `clear_pool`, `sunlit_shallows`, `tropical_lagoon`, `rough_sea_tiles`, `sky_reflection`, `caustics_only_pass`.
- Two-pass workflow: render with Render Caustics on and Surface Opacity 0, then feed the result as the next Caustics effect's source/bottom with Render Caustics off.
