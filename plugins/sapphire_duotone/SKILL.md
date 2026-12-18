---
name: mainfx-sapphire-duotone
description: mainfx-sapphire-duotone usage notes for the NinoCut MainFX suite.
---

# DuoTone

Use `com.themikudev.mainfx.sapphire_duotone` (catalog `fx-sapphire-duotone`) for the clean-room Sapphire 2027 DuoTone effect: maps source brightness between Color0 (dark) and Color1 (bright).

- Defaults: Color1 [1, 0.9, 0.8], Color0 [0, 0, 0.2], Invert off, Threshold 0.5, Softness 1, Mix With Source 0, Mask Use Luma, Blur Mask 0.05, Invert Mask off, NinoCut `use_mask` off.
- Formula: Rec.709 luma `Y` of straight source RGB; `t = clamp((Y - Threshold)/Softness + 0.5, 0, 1)`; `D = mix(Color0, Color1, t)`; optional Invert gives `1 - D`; final straight RGB `mix(S, D, (1 - MixWithSource) * mask)`, re-premultiplied by source alpha. Source alpha is copied unchanged.
- Optional mask: pass `--effect-input mask=<64x64 mask.png>` and set `use_mask: true`. Mask Use Luma uses Rec.709 luminance of straight mask RGB; Alpha uses mask alpha. Blur Mask is a capped 5-tap separable Gaussian with sigma = Blur Mask pixels; Invert Mask flips black/white after blur. With `use_mask` off, mask controls have no effect.
- Caps: Threshold -4..4, Softness 0.001..100, Blur Mask 0..100 px, colors clamped 0..1. Output is premultiplied RGBA8, same dimensions. Mocha/tracking and host UI shared controls are not implemented.
- Presets: `classic_duotone`, `cyanotype`, `sepia_print`, `inverted_contrast` (no mask); `masked_luma_blur`, `masked_alpha_inverted` (supply `--effect-input mask=...`).
- Clean-room math not published by Boris FX is documented in README.md. Max mask-path sampling is 15 input/pass taps per pixel (12 in Alpha mode).
