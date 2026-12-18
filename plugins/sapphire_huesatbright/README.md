# HueSatBright

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_huesatbright` (catalog `fx-sapphire-huesatbright`). Clean-room 1:1 remake of Boris FX Sapphire 2027 **HueSatBright** (S_HueSatBright, Adjust category), built only from public documentation:

- https://borisfx.com/documentation/sapphire/ae/huesatbright/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/documentation/sapphire/ae/summary-index/

No Sapphire source code was used. The public docs list the controls, defaults, ranges and qualitative behavior but not the internal formulas, so all formulas below are an honest clean-room choice consistent with the documented behavior.

## Behavior and formulas

RGB is processed in straight (unpremultiplied) form and re-premultiplied by the unchanged source alpha. The controls apply in the documented parameter order and can be used in combination or individually:

1. **Hue Shift** `h` (revolutions, -1..1): convert straight RGB to HSV, rotate hue `h' = mod(h_hsv + hue_shift, 1)`, reconstruct RGB with the same HSV value `max` and HSV saturation. Achromatic pixels are unchanged. 1.0 = 360 degrees (red to green to blue to red).
2. **Preserve Luma** (off): when on, `Y0 = 0.2126 sr + 0.7152 sg + 0.0722 sb` (original straight RGB) and `Y1` (hue-shifted RGB); if `Y1 > 1e-5`, RGB is multiplied by `Y0 / Y1`. Off leaves the hue-shifted brightness untouched.
3. **Saturation** `s` (-2..8, default 1): `Y = 0.2126 r + 0.7152 g + 0.0722 b`; `rgb' = Y + (rgb - Y) * s`. 0 gives monochrome, negative values invert chroma, above 1 intensifies color.
4. **Brightness** `b` (0..8 in NinoCut, default 1; docs say "0 or greater"): `rgb' = rgb * b`.
5. **Scale Colors** `[cr, cg, cb]` (default [1, 1, 1], alpha component ignored): per-channel multiply `rgb' = rgb * c`. Numeric color values may exceed 1.0; yellow [1, 1, 0] scales blue to 0.
6. **Offset Darks** `o` (-8..2, default 0): `w = clamp(1 - Y, 0, 1)` from the current Rec.709 luma `Y`; `rgb' = rgb + o * w` added equally to all channels. Positive lifts darker regions with a gray value; negative deepens darks and increases contrast. (Clean-room weighting; docs only say "adds this gray value to the darker regions".)
7. **Clamp** straight RGB to 0..1, then **Mask** blend: `out = mix(source_straight, result, m) * source_alpha`, `out_alpha = source_alpha`. White mask areas use the result, black areas use the source. Without a mask, `m = 1` (full effect).

## Alpha and color

- Input and output are premultiplied RGBA8. The shader unpremultiplies (`straight = clamp(premult / alpha, 0, 1)`, 0 when alpha = 0), adjusts straight RGB, and re-premultiplies by the original alpha.
- **Alpha is never modified** by Hue Shift, Preserve Luma, Saturation, Brightness, Scale Colors, Offset Darks or the Mask blend. Fully transparent pixels remain transparent (RGB 0).
- Luma weights are Rec.709 (0.2126, 0.7152, 0.0722) throughout.
- RGBA8 output quantizes and clamps to 0..1.

## Mask input

Optional input `mask` (role matte, `--effect-input mask=<image>`) is sampled at the pixel:

