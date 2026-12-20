---
name: mainfx-bcc-vector-blur
description: mainfx-bcc-vector-blur usage notes for the NinoCut MainFX suite.
---

# BCC+ Vector Blur

Use `com.themikudev.mainfx.bcc_vector_blur` for clean-room vector-field blur and streaking from an optional `vector_map` image (or the source).

- Vector field: `vector_type` Value (angle = Angular Offset + 360*Cycles*map value; magnitude from Bias peak + Falloff) or Gradient (central differences at stride 1+Map Softness, direction atan2*Cycles + offset, compressed by Gradient Flattening). `base_map_on`: Red, Green, Blue, Alpha, Luminance, Hue, Saturation.
- Field shape: `blur_length` 0..100 px (default 16), `angular_offset` -180..180, `bias` -1..1 (peak = 0.5*(1+bias)), `falloff` 0..1 (default 0.5), `cycles` 0.125..8, `gradient_flattening` 0..1 (default 0.25), `map_softness` 0..20 px (Gradient widens difference stride; Value uses 5-tap cross when >0).
- Sampling: 9 nearest taps along -0.5..+0.5 of the vector. `edge_mode`: Transparent (fade edges), Repeat (default clamp), Reflect, Wrap, Ignore (drop and renormalize).
- Prism: `prism_enable` tints tap RGB by streak distance using `short_color` (centre, shortest distance), `mid_color` (halfway) and `long_color` (ends); no brightness compensation, alpha untinted. Then `blend_mode` (12 modes) with `blend_mix` 0..100, and `mix_with_original` 0..100. `view`: Output, Processed Map (grayscale strength), Vectors (RGB direction wheel). `gpu_rendering` host-only no-op.
- Input: `--effect-input vector_map=map.png` optional map role; absence falls back to source. `--effect-input` not required.
- Fuel: probes 4 reads (Value default) or 20 reads (5-tap); Output +9 nearest source taps = 36 reads. Early-outs at blur_length~0, Mix 100%, zero vector strength. No bilinear taps.
- Approximations: sparse 9-tap streak; clean-room formulas for values/gradient/cycles/flattening/prism; 12 of vendor's 24 blend modes; no full pre-blur of map.
- Presets: value_swirl, gradient_streak, prism_trails, soft_value, gradient_wrap, transparent_blur, screen_composite, processed_map_view, vectors_view.
