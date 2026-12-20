---
name: mainfx-sapphire-psykostripes
description: mainfx-sapphire-psykostripes usage notes for the NinoCut MainFX suite.
---

# Sapphire PsykoStripes

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_psykostripes` (effect name `Sapphire PsykoStripes`) blends the source with a field of stripe elements and colorizes the combined result, recreating the documented Boris FX Sapphire 2027 PsykoStripes controls.

## When to use

- Psychedelic, boiling stripe color fields over footage, titles or luminance ramps.
- Animated spectrum cycling with `phase_speed` (cycles/second via host time; 0 freezes the colors).
- Directional stripe patterns via `stripe_dir` (degrees from vertical; 0 horizontal, 90 vertical) and `stripe_mag` (cycles per frame height).
- Region-limited application with `--effect-input mask=<png>` (white = effect, black = source; `invert_mask` flips it).

## Key controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| stripe_dir | float | 45 | -360..360 (degrees) | Direction of the stripes in degrees from vertical: 0 gives horizontal stripes, 90 vertical stripes. |
| stripe_mag | float | 0.5 | 0..16 | Magnitude of the stripes: cycles per frame height along the stripe direction (larger = finer stripes). |
| source_blur | float | 0.088 | 0..200 (pixels) | Smooths the source with a capped 3-tap separable Gaussian (sigma in pixels) before blending and colorization. 0 skips the blur passes. |
| source_scale | float | 1 | 0..10 | Scales the source brightness before adding the stripe field; the added pattern is not scaled. |
| freq_colors | float | 3 | 0..64 | Frequency of the color pattern: cycles through the spectrum per unit of combined brightness. |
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

- **default_psyko**: Documented defaults: 45-degree stripes, 0.5 cycles per height, animated 3-cycle spectrum.
- **vertical_neon**: Vertical stripes with finer spacing and strong colors.
- **diagonal_fever**: Fast-boiling shallow diagonal stripes with extra saturation.
- **horizontal_heat**: Broad horizontal stripes with a warm color multiplier.
- **static_tv**: Frozen fine horizontal color bars over a lifted source.
- **soft_blend**: Soft blurred source mixed 60% with broad muted stripes.

## Examples

- Default look: `--effect-plugin com.themikudev.mainfx.sapphire_psykostripes`
- Animated colors: keep `phase_speed` non-zero or keyframe it for ramps; `time` drives the phase automatically.
- Region mask: `--effect-input mask=matte.png` with `mask_use` Luma or Alpha, `blur_mask` to soften.
- Blend back: `mix_with_source` interpolates to the original clip; `scale_by_source`/2 ties the output to source luma.

## Notes

- Alpha: default `input_opacity` = Normal and `output_opacity` = Copy From Input preserve premultiplied alpha; `All Opaque` outputs alpha 1.
- Runs in 4 capped 3-tap preparation passes plus one shader. Blur taps are skipped at sigma 0; mask passes skip sampling without a mask input; the octave loop only runs the selected octaves.
- Clean-room approximation: colorization uses cosine RGB waves over the combined brightness; the exact vendor noise/color formulas are undocumented.
