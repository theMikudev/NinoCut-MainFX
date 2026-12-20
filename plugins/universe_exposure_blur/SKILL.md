---
name: mainfx-universe-exposure-blur
description: mainfx-universe-exposure-blur usage notes for the NinoCut MainFX suite.
---

# Exposure Blur (transition)

Clean-room Universe Exposure Blur transition (`com.themikudev.mainfx.universe_exposure_blur`). Inputs: implicit `source` (clip A) and required `to` (clip B, role image). Output `rgba8`, same dimensions.

- Animate `completion` 0..100; 0 returns source, 100 returns to exactly, mid-transition blurs and boosts exposure.
- Exposure: `exposure` 0..8 stops (default 2), gain = 2^(exposure * sin(pi*progress)); 8 blows out to white.
- Blur: `proportional` (default true) uses `blur` (default 0.5) for both axes; off uses `horizontal_blur` (default 6) and `vertical_blur` (default 3). Sigma = 4 * amount * envelope px (cap 48). `zoom_blur` 0..100 adds a 9-tap radial zoom blur.
- `dolly` 0..100 zooms only clip B about the centre (max 1.5x at midpoint). `color_strength` 0..100 + `tint` (default #40e0d0 turquoise) add an overtone. `blend_mode`: Normal / Add / Screen / Overlay over the original source pixel.
- Presets: `exposure_default`, `zoom_blur`, `cool`, `horizontal_streak`, `soft_whiteout`.
- Clean-room: 9-tap Gauss-Hermite kernels for H/V plus a 3-tap radial zoom kernel (center 0.5, +/-1 0.25) for fuel safety; endpoints short-circuit all passes. Verified all presets/default pass at 64x64 on CLI 1.8.0.
