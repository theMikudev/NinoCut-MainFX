# DogVision

NinoCut MainFX clean-room effect `com.themikudev.mainfx.sapphire_dogvision` (catalog `fx-sapphire-dogvision`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **DogVision** effect (Other Stylize category, plug-in identifier S_DogVision). No Sapphire source code was copied; formulas not published by Boris FX are clean-room choices documented below.

## Behavior

DogVision produces a two-color-channel version of the input image approximating how dogs' limited color vision (two receptors, for yellow and blue) might perceive it. Channels selects the complementary pair: Yellow-Blue, Cyan-Red or Magenta-Green.

## Clean-room formulas

- **Source / Opacity:** RGBA8 is premultiplied. `Normal` recovers straight RGB `S = clamp(rgb / a, 0, 1)` (0 when `a <= 0.00001`), works in straight RGB and re-premultiplies by unchanged alpha. `All Opaque` ignores alpha, treats stored RGB as straight and outputs alpha 1. `As Premult` works on stored RGB and clamps the result to source alpha, keeping alpha.
- **Weight Source R/G/B:** pre-scales working RGB: `W = S * (wr, wg, wb)`.
- **Rotate Channels:** hue-shifts the chroma by rotating the NTSC YIQ (I, Q) plane by `radians(mod(Rotate Channels, 360))`: `Y = 0.299R + 0.587G + 0.114B`, `I = 0.596R - 0.274G - 0.322B`, `Q = 0.211R - 0.523G + 0.312B`; `(I', Q')` = rotation of `(I, Q)` by the angle.
- **Two-channel projection (dichromatic step):** each pair defines a unit axis `u` in the (I, Q) chroma plane pointing toward its first color — Yellow-Blue `u = (0.718, -0.696)` (toward yellow [1,1,0]), Cyan-Red `u = (-0.943, -0.334)` (toward cyan [0,1,1]), Magenta-Green `u = (0.464, 0.886)` (toward magenta [1,0,1]). Projection `p = I'*ux + Q'*uy`. Channel1 = `max(p, 0)` (yellow/cyan/magenta channel), Channel2 = `max(-p, 0)` (blue/red/green channel). Chroma perpendicular to the axis is discarded, which is what limits the result to two complementary color channels.
- **Blur Channel1 / Blur Channel2:** optional 5-tap Gaussian cross (center weight 1, four cardinal taps at `step = clamp(sigma * 0.7, 1, 12)` px, neighbor weight `exp(-0.5 * step² / sigma²)`, normalized) applied to the projected channel value, `sigma = clamp(Blur Channel, 0, 4) * 8` px (0..32 px). Taps recompute the projection at neighboring pixels. Off at default 0.
- **Reconstruction:** `p' = Channel1_blurred - Channel2_blurred`, chroma `(I'', Q'') = p' * u`, center luminance `Y` kept: `R = Y + 0.956 I'' + 0.621 Q''`, `G = Y - 0.272 I'' - 0.647 Q''`, `B = Y - 1.106 I'' + 1.703 Q''`.
- **Brightness, Saturation, Offset Darks:** result *= Brightness; saturation scales chroma around Rec.709 luma `L = 0.2126R + 0.7152G + 0.0722B`: `out = L + Saturation*(result - L)`; Offset Darks adds `Offset Darks * clamp(1 - L, 0, 1)` to each channel (weighted toward darker regions, negative increases contrast).
- **Mix Original:** `out = mix(result, S, m) = result*(1 - m) + S*m` with `m = Mix Original` and `S` the original straight source: 0 = two-color result, 1 = original, negative extrapolates to exaggerate the dog-vision effect. Clamped to 0..1.
- **Mask:** optional `mask` matte, active when `use_mask` is on and a mask is supplied. White = DogVision result, black = source. Luma = Rec.709 luma of stored mask RGB; Alpha = mask alpha. `Blur Mask` sigma px = `clamp(Blur Mask, 0, 4) * 8` (0..32 px), normalized 3x3 bilinear-tap Gaussian grid (nearest below sigma 0.05 px); `Invert Mask` flips after blur.
- **Neutral/early-outs:** blur loops are skipped when Blur Channel1/2 <= 0.001; mask taps are skipped unless `use_mask` is on and a mask is supplied.

## Parameters

| Param | Default | Range | Notes |
| --- | --- | --- | --- |
| `channels` | Yellow-Blue | Yellow-Blue / Cyan-Red / Magenta-Green | Two-channel pair |
| `rotate_channels` | 0 | -360..360 (doc: any) | Hue rotation in degrees |
| `blur_channel1` | 0 | 0..4 (sigma x8 px) | Smooths channel 1 |
| `blur_channel2` | 0 | 0..4 (sigma x8 px) | Smooths channel 2 |
| `mix_original` | 0 | -4..4 (doc: any) | 1 = original, negative exaggerates |
| `brightness` | 1 | 0..10 (doc: 0+) | Result gain |
| `offset_darks` | 0 | -8..2 | Dark-region gray offset |
| `saturation` | 1 | -2..8 | Chroma scale |
| `weight_source_r/g/b` | 1 | -4..4 (doc: any) | Pre-scale source channels |
| `opacity` | Normal | All Opaque / Normal / As Premult | Alpha handling |
| `use_mask`, `mask_use`, `blur_mask`, `invert_mask` | false, Luma, 0.05, false | | Optional mask |

## Presets

- `default_dog_vision` - documented Sapphire defaults.
- `dichromatic_strong` - Yellow-Blue, Mix Original -0.35, Saturation 1.6, Brightness 1.05, Offset Darks 0.05.
- `cyan_red_world` - Cyan-Red pair, Saturation 1.3.
- `magenta_green_dream` - Magenta-Green, Rotate 18, 1.2 px channel blurs, Saturation 1.5, Brightness 1.1, Mix Original -0.2.
- `soft_blue_yellow` - Yellow-Blue, Rotate -25, 2.8 px channel blurs, Saturation 1.25, Offset Darks 0.08, Mix Original 0.15.
- `warm_weighted_dog` - Rotate 40, weights R 1.2 / G 0.9 / B 0.8, Saturation 1.2, Mix Original -0.15.
- `masked_dog_portrait` - Luma mask, 16 px blur (supply `--effect-input mask=...`).
- `premult_masked_alpha` - Cyan-Red, Rotate 10, Opacity As Premult, Alpha mask, 12 px blur (supply `--effect-input mask=...`).

## Inputs / Output

- Input 0: `source` (RGBA8 premultiplied). Optional: `mask` (role `matte`).
- Output: RGBA8 premultiplied, same dimensions.

## Limitations

Mocha, host preset UI, motion blur, OCIO and other shared Sapphire controls are not implemented. The YIQ rotation, channel-pair axis vectors, two-channel projection/blur/reconstruction, Offset Darks weighting and soft mask mapping are clean-room approximations not published by Boris FX; they reproduce the documented behavior (two-channel yellow/blue-like perception) rather than Sapphire's internal algorithm. Fuel: single direct shader, no passes; channel blur loops only run when their Blur Channel is > 0.001, mask taps only when enabled and supplied.
