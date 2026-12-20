---
name: mainfx-bcc-detail
description: mainfx-bcc-detail usage notes for the NinoCut MainFX suite.
---

# BCC+ Detail

Use `com.themikudev.mainfx.bcc_detail` for clean-room selective sharpening / smoothing with three detail layers.

- `coarse`, `medium`, `fine` (-100..100%, defaults 0 / 15 / 25): positive sharpens, negative smooths, -100 removes a band, +100 doubles it. `radius` 0..40 px (default 2): axial taps at +/-R, diagonal at +/-1.5R; approximate scales 0.87R / 1.34R / 1.89R. Values of radius < 0.25 px pass through.
- `gang` is a host UI slider-ganging flag and has no shader effect; set the three values explicitly (overall_sharpen preset does).
- Optional matte: `enable` true restricts the detail by `extract_on` (Luminance, Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow), `position` 0..100 (default 50), `range` 0..100 (default 50; 100 = all pixels), `blur` 0..100 matte edge softness (component-space, no extra taps).
- `mix_with_original` 0..100 (0 = adjusted, 100 = source; zero-tap at >=99.999%). Alpha is preserved and adjusted RGB is clamped to alpha. `gpu_rendering` is host-only no-op.
- Fuel: active path = 8 nearest neighbour taps x 4 channels = 32 reads; early-outs (all amounts 0, radius < 0.25, alpha 0, matte 0, Mix 100%) skip all neighbour taps. No bilinear taps.
- Approximations: single 9-sample compact filterbank (not a multi-pass Gaussian pyramid); matte Blur is component-space edge softening, not spatial blur; coarse support spans ~2.1R.
- Presets: fine_crisp, texture_pop, clarity_boost, overall_sharpen, soften_skin, highlights_only, chroma_select, noir_smooth.
