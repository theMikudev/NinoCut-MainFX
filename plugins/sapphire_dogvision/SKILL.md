---
name: mainfx-sapphire-dogvision
description: mainfx-sapphire-dogvision usage notes for the NinoCut MainFX suite.
---

# DogVision

Use `com.themikudev.mainfx.sapphire_dogvision` (catalog `fx-sapphire-dogvision`) for the clean-room Sapphire 2027 DogVision effect: a two-color-channel approximation of canine (yellow/blue) color vision.

- Defaults: Channels Yellow-Blue, Rotate Channels 0, Blur Channel1 0, Blur Channel2 0, Mix Original 0, Brightness 1, Offset Darks 0, Saturation 1, Weight Source R/G/B 1, Opacity Normal, Mask Use Luma, Blur Mask 0.05, Invert Mask off, NinoCut `use_mask` off.
- Formula (clean-room): straight source RGB `S` (Normal: rgb/alpha; All Opaque: stored RGB, alpha 1; As Premult: stored RGB, result clamped to alpha). Scale by Weight Source -> NTSC YIQ; rotate (I,Q) by Rotate Channels degrees; project chroma onto pair axis u (Yellow-Blue (0.718,-0.696), Cyan-Red (-0.943,-0.334), Magenta-Green (0.464,0.886)): Channel1 = max(p,0), Channel2 = max(-p,0); optional 5-tap Gaussian cross blur per channel (sigma px = Blur Channel * 8, capped 32 px); recombine `p = ch1 - ch2`, chroma = p*u, RGB = Y + inverse YIQ; then Brightness, Saturation around Rec.709 luma, Offset Darks * clamp(1 - luma, 0, 1), Mix Original (`out = result*(1 - m) + S*m`; 1 = original, negative exaggerates), optional mask, opacity output.
- Optional mask: pass `--effect-input mask=<image.png>` and set `use_mask: true`. White = DogVision result, black = source. Mask Use Luma = Rec.709 luma of stored RGB, Alpha = mask alpha. Blur Mask -> 3x3 bilinear Gaussian grid with sigma px = Blur Mask * 8; Invert Mask flips after blur.
- Caps: Rotate -360..360, Blur Channel1/2 0..4, Mix Original -4..4, Brightness 0..10, Offset Darks -8..2, Saturation -2..8, source weights -4..4, Blur Mask 0..4, colors 0..1. Output premultiplied RGBA8, same dimensions. Mocha/host UI/motion blur/OCIO not implemented.
- Presets: `default_dog_vision`, `dichromatic_strong`, `cyan_red_world`, `magenta_green_dream`, `soft_blue_yellow`, `warm_weighted_dog`; `masked_dog_portrait` and `premult_masked_alpha` need `--effect-input mask=...`.
- Clean-room approximations (YIQ rotation, axis vectors, channel projection/blur, Offset Darks weighting) are documented in README.md. Single direct shader; no passes; blur and mask taps skipped unless enabled.
