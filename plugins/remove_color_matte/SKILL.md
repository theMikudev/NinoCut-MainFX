---
name: mainfx-remove-color-matte
description: mainfx-remove-color-matte usage notes for the NinoCut MainFX suite.
---

# Remove Color Matting

Use `com.themikudev.mainfx.remove_color_matte` to strip a premultiplied matte/background color from semi-transparent pixels (alpha unchanged, no alpha creation). Formula on premultiplied RGBA: outRGB = inRGB - (1 - alpha) * background_color; equivalent to straight F = (P - (1 - alpha) * B) / alpha re-premultiplied by alpha. `background_color` defaults to #000000; `clip_hdr_values` defaults to true and clamps RGB to 0..1 (off leaves raw values unclamped in the shader, but RGBA8 output still quantizes to 0..1). White matte example: alpha 0.5, background #ffffff, input RGB (0.6,0.7,0.8) -> output RGB (0.1,0.2,0.3), alpha 0.5. Presets: black_matte, white_matte, green_matte, white_matte_unclipped.
