---
name: mainfx-cc-blobbylize
description: mainfx-cc-blobbylize usage notes for the NinoCut MainFX suite.
---

# CC Blobbylize

Use `com.themikudev.mainfx.cc_blobbylize` to turn a source layer into a glossy, blobby shaded cutout stenciled by a separate blob image: pass the stencil with `--effect-input blob_layer=<image>` (required, role map; size it to the layer). Choose `property` (Red, Green, Blue, Alpha, Luminance, Lightness), blur it with `softness` 0..100 px (higher = rounder/deeper blobs), and erode with `cut_away` 0..100% (0 = keep stencil, 100 = empty frame). Lighting: `using` Effect Light (uses Light group) or AE Lights (Light group ignored, ambient-only because NinoCut has no AE lights); `light_type` Distant Light uses `light_direction` (-135 = upper-left) + `light_height`; Point Light uses `light_position` normalized vec2 + `light_height`; `light_intensity` 0..400%, `light_color`. Shading: `ambient` 35, `diffuse` 65, `specular` 45, `roughness` 25 (lower = sharper highlight), `metal` 0 (light-colored highlight/plastic) .. 100 (layer-colored highlight/metal). Presets: default, soft_jelly, deep_blob, glossy_plastic, liquid_metal, cut_half, point_light, hard_rim, top_light, luminance_stencil, ae_lights_ambient.
