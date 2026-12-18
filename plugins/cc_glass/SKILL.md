---
name: mainfx-cc-glass
description: mainfx-cc-glass usage notes for the NinoCut MainFX suite.
---

# CC Glass

Use `com.themikudev.mainfx.cc_glass` to give a layer a glassy refracted look. Pass a bump image with `--effect-input bump=<image>` (required, role map; author it at layer size; pass the source itself to mimic AE's Current layer default). Key params: `property` (Red, Green, Blue, Alpha, Luminance, Lightness, Hue, Saturation), `softness` 0..100 px, `height` 0..200%, `displacement` 0..100 px (source lookup shifted by -Displacement * slope), `using` Effect Light or AE Lights (AE Lights ignores the Light group and gives flat ambient-only shading because NinoCut has no AE light objects), `light_type` Distant Light (`light_direction` -135 = upper-left + `light_height`) or Point Light (`light_position` normalized vec2 + `light_height`), `light_intensity` 0..400%, `light_color`, and Shading `ambient` 35, `diffuse` 65, `specular` 45, `roughness` 25 (lower = sharper highlight), `metal` 0 (light-colored highlight) .. 100 (layer-colored highlight). Presets: default, smooth_glass, deep_glass, frosted, glossy_bevel, chrome_metal, point_light, top_light, ae_lights_ambient, hue_bump.
