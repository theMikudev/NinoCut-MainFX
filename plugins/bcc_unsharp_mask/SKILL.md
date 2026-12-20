---
name: mainfx-bcc-unsharp-mask
description: mainfx-bcc-unsharp-mask usage notes for the NinoCut MainFX suite.
---

# BCC Unsharp Mask

Use `com.themikudev.mainfx.bcc_unsharp_mask` (clean-room BCC Unsharp Mask) for classic film-style unsharp sharpening with a compact 3x3 binomial blur inside one pass.

- `radius` (0..50 px, default 2): blur sigma; tap step = radius * sqrt(2). 0 disables sharpening.
- `amount` (0..500 %, default 100): out = source + (amount/100) * (source - blurred). 100 = unit gain; 150-250 for soft footage; keep radius 1-2 to limit halos.
- `threshold` (0..255, default 0): per-channel |source - blurred| gate; 2-6 avoids amplifying noise/grain.
- `output_channels`: RGBA (default), RGB, Alpha, or any combination of Red/Green/Blue with or without Alpha. Use Alpha for matte-only crispening; RGB keeps alpha untouched.
- `reduce_flicker`: Off (default), 1-2-1, 2-3-2, 1-1-1 vertical 3-row blend applied after sharpening (softens vertically; 1-1-1 is strongest).
- `mix_with_original` (0..100 %, default 0): 0 = fully sharpened, 100 = original; animate for fades.
- Early-outs: radius < 0.001 or amount < 0.0001 skip the 9-tap blur. Cost: 9 bilinear taps/pixel + pass reads; +8 nearest pass reads when reduce_flicker is not Off.
- Presets: subtle, crisp, wide_halo, alpha_only, rgb_deflicker, soft_mix, alpha_soft_111.
- Approximations: single 3x3 binomial kernel (no wide Gaussian); threshold compared on |diff| 0..255; RGB clamped to output alpha when alpha is sharpened. Pure RGBA8 same-size output.
