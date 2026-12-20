---
name: mainfx-sapphire-scanlinesmono
description: mainfx-sapphire-scanlinesmono usage notes for the NinoCut MainFX suite.
---

# ScanLinesMono

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_scanlinesmono` recreates a black-and-white TV-monitor scan-line look from the documented Boris FX Sapphire 2027 ScanLinesMono controls.

## When to use

- Monochrome CRT / VHS / retro monitor styling of footage, titles or UI.
- Tinted monochrome tubes via `color1` (bright lines) and `color0` (dark gaps): white/black default, green phosphor, amber terminal, sepia, etc.
- Tilted or vertical scan lines with `lines_angle` (0 horizontal, 90 vertical), coarse or fine lines via `lines_frequency`.
- Grainy low-light TV look: raise `add_noise` (added equally to R, G and B; animates per frame) and tune `noise_freq_rel`.
- Region-limited application via `--effect-input mask=<png>` (white = effect, black = source; `invert_mask` flips it).

## Key controls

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

## Examples

- Default look: `--effect-plugin com.themikudev.mainfx.sapphire_scanlinesmono`
- Classic CRT with grain: add `--effect-preset crt_classic`
- Green or amber terminal: `green_phosphor`, `amber_terminal`
- Vertical lines: `vertical_mono`
- Masked application: add `--effect-input mask=matte.png` (choose `mask_use` Luma or Alpha; `blur_mask` softens the matte)
- Animation: keyframe `lines_shift` from 0 to 1 to roll the pattern by one full line; `lines_sharpness` 0 fades the lines out; `add_noise` 0 removes grain.

## Notes

- Clean-room approximations: smooth-step cosine line profile, pattern color `mix(color0,color1,line)` multiplied into the source, 4-tap box smoothing for `smooth_source`/`blur_mask`, one value-noise sample for monochrome grain (see README).
- Single pass, no loops; fuel is small and well within the 200M/frame budget, including 64x64 renders.
- `gamma` (default 1.5) lifts midtones to compensate for darkened line gaps; `show_lines_angle` is a stored no-op widget toggle.
- Output RGBA8 premultiplied, same dimensions; alpha follows `opacity` (Normal/As Premult keep source alpha, All Opaque outputs 1).
