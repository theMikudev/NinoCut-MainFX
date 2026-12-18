---
name: mainfx-cc-vector-blur
description: mainfx-cc-vector-blur usage notes for the NinoCut MainFX suite.
---

# CC Vector Blur

Use `com.themikudev.mainfx.cc_vector_blur` to blur along a map-defined vector field. Requires `--effect-input map=<image>` (pre-size it to the layer). Choose `type` (Natural, Constant Length, Perpendicular, Direction Center, Direction Fading), `property` (Red, Green, Blue, Alpha, Luminance, Lightness, Hue, Saturation), `amount` 0..200 px, `angle_offset` in degrees, `ridge_smoothness_revolutions` 0.1..8 (slope gain for slope types, field revolutions for directional types) and `map_softness` 0..20 px. Fixed 9 taps along the vector. Presets: natural_soft, constant_streak, perpendicular_flow, direction_center, direction_fading, red_twist_center, hue_fading, alpha_natural.
