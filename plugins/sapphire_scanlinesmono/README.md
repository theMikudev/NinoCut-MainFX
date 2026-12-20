# ScanLinesMono

Clean-room NinoCut MainFX v3 effect `com.themikudev.mainfx.sapphire_scanlinesmono` - a single-shader remake of the documented Boris FX Sapphire 2027 **ScanLinesMono** effect (Other Stylize) built only from public documentation summaries and parameter descriptions. No vendor code, binaries or presets were used.

- Plugin id: `com.themikudev.mainfx.sapphire_scanlinesmono`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` and optional matte `mask` (`--effect-input mask=<png>`)

## Behavior and clean-room math

ScanLinesMono is the monochrome counterpart to ScanLines: it multiplies the source by a black-and-white scan-line pattern and can add grainy noise.

1. **Working color / Opacity.** `Normal` unpremultiplies the RGBA8 source, processes straight RGB and re-premultiplies; alpha is copied. `As Premult` processes stored premultiplied RGB directly and keeps alpha. `All Opaque` treats stored RGB as opaque, ignores alpha and outputs alpha 1.
2. **Smooth Source.** When > 0, the premultiplied source is softened by a capped 4-tap bilinear box at `(x±r, y±r)`, equal weight 0.25, `r = smooth_source` pixels; the result is re-unpremultiplied in Normal mode.
3. **Scan-line pattern.** With center `c`, angle `θ = lines_angle·π/180`, `u = (x-cx)cosθ + (y-cy)sinθ` along the lines and `q = -(x-cx)sinθ + (y-cy)cosθ` across them, frequency `f = max(lines_frequency,1)`, reference height `H`, phase `φ = lines_shift + q·f/H` and `w = 0.5 + 0.5·cos(2π·fract(φ))`. With sharpness `S = max(lines_sharpness,0)`, `k = 0.5/(1+7S)` and depth `d = clamp(S,0,1)`, the line profile is `L = 1 - d·(1 - smoothstep(0.5-k, 0.5+k, w))`. `L` is 1 on a bright line center and 0 in a dark gap; S = 0 disables the pattern.
4. **Pattern color.** Clean-room tinting: `P = mix(Color0, Color1, L)` per RGB channel, applied as a multiplier: `C = sourceWorkingRGB · P`. With defaults Color1 = white and Color0 = black this is the classic 0..1 scan-line multiplier; other pairs tint gaps/lines. (The documentation describes Color1/Color0 as the brighter/darker pattern colors but not the exact blend formula.)
5. **Add Noise.** When > 0, one deterministic smooth value-noise sample `g = (noise2(u·nf+41.7, q·nf+17.3, frameSeed)-0.5)·2·AddNoise` is added equally to R, G and B, where `nf = f·noise_freq_rel / H` and `frameSeed = (frame mod 4096)·0.618 + 5.9`. This yields animated black-and-white grain.
6. **Grade.** `C ← C·Brightness + Offset`, then gamma `C ← max(C,0)^(1/Gamma)`.
7. **Mask.** When a `mask` input is actually supplied, it is sampled bilinearly (or with a 4-tap box when `blur_mask > 0`), converted by Mask Use (Rec.709 luma of straight RGB, or alpha), inverted when Invert Mask is on, and `out = mix(original source, processed, mask)`. Without a mask input the effect applies fully.
8. **Output.** Clamp 0..1, apply opacity premultiplication, output RGBA8.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| lines_frequency | float | 50 | 1..1000 | Number of scan lines across the frame height along the axis perpendicular to the lines (>= 1; values below 1 are clamped to 1 in the shader). |
| lines_sharpness | float | 1 | 0..10 | Scales the severity and edge steepness of the monochrome lines. 0 disables the scan-line pattern completely; values >= 1 reach full modulation depth and keep sharpening the edges. |
| lines_angle | float | 0 | -360..360 | Rotation of the scan-line pattern in degrees. 0 gives horizontal lines; 90 gives vertical lines. Rotates around the frame center. |
| lines_shift | float | 0 | -100..100 | Offsets the line pattern along its perpendicular axis in line periods; 1.0 equals 0.0 (one full period). |
| add_noise | float | 0 | 0..10 | Amplitude of deterministic animated black-and-white grain added after the line pattern (one value-noise sample in [-1,1] scaled by this amount, added equally to all RGB channels). 0 disables grain. |
| noise_freq_rel | float | 1 | 0.01..100 | Noise spatial frequency relative to Lines Frequency (both along and across the rotated line axes). Ignored when Add Noise is 0. |
| brightness | float | 1 | 0..10 | Multiplies the result brightness after the monochrome line pattern and grain are applied. |
| color1 | color | "#ffffff" | "#ffffff" | The 'brighter' color of the scan-line pattern (default white). Mixed with Color0 by the line profile and multiplied into the source. |
| color0 | color | "#000000" | "#000000" | The 'darker' color of the scan-line pattern (default black). Mixed with Color1 by the line profile and multiplied into the source. |
| offset | float | 0 | -8..2 | Gray value added to all channels after brightness (subtracted when negative). 0.5 is middle gray. |
| gamma | float | 1.5 | 0.1..10 | Gamma applied after Offset as pow(max(v, 0), 1 / Gamma). Above 1 lifts midtones to compensate for the darkened line gaps. |
| smooth_source | float | 0 | 0..200 | Smooths the source before processing with a clean-room 4-tap bilinear box at offsets (+-r, +-r). 0 disables blurring. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha handling. Normal: unpremultiply, process straight color, re-premultiply, keep source alpha. As Premult: process stored premultiplied RGB directly, keep alpha. All Opaque: treat RGB as straight opaque color, ignore source alpha and output alpha 1. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input becomes monochrome: Luma = Rec.709 luminance of its RGB channels; Alpha = alpha channel only. Ignored when no mask input is supplied. |
| blur_mask | float | 0.05 | 0..200 | Softens the sampled mask with the same 4-tap bilinear box as Smooth Source. Only affects renders that supply the mask input. |
| invert_mask | bool | false | false | Inverts the mask so the effect applies to black mask areas and the source is kept in white areas. Ignored when no mask input is supplied. |
| show_lines_angle | bool | false | false | After Effects on-screen widget toggle stored for manifest compatibility; no pixel effect in NinoCut. |

## Presets

- `crt_classic`: Default monochrome CRT scan lines with light animated grain.
- `clean_defaults`: Documented defaults: white-on-black lines, no grain, gamma 1.5.
- `green_phosphor`: Monochrome green CRT terminal look with lifted noise floor.
- `amber_terminal`: Warm amber phosphor monitor with coarse lines and grain.
- `interlace_fine`: Fine, subtle high-frequency interlace pattern.
- `vertical_mono`: Vertical monochrome scan lines (Lines Angle 90) with soft source.
- `bold_television`: Thick tilted lines with strong grain and high contrast.
- `masked_mono`: Scan lines revealed by a blurred mask (supply --effect-input mask=matte.png).

## Inputs

- `source` (implicit): RGBA8 premultiplied frame.
- `mask` (optional, `role: matte`): white = effect result, black = original source; selectable via `mask_use`, softened by `blur_mask`, flipped by `invert_mask`. No mask supplied means full effect.

## Clean-room approximations and fuel

- The exact vendor line profile, tint blend and noise kernel are undocumented; the smooth-step cosine profile, `mix(Color0,Color1,L)` multiplier and single value-noise grain above are clean-room choices.
- `smooth_source` and `blur_mask` use a compact 4-tap box (capped at 200 px) rather than a true Gaussian.
- `show_lines_angle` is an After Effects on-screen widget toggle stored for manifest compatibility; it has no pixel effect.
- Load/Save Preset, Mocha tracking and host on-screen widgets are not implemented.
- Single shader pass. Base cost is 4 channel reads (zero loops); Smooth Source adds 16 reads only when > 0, optional mask adds 4-20 reads only when supplied. Fuel is well under the SDK 1.8.0 budget (`min(2e9, 2e8 + width*height*1024)`); 64x64 renders work.
