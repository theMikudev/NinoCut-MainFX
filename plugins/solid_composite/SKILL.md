---
name: mainfx-solid-composite
description: mainfx-solid-composite usage notes for the NinoCut MainFX suite.
---

# Solid Composite

Use `com.themikudev.mainfx.solid_composite` (AE Solid Composite) to composite a full-frame color solid behind the source. No extra inputs.

- `source_opacity` 0..100% (default 100), `opacity` 0..100% (default 100, solid opacity), `color` (default #000000), `blending_mode`.
- Blending Mode options: Normal, Darken, Multiply, Color Burn, Linear Burn, Lighten, Screen, Color Dodge, Add, Overlay, Soft Light, Hard Light, Difference, Exclusion, Subtract, Hue, Saturation, Color, Luminosity (default Normal; W3C/Photoshop formulas with solid as backdrop Cb and source as top Cs; AE does not enumerate its list).
- Formula: rgb_out = As*(1-Ao)*s + As*Ao*B + (1-As)*Ao*C, a_out = As + Ao*(1-As), with As = source_alpha * source_opacity/100 and Ao = opacity/100.
- Defaults composite the source over opaque black (transparent areas turn black). Lower `opacity` for a see-through solid.
- Presets: black_backdrop, white_backdrop, soft_black, fade_to_black, multiply_solid, screen_tint, color_solid.
- Example: `--effect-preset white_backdrop` or `--effect-params '{"color":"#3366cc","opacity":50}'`.
