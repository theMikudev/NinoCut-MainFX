---
name: mainfx-cc-mr-smoothie
description: mainfx-cc-mr-smoothie usage notes for the NinoCut MainFX suite.
---

# CC Mr. Smoothie

Use `com.themikudev.mainfx.cc_mr_smoothie` to turn a layer into flowing two-color gradient patterns. Pass a flow image with `--effect-input layer=<image>` (required, role map; author it at layer size; pass the source itself to mimic AE's Current layer default). The gradient endpoints are the source colors sampled at `sample_a` (default [0.25, 0.5]) and `sample_b` (default [0.75, 0.5]), normalized to the layer. Key params: `property` (Red, Green, Blue, Alpha, Luminance default, Lightness, Hue, Saturation), `softness` 0..100 px (blurs the flow channel), `phase` -360..360 degrees (shifts s = fract(flow + phase/360)), `color_loop` AB, BA, ABA (default, smooth ping-pong) or BAB. Output alpha is the source pixel alpha. Presets: default, linear_ab, reverse_ba, bouncy_bab, phase_90, smooth_flow, sharp_bands, hue_flow, saturation_flow, red_channel.