- **Mask Use** = `Luma`: `m = 0.2126 R + 0.7152 G + 0.0722 B` of the stored mask RGB; `Alpha`: `m = A`.
- **Invert Mask** (off): `m = 1 - m`.
- **Blur Mask** (default 0.05, 0..8 px in NinoCut): separable sparse 3-tap Gaussian with weights `[exp(-0.5), 1, exp(-0.5)] / (1 + 2 exp(-0.5))` at offsets `(-sigma, 0, +sigma)` horizontally (pass `hsb_mask_h`) then vertically (shader), bilinear sample, clamp at edges. sigma = `blur_mask` pixels. At 0 all taps coincide and the blur is an identity. It has no effect unless the mask is used.
- `mask_enabled` (**Use Mask Input**, default off) is a NinoCut adaptation: the DSL cannot detect whether an optional input is connected and a missing image input samples as 0, so enable this when supplying `mask`. Off = Sapphire's "Mask defaults to None" (full effect).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| hue_shift | float | 0 | -1..1 (revolutions) | Shifts hue in revolutions (1.0 = 360 degrees: red to green to blue to red) via HSV hue rotation. |
| preserve_luma | bool | false | bool | Rescale the hue-shifted RGB so its Rec.709 luminance equals the original pixel luminance. |
| saturation | float | 1 | -2..8 (x) | Scales chroma around Rec.709 luminance: 0 is monochrome, negative values invert chroma, above 1 intensifies color. |
| brightness | float | 1 | 0..8 (x) | Scales RGB brightness of the result (NinoCut upper bound 8.0). |
| scale_colors | color | [1,1,1,1] | color | Per-channel RGB multiplier applied to the result. Numeric values may exceed 1.0; the alpha component is ignored. |
| offset_darks | float | 0 | -8..2 | Adds this gray value weighted by darkness (1 - Rec.709 luma, clamped 0..1) to all RGB channels; negative values deepen darks and increase contrast. |
| mask_enabled | bool | false | bool | NinoCut adaptation: enable the optional Mask input. Off means Mask = None (full effect); keep off when no mask is supplied because a missing input samples as 0. |
| mask_use | enum | "Luma" | Luma, Alpha | Luma uses Rec.709 luminance of the Mask RGB channels; Alpha uses only the Mask alpha channel. |
| blur_mask | float | 0.05 | 0..8 (pixels) | Gaussian sigma in pixels for the capped 3-tap separable blur of the scalarized Mask input before use (no effect when the mask is disabled). |
| invert_mask | bool | false | bool | Inverts the Mask input so the effect applies to black mask areas instead of white. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Layer to adjust (premultiplied RGBA8). |
| mask | matte | no | Optional matte; used only when `mask_enabled` is on. See Mask input above. |

## Presets

- `warm_grade`: Warm white balance: slightly stronger saturation and brightness with red gain and blue reduction.
- `vivid_pop`: Punchy color with extra saturation, brightness and slightly crushed darks.
- `monochrome`: Saturation 0 turns the image into Rec.709 luminance grayscale.
- `invert_chroma`: Negative saturation (-1) inverts the chroma while keeping luminance structure.
- `hue_120_preserve_luma`: Rotate hue by 1/3 revolution (120 degrees) with Preserve Luma on.
- `crushed_darks`: Deeper shadows via negative Offset Darks with boosted saturation.
- `lifted_teal`: Lifted shadows with positive Offset Darks and a cool teal Scale Colors bias.
- `masked_boost`: Saturation/brightness boost gated by the Mask input using Mask Use Luma, 2 px mask blur, not inverted.
- `masked_invert_alpha`: Hue shift plus saturation gated by the inverted Mask alpha with a 4 px mask blur.

## Limits and approximations

- **Clean-room math**: HSV hue rotation, Rec.709 saturation/brightness/offset formulas and the `offset_darks * (1 - luma)` darkness weight are clean-room choices; Sapphire's exact internal formulas are undocumented. Numerical output is therefore not bit-identical to Boris FX Sapphire.
- **Caps**: `brightness` is capped at 8.0 and `blur_mask` at 8.0 px in the manifest (docs say "0 or greater"); `hue_shift`, `saturation` and `offset_darks` use the documented ranges. `scale_colors` has no numeric bounds (numeric color array, values above 1 allowed).
- **Mask blur** is a capped 3-tap separable sparse Gaussian in pixels rather than an exact large-kernel Gaussian; the docs do not state units or kernel for Blur Mask.
- **Mocha and shared suite controls** (Mocha Project/Blur Mocha/Mocha Opacity/Invert Mocha/Resize Mocha/Shift Mocha/Dilate Mocha/Dilation Quality/Bypass Mocha/Show Mocha Only/Combine Masks, Load/Save Preset buttons, host motion blur, OCIO) are not exposed; the optional `mask` matte input with Luma/Alpha, Invert and Blur covers the documented input mask path.
- **Fuel**: closed-form shading with 2 rgba32f passes plus the final shader; worst-case about 9 bilinear/nearest input taps per pixel (3-4 for mask scalarization, 3 horizontal + 3 vertical mask blur taps), no loops beyond fixed taps, so every preset and default stays far below the 200M fuel budget.
