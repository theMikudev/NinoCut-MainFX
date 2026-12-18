---
name: mainfx-cc-hair
description: mainfx-cc-hair usage notes for the NinoCut MainFX suite.
---

# CC Hair

Use `com.themikudev.mainfx.cc_hair` to grow procedural hair, fur, threads or fibers from a layer or mask. Pass the optional height map layer with `--effect-input hairfall_map=<image>` (bright = high, slopes push hair downhill; omit it for flat-map gravity-only fall).

## Recommended settings

- Presets: `natural_brown`, `short_fur`, `long_flow`, `wet_droop`, `constant_growth`, `golden_waves`, `dense_dark`.
- Key params: `length` 1..120 px, `thickness` 0.2..20 px, `weight` 0..100% droop, `constant_mass` (true grows along a static path when animating length), `density` 1..200 (cell size `clamp(18*sqrt(50/density),3,64)` px), `map_strength`, `map_property` (Red/Green/Blue/Alpha/Luminance/Lightness/Hue/Saturation), `map_softness`, `add_noise` (after softness), `color`, `color_inheritance` (0 = Color, 100 = root pixel color), `opacity`.
- Light/Shading group: `light_height`, `light_direction`, `ambient`, `diffuse`, `specular`, `roughness` (opposite of shininess). There is no AE Lights option.
- Source alpha at each follicle root masks growth: transparent areas grow no hair, opaque areas grow everywhere. Output is premultiplied RGBA over the source.
- Animate `weight` for bounce and `length` with `constant_mass=true` to grow hair along a stable path. Keep `length` under about `2.5 * cell` for full-density coverage (5x5 follicle neighborhood cap). Values below thickness 1 can alias: raise density and lower opacity.
