---
name: mainfx-sapphire-solarize
description: mainfx-sapphire-solarize usage notes for the NinoCut MainFX suite.
---

# Solarize

Clean-room NinoCut v3 effect `com.themikudev.mainfx.sapphire_solarize` (catalog fx-sapphire-solarize, inspired by Sapphire 2027 Solarize). Per-channel fold: f = (s > threshold) ? 1 - s : s on unpremultiplied source RGB; then Saturation e = Y + saturation * (f - Y) with Rec.709 luma Y = 0.2126 f_r + 0.7152 f_g + 0.0722 f_b; optional Invert e = 1 - e; Brightness e *= brightness; Offset Darks e += offset_darks; clamp to 0..1; re-premultiply by source alpha (alpha unchanged). Defaults: threshold 0.5, saturation 1, invert false, brightness 2, offset_darks 0, mask_use Luma, blur_mask 0.05, invert_mask false, use_mask false. With defaults a channel c becomes 2c for c <= 0.5 and 2(1 - c) for c > 0.5. Threshold 0 with brightness 1 approximates a negative; threshold 1 leaves the input unchanged.

Optional mask: only used when enabled. Pass `--effect-input mask=./mask.png` and set `{"use_mask": true}` (default off applies the effect to the whole frame). Mask Use Luma (default) takes Rec.709 luma of unpremultiplied mask RGB; Alpha uses mask alpha. Blur Mask runs a separable 5-tap Gaussian (weights 0.1353, 0.6065, 1, 0.6065, 0.1353 at offsets k * sigma, k = -2..2, sigma = blur_mask * min(width, height) pixels, clamp edges). Invert Mask flips the blurred mask. White mask = effect result, black = source, blended per premultiplied channel; alpha stays source alpha.

Presets: classic (defaults), negative (threshold 0, brightness 1), pastel (threshold 0.55, saturation 0.4, brightness 1.4, offset_darks 0.15), vivid_pop (threshold 0.42, saturation 1.6, brightness 2.2, offset_darks -0.05), inverted_chroma (threshold 0.5, saturation -1, brightness 2), invert_result (threshold 0.5, invert true, brightness 1.6, offset_darks 0.05). Example: `--effect-plugin com.themikudev.mainfx.sapphire_solarize --effect-preset vivid_pop`. Clean-room notes: hard threshold, Rec.709 luma, 5-tap fixed blur approximation, uniform Offset Darks pedestal, bounded parameter ranges, RGBA8 output, alpha preserved.
