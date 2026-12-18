---
name: mainfx-sapphire-scanlines
description: mainfx-sapphire-scanlines usage notes for the NinoCut MainFX suite.
---

# ScanLines

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_scanlines` (effect name `ScanLines`) recreates a color-TV-monitor scan-line look from the documented Boris FX Sapphire 2027 ScanLines controls.

## When to use

- Retro CRT / VHS / arcade monitor styling of footage, titles or UI.
- Tilting or vertical scan lines with `lines_angle` (0 horizontal, 90 vertical).
- Broken RGB convergence with `shift_red` / `shift_green` / `shift_blue` (e.g. -0.33, 0, 0.33).
- Region-limited application via `--effect-input mask=<png>` (white = effect, black = source; `invert_mask` flips it).

## Key controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| lines_frequency | float | 50 | 1..1000 (lines) | Number of scan lines across the frame height along the axis perpendicular to the lines (>= 1; values below 1 are clamped to 1 in the shader). |
| lines_sharpness | float | 1 | 0..10 | Scales the severity and edge steepness of the lines. 0 disables the scan-line pattern completely; values >= 1 reach full modulation depth (0..1 multiplier) and keep sharpening the transition edges. |
| lines_angle | float | 0 | -360..360 (degrees) | Rotation of the scan-line pattern in degrees. 0 gives horizontal lines; 90 gives vertical lines. The pattern rotates around the frame center. |
| lines_shift | float | 0 | -100..100 (lines) | Offsets the line pattern along its perpendicular axis in line periods. 1.0 equals 0.0 (one full period). |
| shift_red | float | 0 | -100..100 (lines) | Shifts the red scan-line pattern relative to the green/blue pattern, in line periods (e.g. -0.33 for an out-of-alignment TV look). |
| shift_green | float | 0 | -100..100 (lines) | Shifts the green scan-line pattern relative to the base pattern, in line periods. |
| shift_blue | float | 0 | -100..100 (lines) | Shifts the blue scan-line pattern relative to the base pattern, in line periods (e.g. 0.33). |
| add_noise | float | 0 | 0..10 | Amplitude of deterministic color noise added after the line pattern (each RGB channel gets independent smooth value noise in [-1, 1] scaled by this amount). 0 disables noise; noise animates per frame. |
| noise_freq_rel | float | 1 | 0.01..100 | Noise spatial frequency relative to Lines Frequency (both along and across the rotated line axes). Ignored when Add Noise is 0. |
| brightness | float | 1 | 0..10 | Multiplies the result brightness after the scan-line pattern and noise are applied. |
| scale_color | color | "#ffffff" | color | Per-channel RGB multiplier applied after Brightness (for example yellow [1, 1, 0] zeroes the blue channel). |
| offset | float | 0 | -10..10 | Gray value added to all channels after Scale Color (subtracted when negative). 0.5 is middle gray. |
| gamma | float | 1.5 | 0.1..10 | Gamma curve applied after Offset as pow(max(v, 0), 1 / Gamma). Values above 1 lift middle grays to compensate the darkening of the scan lines. |
| saturation | float | 1 | 0..10 | Scales color saturation around Rec.709 luma (0.2126 R + 0.7152 G + 0.0722 B). 0 yields monochrome, 1 is unchanged. |
| smooth_source | float | 0 | 0..200 (pixels) | Blurs the source with a capped separable 3-tap Gaussian (offsets -sigma, 0, +sigma along each axis) before scan lines are applied. 0 skips blurring. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha handling. Normal: unpremultiply, process straight color, re-premultiply and keep source alpha. As Premult: process the premultiplied RGB directly and keep source alpha. All Opaque: treat RGB as straight opaque color, ignore source alpha and output alpha 1. |
| mask_use | enum | "Luma" | Luma, Alpha | Channel read from the optional mask input: Luma = Rec.709 luminance of straight RGB, Alpha = mask alpha. |
| blur_mask | float | 0.05 | 0..200 (pixels) | Blurs the sampled mask value with the same capped 3-tap separable Gaussian before use. Only affects renders that supply the mask input. |
| invert_mask | bool | false | bool | Inverts the mask so the effect is applied to black mask areas and the source is kept in white areas. Ignored when no mask input is supplied. |
| show_lines_angle | bool | false | bool | After Effects on-screen widget toggle (Show Lines Angle). Stored for manifest compatibility; it has no pixel effect in NinoCut. |

## Presets

- **crt_classic**: Classic horizontal CRT monitor scanlines with light animated color grain.
- **rgb_misaligned**: Out-of-alignment television: red and blue scan lines shifted -0.33 and +0.33 periods.
- **vertical_blinds**: Vertical scan lines (Lines Angle 90) with mild desaturation and light grain.
- **soft_interlace**: Fine, subtle high-frequency interlace pattern.
- **green_phosphor**: Monochrome-green CRT terminal look with lifted noise floor.
- **bold_television**: Thick tilted lines with stronger grain, higher saturation and a pre-smoothed source.
- **monochrome_scanlines**: Saturated-free black and white monitor scan lines.

## Examples

- Default look: `--effect-plugin com.themikudev.mainfx.sapphire_scanlines`
- CRTs with grain: add `--effect-preset crt_classic`
- Out-of-alignment tube: add `--effect-preset rgb_misaligned`
- Vertical lines: add `--effect-preset vertical_blinds`
- Masked application: add `--effect-input mask=matte.png` (keep `mask_use` Luma or Alpha as needed; `blur_mask` softens the matte)
- Animation: `lines_shift` is animatable and 1.0 equals 0.0, so keyframing it from 0 to 1 rolls the pattern by one full line; `lines_sharpness` 0 fades the scan lines out completely.

## Notes

- Alpha: default `opacity` = Normal keeps premultiplied output; `as_premult`-style behavior is available through the opacity option values "As Premult" and "All Opaque" (the latter outputs alpha 1).
- `gamma` (default 1.5) lifts midtones to compensate the darkened line gaps; `show_lines_angle` is a no-op widget toggle.
- Runs in 5 passes with fixed 3-tap capped Gaussian blurs; safe for 64x64 renders and every preset.
