---
name: mainfx-bcc-artists-poster
description: mainfx-bcc-artists-poster usage notes for the NinoCut MainFX suite.
---

# BCC Artists Poster

Use `com.themikudev.mainfx.bcc_artists_poster` to reduce an image to eight poster colors (black, red, green, blue, cyan, magenta, yellow, white) by thresholding each channel, with an NTSC-safe palette by default, Black handling and light blur controls.

## Key parameters
- `black_mode` "Color" | "Transparent" | "Mix Layer" (default "Color"), `black_color` #000000, `black_mix` 0..100 (100 = original black pixels, 0 = new black per mode).
- `ntsc_safe` (default true): studio-swing NTSC-safe palette (luma 16..235, chroma 0.80); off = pure RGB corners.
- `red_threshold` / `green_threshold` / `blue_threshold` 0..1 (default 0.5); `color_soften` 0..100 (default 0).
- `pre_blur` / `post_blur` / `blur_transparency` 0..100 (default 0): compact 2-tap horizontal blurs (pre/post RGB and output alpha).
- `mix_with_original` 0..100 (default 0 = posterized, 100 = source).
- Optional input `mix_layer` (background, not required) for `black_mode="Mix Layer"`; falls back to `black_color` if absent.

## Presets
`classic_ntsc`, `pure_rgb`, `transparent_black`, `soft_pastel`, `warm_black`, `soft_blur_poster`, `deep_contrast`.

## Notes
- Single pass, source-sized premultiplied RGBA8; default path has zero extra taps; blur modes add one nearest RGB tap each when active.
- NTSC-safe constants, soften curve, neighbor post-blur rule and 2-tap blur are clean-room approximations documented in README.md.
