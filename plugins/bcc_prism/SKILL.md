---
name: mainfx-bcc-prism
description: mainfx-bcc-prism usage notes for the NinoCut MainFX suite.
---

# BCC Prism

Use `com.themikudev.mainfx.bcc_prism` for prismatic color aberration with radial/spiral depth smearing (Continuum BCC+ Prism, BCC Stylize). Single direct shader, up to 17 bilinear depth taps, 24 apply modes, alpha preserved.

## Key parameters (21)
- Effect Controls: `smooth_mode` Automatic | Manual (default Automatic); `smoothness` int 2..17 (default 9, Manual taps only); `weight` 0..100 (default 75; layers = round(mix(3, taps, weight/100)), low = stepped 3-layer prism, high = smooth).
- Prism Colors Group: `short_color` (#ffd7c2), `mid_color` (#dcffe2), `long_color` (#c7dcff) — triangular tint bands at depth u=0 / 0.5 / 1.
- Transformation Group: `global_transform` 0..200 % (default 100; scales deviation from neutral, 0 = identity early-out); `lock_center` (default true); `center_start`, `center_end` vec2 [0..1] (default [0.5,0.5]); `scale_start` (1), `scale_end` (1.12) 0.1..4; `angle_start` (-10), `angle_end` (10) -360..360°; `offset_start` (-6), `offset_end` (6) -128..128 px radial; `falloff` -100..100 (positive moves samples toward End).
- Output/Apply: `blend_mode` 24 modes (default Normal): Normal, Darken, Multiply, Color Burn, Linear Burn, Lighten, Screen, Color Dodge, Add, Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Difference, Exclusion, Subtract, Divide, Hue, Saturation, Color, Luminosity, Hard Mix; `apply_mix` 0..100 % (default 0 = Normal, skips blend math); `edge_mode` Transparent | Repeat | Reflect (default Repeat); `mix_with_original` 0..100 % (default 0; 100 = source).

## Presets
`classic_prism`, `rgb_split`, `spiral_smear`, `directional_fan`, `screen_glow`, `stepped_manual`, `soft_ghost`.

## Notes
- No extra inputs, passes, buffers, state or functions performed outside the single shader loop. Automatic taps 3..9 from displacement; Manual 2..17; Weight may reduce layers to 3. Each layer is 4 bilinear scalar source fetches (R,G,B,A); Transparent mode skips out-of-frame layers.
- Clean-room approximations: triangular depth-color bands, radial-offset formulation, Falloff exponent, Automatic tap heuristic, Weight layer-count quantization, Photoshop-style non-separable blend math, and 24-mode standard set. Allow Resizing (AE-only) and GPU Rendering/PixelChooser/Mocha/Compare Mode are not implemented. Full formulas and fuel notes in README.md.
