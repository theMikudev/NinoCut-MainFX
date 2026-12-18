---
name: mainfx-compound-blur
description: mainfx-compound-blur usage notes for the NinoCut MainFX suite.
---

# Compound Blur

Use `com.themikudev.mainfx.compound_blur` to vary blur strength across the image from a required control map: `--effect-input map=<image>` (pre-size it to the layer). Bright map luminance = more blur, dark = less; set `invert_blur` true to reverse. `maximum_blur` is the local blur radius cap 0..50 px (default 10; sigma = radius/2). `stretch_map_to_fit` is an AE parity checkbox only: NinoCut samples the map 1:1 for both on and off. Separable 9+9-tap Gaussian, clamped edges, alpha blurred with RGB. Presets: default, heavy_smudge, inverted_soft, cap_50, inverted_cap.
