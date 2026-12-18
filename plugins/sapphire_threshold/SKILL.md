---
name: mainfx-sapphire-threshold
description: mainfx-sapphire-threshold usage notes for the NinoCut MainFX suite.
---

# Threshold

Use `com.themikudev.mainfx.sapphire_threshold` (catalog `fx-sapphire-threshold`) as a clean-room replacement for Sapphire 2027 Threshold: per-channel soft thresholding with independent RGB thresholds, saturation, and an optional blurred/inverted Luma or Alpha mask. Alpha is copied unchanged.

## Key controls

- `threshold` (default 0.5, 0..4): midpoint for all channels.
- `threshold_add_color` (default black): raises the threshold per channel, e.g. [0.12, 0.04, 0] delays red/green so highlights tilt cool.
- `softness` (default 0.2, 0.001..1): total transition width; each channel ramps over threshold ± (softness * soft_rel_c)/2. Use 0.001 for crisp 1-bit-looking channels.
- `soft_rel_red` / `soft_rel_green` / `soft_rel_blue` (default 1): per-channel transition-width multipliers (0 = hard step).
- `saturation` (default 1): applied to source RGB around Rec.709 luminance before thresholding; 0 = monochrome, >1 = more independent channel switching.
- `use_mask` + `mask_use` (Luma/Alpha) + `blur_mask` + `invert_mask`: optional `mask` input (`--effect-input mask=<image>`). White = thresholded result, black = source. `use_mask` must be on for the mask to be read; `blur_mask` sigma = value * 8 px via a 3x3 Gaussian tap grid.

## Presets

- `crisp_bw`, `soft_mono`: monochrome luminance thresholds (saturation 0).
- `rgb_poster`: punchy independent RGB threshold.
- `cool_highlights`, `warm_shadows`: split-channel looks via Threshold Add Color.
- `masked_pop`: RGB posterization restricted by the Luma mask (enable and pass the mask input).

## Examples

- Posterized color: `--effect-preset rgb_poster`.
- Animate a soft reveal: keyframe `softness` from 0.001 to 1.0 with linear interpolation while `threshold` stays at 0.5.
- Masked look: `--effect-preset masked_pop --effect-input mask=./mask.png`.
- Crisp luminance key: `--effect-params '{"threshold":0.35,"softness":0.001,"saturation":0}'`.

## Limits

Threshold is capped at 4, soft_rel at 4, saturation at -4..4, blur_mask at 4 (sigma up to 32 px on a fixed 3x3 tap grid). Output is premultiplied RGBA8; alpha is never modified. Unconnected optional mask inputs sample as zero, so keep `use_mask` off unless a mask is supplied.
