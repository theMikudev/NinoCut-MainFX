---
name: mainfx-compound-arithmetic
description: mainfx-compound-arithmetic usage notes for the NinoCut MainFX suite.
---

# Compound Arithmetic

Use `com.themikudev.mainfx.compound_arithmetic` (AE Compound Arithmetic) to combine two image layers per pixel. Required image input: `--effect-input second_source=layer.png` (sampled 1:1 bilinear clamp; same size as source recommended because DSL v3 cannot resize). Params: `operator` (Add, Subtract, Multiply, Screen, Overlay, Hard Light, Darker, Lighter, Difference, Maximum, Minimum, Average, Copy, And, Or, Xor), `channels` (RGB, RGBA, Red, Green, Blue, Alpha), `overflow_behavior` (Clip, Wrap, Scale), `stretch_second_source` (AE parity only; both values sample 1:1), `blend_with_original` (0..100%, 100 = source only). Operates on premultiplied values; Wrap is modulo 256 in 8-bit code space (258->2, 256->0, -3->253); Scale normalizes per-pixel min/max of operated RGB/RGBA channels (single-channel Scale falls back to Clip). Bitwise And/Or/Xor use 8-bit quantized code values. Presets: add_clip, add_wrap, add_scale, subtract_clip, multiply_rgb, screen_rgb, overlay_rgb, hard_light_rgb, lighter_rgb, darker_rgb, difference_rgb, average_rgb, copy_second_rgba, and_rgb, or_rgb, xor_rgb, add_blend_half.
