---
name: mainfx-sapphire-psykoblobs
description: mainfx-sapphire-psykoblobs usage notes for the NinoCut MainFX suite.
---

# Sapphire PsykoBlobs

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_psykoblobs` (effect name `Sapphire PsykoBlobs`) blends the source with a field of blob elements and colorizes the combined result, recreating the documented Boris FX Sapphire 2027 PsykoBlobs controls.

## When to use

- Psychedelic, boiling blob color fields over footage, titles or luminance ramps.
- Animated spectrum cycling with `phase_speed` (cycles/second via host time; 0 freezes the colors).
- Organic lava-lamp / plasma blobs via `noise_freq`, `noise_freq_relx`, `noise_octaves`, `noise_seed` and `noise_shift`.
- Region-limited application with `--effect-input mask=<png>` (white = effect, black = source; `invert_mask` flips it).

## Key controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| noise_freq | float | 4 | 0.01..64 | Spatial frequency of the blob noise texture in cycles across the frame height. Increase for more blobs. |
| noise_freq_relx | float | 1 | 0.01..64 | Relative horizontal frequency of the noise texture (stretches blobs vertically when increased). |
| noise_octaves | int | 1 | 1..10 | Number of summed fractal noise octaves (1 = smooth blobs, each further octave doubles frequency and halves amplitude; capped at 10). |
| noise_seed | float | 0.23 | 0..1000 | Seed for the blob noise generator; different seeds give different blob layouts. |
| noise_shift | vec2 | [0, 0] | -10..10 | X/Y translation offset of the blob noise texture in pixels. |
| source_blur | float | 0.088 | 0..200 (pixels) | Smooths the source with a capped 3-tap separable Gaussian (sigma in pixels) before blending and colorization. 0 skips the blur passes. |
| source_scale | float | 1 | 0..10 | Scales the source brightness before adding the blob field; the added pattern is not scaled. |
| freq_colors | float | 4 | 0..64 | Frequency of the color pattern: cycles through the spectrum per unit of combined brightness. |
| freq_red | float | 1 | 0..32 | Frequency multiplier for the red color component. |
| freq_green | float | 1.1 | 0..32 | Frequency multiplier for the green color component. |
| freq_blue | float | 1.2 | 0..32 | Frequency multiplier for the blue color component. |
| phase_start | float | 0.5 | -16..16 (cycles) | Phase offset of the color patterns in cycles. |
| phase_speed | float | 1 | -16..16 (cycles/s) | Automatic phase animation speed in cycles per second (added as time * Phase Speed). 0 freezes the colors. |
| phase_red | float | 0 | -16..16 | Phase offset of the red color component in cycles. |
| phase_green | float | 0 | -16..16 | Phase offset of the green color component in cycles. |
| phase_blue | float | 0 | -16..16 | Phase offset of the blue color component in cycles. |
| brightness | float | 1 | 0..10 | Scales the brightness of the colorized result. |
| color | color | #ffffff | — | Per-channel RGB multiplier applied to the colorized result (e.g. yellow [1,1,0] removes blue). |
| offset | float | 0 | -8..2 | Gray value added to the graded result (subtracted when negative). 0.5 is middle gray. |
| saturation | float | 1 | 0..10 | Scales saturation around Rec.709 luma after Color and Offset. 0 yields monochrome, 1 is unchanged. |
| scale_by_source | float | 0 | 0..1 | Scales result brightness down by original source luma as this increases to 1: factor = clamp(src_luma * Scale By Src Amp, 0, 1) ^ Scale By Source. |
| scale_by_src_amp | float | 1 | 0..8 | Amplifies Scale By Source so brighter mids keep full brightness. No effect when Scale By Source is 0. |
| mix_with_source | float | 0 | 0..1 | Interpolates between the colorized result (0) and the original source (1). |
| input_opacity | enum | Normal | All Opaque, Normal, As Premult | Input alpha handling. All Opaque: treat RGB as straight opaque (faster, ignores alpha). Normal: unpremultiply, process straight, re-premultiply. As Premult: process premultiplied RGB directly. |
| output_opacity | enum | Copy From Input | Copy From Input, All Opaque | Output alpha: Copy From Input keeps the source alpha (1 for All Opaque input); All Opaque outputs alpha 1. |
| mask_use | enum | Luma | Luma, Alpha | Channel read from the optional mask input: Luma = Rec.709 luminance of straight RGB, Alpha = mask alpha. |
| blur_mask | float | 0.05 | 0..200 (pixels) | Blurs the mask scalar with a capped 3-tap separable Gaussian (sigma in pixels). |
| invert_mask | bool | false | — | Inverts the mask so the effect applies to black mask areas and keeps the source in white areas. Ignored without a mask input. |

## Presets

- **default_boil**: Documented defaults: smooth 4-cycle blobs with animated color boiling.
- **lava_lamp**: Large soft blobs with warm red-shifted spectrum and stronger source blur.
- **plasma_static**: Busy high-frequency static plasma with frozen colors.
- **toxic_ooze**: Green-biased ooze with lifted offset and denser green cycles.
- **deep_neon**: Stretched wide blobs with 4 octaves and vivid neon cycling.
- **source_blend**: Source-weighted blobs mixed 50% back over the original clip.

## Examples

- Default look: `--effect-plugin com.themikudev.mainfx.sapphire_psykoblobs`
- Animated colors: keep `phase_speed` non-zero or keyframe it for ramps; `time` drives the phase automatically.
- Region mask: `--effect-input mask=matte.png` with `mask_use` Luma or Alpha, `blur_mask` to soften.
- Blend back: `mix_with_source` interpolates to the original clip; `scale_by_source`/2 ties the output to source luma.

## Notes

- Alpha: default `input_opacity` = Normal and `output_opacity` = Copy From Input preserve premultiplied alpha; `All Opaque` outputs alpha 1.
- Runs in 4 capped 3-tap preparation passes plus one shader. Blur taps are skipped at sigma 0; mask passes skip sampling without a mask input; the octave loop only runs the selected octaves.
- Clean-room approximation: colorization uses cosine RGB waves over the combined brightness; the exact vendor noise/color formulas are undocumented.
