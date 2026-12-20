---
name: mainfx-bcc-rgb-pixelnoise
description: mainfx-bcc-rgb-pixelnoise usage notes for the NinoCut MainFX suite.
---

# BCC RGB PixelNoise

Use `com.themikudev.mainfx.bcc_rgb_pixelnoise` to add deterministic per-pixel RGB or luminance noise (Continuum BCC RGB PixelNoise, BCC Stylize). Single direct shader, zero texture taps, alpha preserved.

## Key parameters
- `percentage` 0..100 (default 100): share of pixels whose gate hash passes and receive noise; outside pixels are unchanged.
- `luma_noise` (default false): on = one signed delta added equally to R/G/B using `noise` 0..100 (default 20), preserving colour differences.
- `red_noise`, `green_noise`, `blue_noise` 0..100 (default 20): channel amplitudes when `luma_noise` is off.
- `lock_noise_ratio` (default false): off = independent per-channel hashes; on = one shared signed hash scaled by each channel amount (equal amounts = pure luminance noise; unequal amounts = linked-ratio colour bias).
- `clipping` (default true): true = clamp 0..1; false = modulo wrap `v - floor(v)`.
- `random_seed` int 0..100000 (default 1), `perturbation` 0..100 (default 0), `perturbation_seed` int 0..100000 (default 0): seed selection and frame/time drift.

## Presets
`clean_rgb`, `luma_noise`, `locked_luma`, `subtle_grain`, `heavy_static`, `digital_wrap`, `sparse_salt`.

## Notes
- No extra inputs, no passes, no loops; inactive paths early-out.
- Premultiplied RGBA8 in/out, source dimensions, source alpha preserved. Transparent pixels are untouched.
- Seed mixing, hash lanes and perturbation formula are clean-room approximations documented in README.md; GPU Rendering/PixelChooser/Mocha/Compare Mode are not implemented.
