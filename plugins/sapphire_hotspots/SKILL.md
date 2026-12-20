---
name: mainfx-sapphire-hotspots
description: mainfx-sapphire-hotspots usage notes for the NinoCut MainFX suite.
---

# Hotspots

Use `com.themikudev.mainfx.sapphire_hotspots` (catalog `fx-sapphire-hotspots`) for the clean-room Sapphire 2027 Hotspots effect: keeps source-colored areas brighter than a threshold and blacks everything else.

- Defaults: Blur Input 0, Threshold 0.7, Threshold Add Color [0, 0, 0], Saturation 1, Brightness 1, Opacity Normal, Mask Use Luma, Blur Mask 0.05, Invert Mask off, NinoCut `use_mask` off.
- Formula: straight RGB `S` (Normal: rgb/alpha; All Opaque: stored RGB, alpha 1; As Premult: stored RGB, result clamped to alpha). Optional 5-tap Gaussian cross prefilter (sigma = Blur Input px, capped 16). `Y = 0.2126R + 0.7152G + 0.0722B`; `T = max(Threshold + dot(ThresholdAddColor, S), 0)`; hotspot ramp `m = clamp((Y - T)/0.04 + 0.5, 0, 1)`; base = `m*S`; result = `m*Y + Saturation*(m*S - m*Y)`, then multiplied by Brightness. Non-hotspot pixels are black.
- Optional mask: pass `--effect-input mask=<image.png>` and set `use_mask: true`. White uses the hotspot result, black keeps the original source. Mask Use Luma = Rec.709 luma of stored RGB, Alpha = mask alpha. Blur Mask sigma px = Blur Mask * 8 (0..32 px), normalized 3x3 bilinear Gaussian; Invert Mask flips after blur. Without a supplied mask the full-frame effect is used.
- Caps: Blur Input 0..16, Threshold 0..4, Saturation -4..4, Brightness 0..10, Blur Mask 0..4, colors 0..1. Output premultiplied RGBA8, same dimensions. Shared Sapphire host controls (Mocha, presets UI, motion blur, OCIO) are not implemented.
- Presets: `default_hotspots`, `soft_bloom`, `neon_pop`, `warm_only`; `masked_alpha` and `masked_luma_inverted` need `--effect-input mask=...`.
- Clean-room approximations are documented in README.md. Direct single shader; neutral early-outs skip source prefilter at Blur Input 0 and all mask taps when the mask is off.
