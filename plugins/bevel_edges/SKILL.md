---
name: mainfx-bevel-edges
description: mainfx-bevel-edges usage notes for the NinoCut MainFX suite.
---

# Bevel Edges

Use `com.themikudev.mainfx.bevel_edges` for picture-frame/chisel edge bevels on rectangular or full-frame layers. A bounds pass finds the rectangular alpha bounding box; the shader ramps bevel height from each of the four rectangle borders over `edge_thickness` px (0..40) with slope `bevel_height / edge_thickness` (height 0..20 px), lights it with `light_angle` (0 right, 90 top, 135 upper-left), `light_color`, `light_intensity` 0..5, `ambient` 0..2, and mixes with the original using `blend_with_original` 0..100%. Alpha is preserved. Non-rectangular alpha gets a rectangle bevel, so prefer bevel_alpha for text/cutouts. Presets: ${presets.map(p => p.name).join(', ')}.
