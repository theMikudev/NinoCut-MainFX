---
name: mainfx-calculations
description: mainfx-calculations usage notes for the NinoCut MainFX suite.
---

# Calculations

Use `com.themikudev.mainfx.calculations` (AE Calculations) to combine channels of two layers with blend modes. Required input: `--effect-input second_layer=layer.png` (1:1 bilinear sample; same size as source recommended; Stretch is AE parity only). Params: `input_channel` / `second_layer_channel` (RGBA, Gray, Red, Green, Blue, Alpha), `invert_input` / `invert_second_layer` (extracted values become 1-value; coverage alpha unchanged), `second_layer_opacity` (0..100%, default 100; 0 = second layer no influence), `stretch_second_layer` (parity only), `preserve_transparency` (keep original source alpha), `blend_mode` (23 modes: Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Darken, Lighten, Difference, Classic Difference, Exclusion, Color Burn, Classic Color Burn, Color Dodge, Classic Color Dodge, Hue, Saturation, Color, Luminosity). Formula: Extract channels (Gray = Rec.709 luminance; Alpha puts alpha in RGB), apply W3C source-over composite with blend: ao = as + ab*(1-as); Co = as*(1-ab)*Cs + as*ab*B(Cb,Cs) + (1-as)*ab*Cb, with as = second_alpha * opacity. Defaults: RGBA/RGBA, opacity 100, Normal, preserve off. Presets cover every blend mode plus gray_overlay_50, red_green_screen, invert_input_add, invert_second_normal, preserve_alpha_overlay; always supply second_layer.
