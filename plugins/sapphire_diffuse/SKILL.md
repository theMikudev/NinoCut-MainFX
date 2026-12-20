---
name: mainfx-sapphire-diffuse
description: mainfx-sapphire-diffuse usage notes for the NinoCut MainFX suite.
---

# Diffuse

Use `com.themikudev.mainfx.sapphire_diffuse` (catalog `fx-sapphire-diffuse`) to scramble/diffuse source pixels (Sapphire 2027 Diffuse clean-room remake).

- Defaults: Diffuse Amount 0.2, Rel Amount [1, 1], Wrap X/Y Reflect, Crop Top/Bottom/Left/Right 0, use_mask off, Mask Use Luma, Blur Matte 0, Invert Matte off.
- Radius: `R = min(Diffuse Amount * matte, 10) * 0.25 * min(width, height)` px (cap 256 px); horizontal/vertical displacement amplitudes are `R * RelAmount.x/y`. A smooth hash value-noise jitter field (cell size clamp(R*0.35, 2, 128) px) displaces a bounded 5-tap bilinear average (centre 0.36 + four diagonals 0.16 each at ±R*0.35 px). Static, not animated.
- Wrap X/Y: No (transparent beyond the crop rect), Tile (repeat cropped rect), Reflect (mirror cropped rect). Crop Top/Bottom/Left/Right crop the processed source rectangle; with Wrap No pixels outside it are transparent.
- Matte: add `--effect-input mask=<png>` and set `use_mask: true`; the matte **scales Diffuse Amount** (gray scales the amount directly, no cross-fade; matte 0 = identity). Mask Use Luma (Rec.709 of straight RGB) / Alpha, Invert Matte, Gaussian Blur Matte (5-tap separable approximation, sigma px).
- Neutral early-out: effective amount <= 0 -> source unchanged (except No-wrap outside crop = transparent).
- Presets: `documented_defaults`, `horizontal_streak`, `vertical_tear`, `pixel_scramble_tile`, `soft_matte_wipe` (needs mask), `no_wrap_crop_edges`, `inverted_matte_edges` (needs mask).
- Output: premultiplied RGBA8, same dimensions. Cost: 3 matte passes (only sample with an active mask) + 8 hash2 + 5 bilinear RGBA taps per pixel; constant fuel independent of radius, fixed 5-iteration loops only. Not render-verified in the clean-room authoring pass; jitter basis/radius/tap layout are clean-room approximations.
