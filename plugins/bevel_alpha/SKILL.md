---
name: mainfx-bevel-alpha
description: mainfx-bevel-alpha usage notes for the NinoCut MainFX suite.
---

# Bevel Alpha

Use `com.themikudev.mainfx.bevel_alpha` for soft alpha-edge bevel lighting on text, logos and cut-out layers (especially when the alpha is detailed or non-rectangular). Controls: `bevel_direction` (`Outward` raised / `Inward` engraved), `light_angle` degrees (0 right, 90 top, 135 upper-left), `light_color`, `light_intensity` 0..5, `ambient` 0..2, `edge_thickness` 0..20 px (bevel width, 8 alpha taps), `blend_with_original` 0..100%. Alpha is preserved; RGB is lit premultiplied. Fully opaque layers bevel along the frame bounding box because out-of-frame alpha samples read 0. Presets: ${presets.map(p => p.name).join(', ')}.
