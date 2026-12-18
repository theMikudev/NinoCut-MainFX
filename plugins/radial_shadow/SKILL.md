---
name: mainfx-radial-shadow
description: mainfx-radial-shadow usage notes for the NinoCut MainFX suite.
---

# Radial Shadow

Use `com.themikudev.mainfx.radial_shadow` to cast a point-light shadow from the layer alpha. `light_source` is a normalized vec2 (default [0.5,0.5]); the alpha silhouette is extruded away from the light along rays by `projection_distance` px (0..500) using a capped 16-step ray march, then blurred with Gaussian `softness` (0..50 px, 5-tap separable). Controls: `shadow_color`, `opacity` 0..100%, `render` (`Regular` or `Glass Edge`), `color_influence` 0..100% (Glass Edge only: semitransparent pixels tint the shadow), `shadow_only`, and `resize_layer` (AE compatibility no-op; output stays source-sized). Source is composited over the shadow. Presets: ${presets.map(p => p.name).join(', ')}.
