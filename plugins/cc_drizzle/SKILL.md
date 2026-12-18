---
name: mainfx-cc-drizzle
description: mainfx-cc-drizzle usage notes for the NinoCut MainFX suite.
---

# CC Drizzle

Use `com.themikudev.mainfx.cc_drizzle` for raindrop ripples on ponds, puddles, glass or reflections. It needs no extra inputs.

## Recommended settings

- `--effect-preset light_drizzle` for a subtle rain ambience; `steady_rain`, `heavy_shower` and `pond_rings` cover common intensities.
- Animate `drip_rate`, `displacement`, `ripple_height`, `spreading`, `rippling`, the Light group and Shading controls with keyframes. `longevity` is intentionally non-animatable (documented AE limitation).
- Key parameters: `drip_rate` drops/s (0..60), `longevity` seconds (0.05..20), `rippling` rings (1..8, capped), `displacement` px, `ripple_height` %, `spreading` px radius (cell size = 2*Spreading), `using` Effect Light / AE Lights, `light_intensity`, `light_color`, `light_type` Distant/Point, `light_height`, `light_position`, `light_direction`, `ambient`, `diffuse`, `specular`, `roughness` (opposite of shininess), `metal` (0 = light-colored highlight, 100 = layer-colored).
- AE Lights cannot read composition lights in NinoCut; it disables the Light group and shades with flat white Ambient.
- Cost is fixed: 3x3 cell evaluations and 1 bilinear source tap per pixel. Ripples only reach Spreading pixels and the 3x3 lattice covers that fully; at most one active drop per cell.
