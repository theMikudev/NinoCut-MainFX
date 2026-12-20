---
name: mainfx-universe-channel-blur
description: mainfx-universe-channel-blur usage notes for the NinoCut MainFX suite.
---

# Channel Blur (transition)

Clean-room Universe Channel Blur transition (`com.themikudev.mainfx.universe_channel_blur`). Two inputs: implicit `source` (clip A) and required `to` (clip B, role image). Output `rgba8`, same dimensions.

- Animate `completion` 0..100 and pass `--effect-input to=<clipB.png>`. 0 returns source, 100 returns to exactly; mid-transition blurs R/G/B channels along `blur_angle` (default 45 deg), scaled exponentially by `blur_main` (2^main - 1), and blends the clips.
- Per-channel amounts: `red_blur`, `green_blur`, `blue_blur` (0..10, default 0). `blur_main` 0 disables channel blurs.
- Extra controls: `brightness_boost` / `contrast_boost` (0..2, peak mid-transition), `soften` (0..10, 5-tap cross blur), `dolly` (0..100, zooms only clip A up to 1.5x at midpoint).
- Presets: `cyan_streaks`, `warm_wash`, `rgb_split_smear`, `soft_dolly`, `clean_soften`.
- Clean-room: 9-tap Gauss-Hermite directional kernels (active channel = 18 bilinear reads for both clips), single-pass boost, 5-read soften; endpoints short-circuit. Alpha uses the largest channel sigma.
