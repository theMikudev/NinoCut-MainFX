---
name: mainfx-sapphire-pseudocolor
description: mainfx-sapphire-pseudocolor usage notes for the NinoCut MainFX suite.
---

# Sapphire PseudoColor

Clean-room NinoCut effect `com.themikudev.mainfx.sapphire_pseudocolor` (effect name `Sapphire PseudoColor`) colorizes the source by mapping its brightness to hue, recreating the documented Boris FX Sapphire 2027 PseudoColor controls.

## When to use

- False-color / heat-map / spectrum looks driven by image luminance.
- Thermal, infrared-style or rainbow cycling overlays (`frequency`, `hue_shift`, `saturation`).
- Brightness-scaled colorization (`scale_by_source`, `scale_by_src_amp`) or partial blending with the source (`mix_with_source`).
- Region-limited application with `--effect-input mask=<png>` (white = effect, black = source; `invert_mask` flips it).

## Key controls

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| frequency | float | 2 | 0..64 | Frequency of the colorization: hue cycles through the full spectrum per unit of source brightness (0 gives a single constant hue). |
| hue_shift | float | 0 | -1..1 | Shifts all color hues by this fraction of a full hue cycle (-1..1; 0.5 is complementary). |
| saturation | float | 1 | -2..8 | Scales color saturation of the spectrum. 0 yields monochrome white-before-grade, 1 is the pure spectrum, values above 1 push toward fully saturated primaries (clamped); negative values are clamped to 0. |
| brightness | float | 1 | 0..10 | Scales the brightness of the colorized result. |
| scale_by_source | float | 1 | 0..1 | Scales the result brightness down by the original source brightness as this increases toward 1: factor = clamp(src_luma * Scale By Src Amp, 0, 1) ^ Scale By Source. |
| scale_by_src_amp | float | 1 | 0..8 | Amplifies Scale By Source so brighter mids keep full brightness (with Amp 2, a 0.5 gray reaches factor 1). No effect when Scale By Source is 0. |
| mix_with_source | float | 0 | 0..1 | Interpolates between the colorized result (0) and the original source (1). |
| mask_use | enum | Luma | Luma, Alpha | Channel read from the optional mask input: Luma = Rec.709 luminance of straight RGB, Alpha = mask alpha. |
| blur_mask | float | 0.05 | 0..200 (pixels) | Blurs the sampled mask value with a capped 3-tap separable Gaussian (sigma in pixels). |
| invert_mask | bool | false | — | Inverts the mask so the effect applies to black mask areas and the source is kept in white areas. Ignored without a mask input. |

## Presets

- **default_spectrum**: Documented defaults: two hue cycles across the brightness range, scaled by source brightness.
- **thermal**: Fast black-blue-magenta-orange-white thermal ramp that ignores source brightness attenuation.
- **neon_cycles**: Busy neon rainbow with six cycles and slightly lifted source.
- **pastel_dream**: Soft pastel spectrum mixed partially with the original clip.
- **duotone_heat**: Single-cycle, brightness-scaled colorization for heat-map looks on luminance.
- **source_mix_soft**: Gentle 2-cycle tint blended 55% with the original.

## Examples

- Default look: `--effect-plugin com.themikudev.mainfx.sapphire_pseudocolor`
- Heat-map ramp: add `--effect-preset thermal`
- Busy neon: add `--effect-preset neon_cycles`
- Soft tint: add `--effect-preset pastel_dream`
- Masked application: add `--effect-input mask=matte.png` (use `mask_use` Luma or Alpha; `blur_mask` softens the matte)
- Animation: `hue_shift` and `frequency` are animatable; keyframe `hue_shift` from 0 to 1 for a full rainbow roll.

## Notes

- Alpha is preserved and output stays premultiplied; transparent pixels remain 0.
- Runs in 2 capped 3-tap mask passes plus a loop-free shader; cheap enough for every preset at any size.
- Clean-room approximation: hue uses a triangular spectrum wave and Scale By Source uses `clamp(luma * amp, 0, 1) ^ scale_by_source`; negative Saturation is clamped to 0.
