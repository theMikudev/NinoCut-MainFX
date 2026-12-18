---
name: mainfx-cc-plastic
description: mainfx-cc-plastic usage notes for the NinoCut MainFX suite.
---

# CC Plastic

Use `com.themikudev.mainfx.cc_plastic` to emboss or gloss a layer with lit plastic shading. Pass a bump image with `--effect-input bump=<image>` (required, role map; author it at layer size; pass the source itself to mimic AE's Current layer default). Key params: `property` (Red, Green, Blue, Alpha, Luminance, Lightness), `softness` 0..100 px, `height` 0..200%, `cut_min`/`cut_max` 0..100% (remap = clamp((h - min)/(max - min), 0, 1); Min > Max inverts the bump; equal values flatten it), `using` Effect Light or AE Lights (AE Lights disables the Light group: flat white ambient only), `light_type` Distant Light (`light_direction`, `light_height`) or Point Light (`light_position`, `light_height`), `light_intensity`, `light_color`, `ambient_light_color`, and Shading `ambient` 35, `diffuse` 65, `dust` 20 (subtle grainy wrapped diffuse), `specular` 45, `roughness` 25, `metal` 0..100. Presets: default, matte_emboss, shiny_plastic, glossy_wrap, brushed_metal, dusty_surface, cut_band, inverted_cut, point_light, ae_lights_ambient, deep_height.
