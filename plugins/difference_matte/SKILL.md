---
name: mainfx-difference-matte
description: mainfx-difference-matte usage notes for the NinoCut MainFX suite.
---

# Difference Matte

Use `com.themikudev.mainfx.difference_matte` to key a source against a background-only comparison image.

- Required extra input: difference (role image, required true). Pass `--effect-input difference=plate.png`. Every render needs it.
- Controls: view (Final Output, Matte Only), if_layer_sizes_differ (Center, Stretch To Fit; limitation: both sample the difference input 1:1 at source coordinates because NinoCut DSL v3 has no extra-input dimension query), matching_tolerance (0..100, default 10), matching_softness (0..100, default 10), blur_before_difference (0..20, default 0; sigma = value/2, 5-tap separable Gaussian on both layers for comparison only).
- Formula: d = Euclidean distance of straight RGB / sqrt(3). T=tol/100, S=soft/100; keep matte = 0 for d<=T, else clamp((d-T)/(S*(1-T)),0,1); hard step at S=0; T=0 keys exact matches only, T=1 keys all. Final Output preserves straight source RGB premultiplied by source_alpha*keep; Matte Only outputs opaque grayscale keep.
- Presets: subtle_diff, noisy_plate, strong_key, matte_only, stretch_fit.
- Output is rgba8, same dimensions.
