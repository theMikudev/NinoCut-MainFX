# Invert

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_invert` - a clean-room, multi-pass v3 remake of the documented Boris FX Sapphire 2027 effect **Invert** (catalog `fx-sapphire-invert`, Sapphire Adjust submenu, plug-in identifier `S_Invert`), implemented only from public research notes and control descriptions. No Boris FX source code, binaries, or presets were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Behavior

Invert reverses the source clip's colors, turning black into white and white into black. It can separately invert luma, chroma, each RGB channel and alpha, optionally apply Remult By Alpha, apply basic color correction to the inverted result (Scale Lights, Tint Lights, Tint Darks, Offset Darks, Saturation), and restrict the effect through an optional Mask matte (Mask Use Luma/Alpha, Blur Mask, Invert Mask).

### Research basis and clean-room choices

The public Sapphire documentation documents the controls, modes and these defaults/ranges: Invert Luma on, Invert Chroma on, Invert Red/Green/Blue off, Invert Alpha off, Remult By Alpha off, Scale Lights 1 (0 or greater), Tint Lights [1 1 1], Tint Darks [0 0 0], Offset Darks 0 (-8..2), Saturation 1 (-2..8), Mask Use Luma, Blur Mask 0.05 (0 or greater), Invert Mask off, and Mask defaults to None (white areas use the result, black areas use the Source). Internal formulas, color space, ordering, blur kernel and the exact luma-only / chroma-only behavior are not published; the following clean-room definitions are exact for this plugin.

## Formula (clean-room definition)

1. **Unpremultiply source** - stored RGBA is premultiplied. With source alpha `A = clamp(a, 0, 1)`, straight source color is `S = clamp(RGB / A, 0, 1)` when `A > 1e-5`, otherwise `S = (0, 0, 0)`.
2. **Luma/chroma inversion** - decompose straight `S` in a Rec.709 luma + opponent chroma space:
   - `Y = 0.2126*R + 0.7152*G + 0.0722*B`, `Cb = B - Y`, `Cr = R - Y`.
   - **Invert Luma** on: `Y = 1 - Y`. **Invert Chroma** on: `Cb = -Cb`, `Cr = -Cr`.
   - Reconstruct `R0 = Y + Cr`, `B0 = Y + Cb`, `G0 = (Y - 0.2126*R0 - 0.0722*B0) / 0.7152`.
   - With both toggles on this is exactly `(R0, G0, B0) = (1 - R, 1 - G, 1 - B)`; with both off it returns `S`. Invert Luma alone keeps chroma and reverses brightness; Invert Chroma alone keeps luma and mirrors the chroma vector (hue complement).
3. **Per-channel toggles** - `R1 = InvertRed ? 1 - R0 : R0` (likewise Green and Blue). Because the toggle flips the already-inverted value, turning Invert Red on while Invert Luma and Invert Chroma are on gives `1 - (1 - R) = R`, i.e. red is un-inverted as documented; with only one of luma/chroma on, the toggle still flips that channel of the stage result.
4. **Saturation** - decompose `(R1, G1, B1)` into `Y1, Cb1, Cr1`, scale chroma by `Saturation` clamped to -2..8: `Cb2 = Cb1*Sat`, `Cr2 = Cr1*Sat`, then reconstruct `R2 = Y1 + Cr2`, `B2 = Y1 + Cb2`, `G2 = (Y1 - 0.2126*R2 - 0.0722*B2) / 0.7152`. Saturation 0 leaves luminance-only gray, so the only color afterwards can come from the tint colors; negative values mirror chroma sign and scale its magnitude.
5. **Lights** - `RGB3 = RGB2 * clamp(ScaleLights, 0, 16) * TintLights` (Tint Lights is multiplicative, tinting brighter regions).
6. **Darks** - with `L = clamp(0.2126*R3 + 0.7152*G3 + 0.0722*B3, 0, 1)`, darkness `D = 1 - L`. `RGB4 = RGB3 + (TintDarks + OffsetDarks) * D`, where Offset Darks is the same gray value added to each channel. Negative Offset Darks lowers shadows more than highlights (increasing contrast); positive lifts them. Final straight color `c = clamp(RGB4, 0, 1)`.
7. **Alpha** - `Aout = InvertAlpha ? 1 - A : A`.
8. **Remult By Alpha and premultiplied output** - NinoCut stores premultiplied RGBA. With Remult By Alpha off, the corrected straight color `c` is premultiplied once by the output alpha: `effectRGB = c * Aout`. With Remult By Alpha on, `c` is first scaled by `Aout` once more, so `effectRGB = c * Aout^2` (extra holdout on semi-transparent pixels; identical at alpha 1).
9. **Mask matte** - active only when `use_mask` is on. Sample the optional `mask` input at `(x, y)` and extract `m0 = MaskUse == Luma ? 0.2126*Mr + 0.7152*Mg + 0.0722*Mb : Ma` from the stored (premultiplied) mask values. If `BlurMask > 0.001`, blur `m0` with a separable 5-tap Gaussian: horizontal then vertical passes, offsets `k*sigma` for `k = -2..2`, weights `exp(-0.5*k^2)` normalized by their sum, `sigma = clamp(BlurMask, 0, 16)` pixels, clamped edges. Clamp to 0..1; if Invert Mask is on, `m = 1 - m`. Otherwise `m = 1`. Final output: `out = mix(sourcePremultiplied, effectPremultiplied, m)` on R, G, B and alpha, so white mask uses the result and black mask keeps the source.

**Default result:** all documented defaults invert luma and chroma, keep alpha, apply no correction and no mask, yielding the classic RGB negative `outRGB = (1 - S) * A` with alpha unchanged (for opaque pixels, `1 - RGB`).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| invert_luma | bool | true | bool | Inverts brightness (Rec.709 luma): Y -> 1 - Y. On together with Invert Chroma gives a full RGB negative; uncheck Invert Chroma to invert only luma. |
| invert_chroma | bool | true | bool | Inverts chroma (opponent chroma Cb, Cr -> -Cb, -Cr). On together with Invert Luma gives a full RGB negative; uncheck Invert Luma to invert only chroma. |
| invert_red | bool | false | bool | Toggles inversion of the red channel after the luma/chroma stage. With Invert Luma and Invert Chroma both on, enabling this un-inverts red back to the source value. |
| invert_green | bool | false | bool | Toggles inversion of the green channel after the luma/chroma stage. With Invert Luma and Invert Chroma both on, enabling this un-inverts green back to the source value. |
| invert_blue | bool | false | bool | Toggles inversion of the blue channel after the luma/chroma stage. With Invert Luma and Invert Chroma both on, enabling this un-inverts blue back to the source value. |
| invert_alpha | bool | false | bool | Inverts alpha: Aout = 1 - source alpha. Corrected straight RGB is premultiplied by the new alpha for output. |
| remult_by_alpha | bool | false | bool | When on, scales the corrected straight RGB by the final alpha once more before NinoCut premultiplied output (effective premultiplied RGB = straight * alpha^2), an extra alpha holdout on semi-transparent pixels. No effect at alpha 1. |
| scale_lights | float | 1 | 0..16 (x) | Scales the saturated RGB result before Tint Lights and the dark-region additions. 1 = neutral. Clamped to 0..16 (NinoCut cap for the documented 0-or-greater range). |
| tint_lights | color | "#ffffff" | color (#rrggbb) | Multiplies the lit result by this color, tinting the lighter regions. Default #ffffff (1,1,1) is neutral. |
| tint_darks | color | "#000000" | color (#rrggbb) | Color added to the darker regions, weighted by darkness D = 1 - clamp(luma, 0, 1). Default #000000 is none; a dark red-orange gives a negative-film look. |
| offset_darks | float | 0 | -8..2 (normalized gray) | Gray value added to the darker regions, weighted by the same darkness D. Negative values lower shadows and increase contrast; positive values lift shadows. Documented range -8..2. |
| saturation | float | 1 | -2..8 (x) | Scales chroma of the inverted result (documented range -2..8); negative values mirror chroma sign. At 0 source chroma is removed, so only brightness and the tint colors remain. |
| use_mask | bool | false | bool | NinoCut-specific gate for the optional mask matte input. Leave off when no mask is supplied (unbound optional inputs sample as 0). When on, final = mix(source, effect, matte); off applies the effect everywhere, modelling the documented Mask default of None. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input becomes a monochrome matte: Luma uses Rec.709 luminance of the stored RGB channels; Alpha uses only the stored alpha channel. |
| blur_mask | float | 0.05 | 0..16 (pixels (Gaussian sigma)) | Gaussian blur sigma applied to the extracted matte before use (separable 5-tap, offsets -2..+2 sigma). Has no effect unless use_mask is on. Clamped to 0..16 px (NinoCut cap); values <= 0.001 disable blur. |
| invert_mask | bool | false | bool | Inverts the extracted (and optionally blurred) matte, m -> 1 - m, so the effect applies where the mask is black instead of white. |

## Alpha and premultiplication

Inputs are premultiplied RGBA8. Straight RGB is recovered before inversion and color correction. Alpha is unchanged unless Invert Alpha is on; RGB is re-premultiplied by the final output alpha. Remult By Alpha adds one extra factor of the final alpha to straight RGB (effective premultiplied RGB `c * alpha^2`) for semi-transparent holdout. With Invert Alpha on, an opaque pixel (alpha 1) becomes alpha 0 and transparent black (alpha 0) becomes opaque; the RGB is computed from the unpremultiplied source and then premultiplied by the new alpha. Mask blending interpolates premultiplied RGBA between source and effect, so partial masks produce valid premultiplied results.

## Defaults, caps and approximations

- Defaults and numeric ranges above come from the public Sapphire 2027 documentation. Clean-room choices not specified there: Rec.709 opponent luma/chroma space, the exact inversion/reconstruction formulas, Saturation applied to chroma of the inverted result before tint additions, Tint Lights as a multiplicative scale, Tint Darks and Offset Darks weighted by darkness `1 - clampedLuma`, the 5-tap Gaussian matte blur, and the Remult By Alpha mapping to NinoCut's premultiplied output.
- **Scale Lights** is clamped to 0..16 (NinoCut cap for the documented 0-or-greater range). **Blur Mask** is clamped to 0..16 px sigma (NinoCut cap for the documented 0-or-greater range); 0 or <= 0.001 disables matte blur. **Saturation** -2..8 and **Offset Darks** -8..2 use the documented ranges.
- Luma-only inversion and low/zero saturation can produce out-of-gamut intermediate values; they are carried in float until the final clamp to 0..1 and RGBA8 quantization.
- **Mask Use Luma** reads Rec.709 luminance of the stored premultiplied mask RGB channels (not unpremultiplied); use an opaque grayscale mask when RGB alone should control Luma mode. **Mask Use Alpha** reads stored mask alpha only. The matte is sampled 1:1 in source pixel coordinates (assume the mask has the source dimensions).
- **`use_mask`** is a NinoCut-specific switch: DSL v3 cannot tell an unbound optional image input from a black one (unbound inputs sample as 0), so masking must be enabled explicitly. Its default off corresponds to the documented "Mask defaults to None".
- Host-only Sapphire controls (Load/Save Preset, Mocha tracking/mask, motion blur, OCIO/color management) are not part of this effect; use NinoCut's own masking and preset mechanisms. Results are clean-room approximations and are not pixel-identical to Boris FX Sapphire.

## Performance and limits

Four passes total (three small matte passes `mask_prep`, `mask_h`, `mask_v` plus the final `shader`; limit is 8). Color processing is closed-form per pixel with no source resampling. Worst-case matte sampling is 14 taps per pixel: 3 bilinear mask channel taps for Luma extraction, 5 horizontal + 5 vertical bilinear taps for Blur Mask, and 1 final pass read; Alpha mode uses 1 extraction tap and Blur Mask <= 0.001 uses single reads. This is comfortably within the 200M/frame fuel budget at 64x64 and at larger frames, with no unbounded loops. Deterministic and non-temporal.

## Presets

- `classic_negative` - documented defaults; full RGB negative.
- `chroma_only` - hue complement keeping luma.
- `luma_only` - brightness negative keeping chroma.
- `uninvert_red` - full negative with red un-inverted.
- `negative_film` - warm lights, dark red-orange darks, negative Offset Darks, saturation 0.85.
- `warm_tint_mono` - Saturation 0, warm tint colors only.
- `boosted_negative` - Scale Lights 1.35, Saturation 1.6, cool lights, violet darks.
- `alpha_invert_remult` - Invert Alpha + Remult By Alpha.
- `masked_warm_negative` - warm negative through the optional `mask` input (Mask Use Luma, Blur Mask 0.5 px); pass `--effect-input mask=<image>`.
- `masked_alpha_holdout` - optional `mask` input alpha, blurred at sigma 1 px and inverted (requires `--effect-input mask=<image>`).

## Build

`Build.exe --dir plugins\sapphire_invert --check --json` then `Build.exe --dir plugins\sapphire_invert --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation.
