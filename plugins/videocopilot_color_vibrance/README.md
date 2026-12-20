# VC Color Vibrance

NinoCut MainFX effect `com.themikudev.mainfx.videocopilot_color_vibrance` - clean-room v3 implementation of the **Video Copilot Color Vibrance** plug-in look (free AE plug-in, v1.0.6, 2014).

Video Copilot documents only the plug-in's purpose: creating intense "hot colorization" in After Effects, with matte options for generating an alpha channel. No parameter table, ranges, defaults or formulas are published, so the controls, bounds, presets and equations below are clean-room approximations built from the public description alone. No vendor code or binaries were used.

## Documentation mapping (purpose -> clean-room controls)

| Documented purpose | Clean-room implementation |
| --- | --- |
| Intense hot colorization | `vibrance` (chroma-weighted boost), `saturation` (global multiplier), `hot_color` + `hot_amount` (luminance-driven duotone toward the hot tint), `mix_with_original`. |
| Matte options | `matte_mode` (Luminance, Saturation, Hot Color, Matte Input), `matte_threshold`, `matte_softness`, `matte_invert`, plus the optional `matte` input. |
| Generating an Alpha Channel | `output_alpha` = `Generated Matte` multiplies source alpha by the generated matte and premultiplies the colourised RGB by it. |

## Formulas (clean-room)

Straight RGB `c` and Rec.709 luma `Y = 0.2126R + 0.7152G + 0.0722B` are computed after unpremultiplying by alpha:

1. **Vibrance + saturation.** `chroma = max(R,G,B) - min(R,G,B)`; `f = (1 + vibrance/100 * (1 - chroma)) * saturation/100`; `v = clamp(Y + (c - Y) * f)`.
2. **Hot duotone.** With `Yv` the luma of `v` and `shade = clamp(0.18 + 0.95 * Yv, 0, 1.6)`: `d = clamp(hot_color * shade * 1.25 + v * 0.12)`; `k = mix(v, d, hot_amount/100)`.
3. **Mix with Original.** `k = mix(k, c, mix_with_original/100)`.
4. **Matte.** `m` is one of: source luma; source chroma; hot chroma of `k` scaled 1.15; or the optional `matte` input's straight luma (falls back to source luma when the input is absent). An external matte also multiplies the generated matte in non-Matte-Input modes. `matte = smoothstep(t, t + s + 0.0001, m)` where `t = matte_threshold/100`, `s = matte_softness/100`; then optional inversion.
5. **Output.** Source Alpha: `a_out = a`, RGB `k * a`. Generated Matte: `a_out = a * matte`, RGB `k * a_out` (valid premultiplied output).

## Alpha and colour handling

Input and output are premultiplied RGBA8. The shader unpremultiplies with `rgb / alpha` when `alpha > 1e-6` (otherwise outputs transparent black) and re-premultiplies at the end. Fully transparent pixels are untouched.

## Caps, approximations and performance

- Single `shader` pass; at most one extra bilinear tap from the optional `matte` input, and zero extra taps when no matte is bound. Fully transparent pixels and zero-input paths early-out.
- The vendor's controls are undocumented; vibrance weighting, duotone constants (0.18, 0.95, 1.25, 0.12), matte threshold/softness mapping and presets are all original clean-room choices, not vendor parity guarantees.
- Fuel: NinoCut gives image calls a deterministic budget of `min(2,000,000,000, 200,000,000 + width*height*1024)` wasm instructions. The single-pass shader uses only per-pixel arithmetic plus at most one optional texture tap, so it stays far below this budget at any supported resolution. Output is `rgba8`, dimensions `same`.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| vibrance | float | 50 | 0..200 (%) | Chroma-weighted boost; low-chroma colours are lifted up to 2x more than saturated colours. |
| saturation | float | 115 | 0..300 (%) | Global saturation multiplier after vibrance (100 = neutral). |
| hot_color | color | #ff5a1f | colour | Tint colour for the hot duotone and the Hot Color matte mode. |
| hot_amount | float | 30 | 0..100 (%) | Blend toward the hot tint duotone. |
| mix_with_original | float | 0 | 0..100 (%) | Blend colourised RGB back toward the source colour. |
| matte_mode | enum | Saturation | Luminance, Saturation, Hot Color, Matte Input | Matte source for alpha generation. |
| matte_threshold | float | 25 | 0..100 (%) | Matte opening threshold. |
| matte_softness | float | 25 | 0..100 (%) | Smoothstep width of the matte edge. |
| matte_invert | bool | false | bool | Invert the matte. |
| output_alpha | enum | Source Alpha | Source Alpha, Generated Matte | Keep source alpha or output alpha multiplied by the generated matte. |

### Inputs

| Name | Role | Required | Use |
| --- | --- | --- | --- |
| matte | matte | no | Optional RGBA matte. Its straight luma becomes the matte in Matte Input mode, or scales the generated matte in the other modes. |

## Presets

| Preset | Description |
| --- | --- |
| hot_neon | Intense neon pop with strong vibrance and a fiery orange hot colorize. |
| subtle_pop | Gentle vibrance with neutral saturation and no hot tint. |
| fiery_skin | Warm amber tint that keeps skin tones rich without going fully duotone. |
| electric_blue | Cool electric blue hot colorize with aggressive saturation. |
| alpha_hot_cutout | Hot-colorize saturated regions and turn them into a generated alpha cutout. |
| matte_input_key | Use the optional matte input as a soft alpha key while keeping a mild hot colorize. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_color_vibrance' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/videocopilot_color_vibrance' --out 'D:/fx/ninocut-fx-test/wave20/videocopilot_color_vibrance/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://www.videocopilot.net/tutorials/color_vibrance_plug-in
- Research summary: `research/parts/vendor_videocopilot_free.md` (Video Copilot - Color Vibrance)

License: MIT. Video Copilot and Color Vibrance are trademarks of Video Copilot / Final Image Inc.; this is an independent clean-room implementation.
