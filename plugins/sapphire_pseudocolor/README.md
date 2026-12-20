# Sapphire PseudoColor (Clean-Room)

Clean-room NinoCut MainFX v3 remake of the documented **Boris FX Sapphire 2027 – PseudoColor** effect (Other Stylize), implemented from public research notes (documented controls, defaults and input descriptions) without copying vendor code. It colorizes the source by mapping source brightness to hue.

- Plugin id: `com.themikudev.mainfx.sapphire_pseudocolor`
- Effect name: `Sapphire PseudoColor`
- Output: `rgba8`, dimensions `same`
- Inputs: implicit `source` (premultiplied RGBA) and optional matte input **`mask`** (`role: matte`, `--effect-input mask=<png>`).

## Behavior

1. **Straight source and luma.** The premultiplied source RGB is unpremultiplied by alpha (alpha 0 yields black) and clamped to 0..1. Source brightness is Rec.709 luma \(Y = 0.2126R + 0.7152G + 0.0722B\).
2. **Hue from brightness.** The hue phase (in turns) is \(h = Y \cdot \max(\text{Frequency}, 0) + \text{Hue Shift}\). The pure spectrum is the triangular hue wave: channel \(c\) = \(\operatorname{clamp}(|\operatorname{mod}(6h + o_c, 6) - 3| - 1, 0, 1)\) with offsets \(o_R = 0, o_G = 4, o_B = 2\).
3. **Saturation.** With \(S = \operatorname{clamp}(\text{Saturation}, 0, 8)\), each channel is \(\operatorname{clamp}(1 - S + S \cdot \text{wave}_c, 0, 1)\): 0 yields flat white before grading, 1 the pure spectrum, values above 1 push toward saturated primaries. Negative Saturation is clamped to 0.
4. **Scale By Source.** The output gain is \(\text{Brightness} \cdot \operatorname{clamp}(Y \cdot \max(\text{Scale By Src Amp}, 0), 0, 1)^{\text{Scale By Source}}\). At Scale By Source 0 the factor is 1; at 1 with Amp 1 the output is scaled by source brightness; a higher Amp lets mid grays retain full brightness.
5. **Mix With Source.** \(\text{RGB} = \operatorname{mix}(\text{graded colorized}, \text{straight source}, \operatorname{clamp}(\text{Mix With Source}, 0, 1))\), re-premultiplied by source alpha.
6. **Mask.** The optional `mask` input is converted to a scalar (Mask Use: `Luma` = Rec.709 luma of straight RGB; `Alpha` = alpha), blurred by capped 3-tap separable Gaussian passes (`pc_mask_h`, `pc_mask_v`) with \(\sigma = \text{Blur Mask}\) pixels, optionally inverted (Invert Mask), and used as \(\operatorname{mix}(\text{source}, \text{processed}, m)\). An omitted or fully zero/transparent mask reads as absent and applies the effect fully.

## Parameters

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

## Alpha and color notes

- Output alpha equals source alpha and output RGB is premultiplied. Transparent pixels stay 0.
- The colorization is computed in straight (unpremultiplied) space; Mix With Source blends premultiplied result and source.

## Clean-room approximations and limits

- The official documentation lists controls, defaults and descriptions but not the internal formula. The triangular HSV-style spectrum, the exact Scale By Source formula, clamping negative Saturation to 0 and the 3-tap mask blur are clean-room choices documented above.
- Effect-specific controls total 10; the shared Sapphire preset/mocha controls are not part of the effect.
- Fuel: 2 capped 3-tap mask passes (skipped entirely when no mask input is available) plus a loop-free shader with closed-form trig; no noise sampling and no per-pixel loops.
