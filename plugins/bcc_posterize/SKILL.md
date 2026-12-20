---
name: mainfx-bcc-posterize
description: mainfx-bcc-posterize usage notes for the NinoCut MainFX suite.
---

# BCC Posterize

Use `com.themikudev.mainfx.bcc_posterize` to reduce each color channel to a small number of discrete levels with optional softness, bias, deterministic level scrambling and compact pre/post blur.

## Key parameters
- `lock_level_count` (default true): when on, `red_levels` drives R, G and B; turn off to use `green_levels` / `blue_levels` independently.
- `red_levels` / `green_levels` / `blue_levels` 2..64 (default 8).
- `red_bias` / `green_bias` / `blue_bias` -100..100 (default 0): shifts thresholds by up to one level step.
- `red_soften` / `green_soften` / `blue_soften` 0..100 (default 0): widens hard steps into smoothstep transitions.
- `pre_blur` / `post_blur` 0..100 (default 0): compact 2-tap horizontal blur before/after quantization.
- `red_scramble` / `green_scramble` / `blue_scramble` 0..100, `maximum_scramble` 0..100 (default 50, percent of N-1 steps), `random_seed` 0..9999 (default 1): deterministic seeded level scrambling.
- `mix_with_original` 0..100 (default 0 = posterized, 100 = source).

## Presets
`classic_8`, `rgb_levels`, `bold_three`, `soft_pastel`, `blurred_ten`, `scrambled_8`.

## Notes
- Single pass, closed-form per channel; alpha preserved (premultiplied RGBA8, dimensions same).
- Zero extra taps unless Pre/Post Blur are non-zero (early-out at 0; each active blur adds one nearest RGB neighbour fetch).
- `hash2` scramble, bias units and the 2-tap horizontal blur are clean-room approximations documented in README.md.
