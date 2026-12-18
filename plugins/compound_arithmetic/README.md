# Compound Arithmetic

NinoCut MainFX effect `com.themikudev.mainfx.compound_arithmetic` (After Effects 27.0.1 Channel, catalog `fx-native-compound-arithmetic`). Primary source: Adobe "Channel effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/channel-effects.html).

Compound Arithmetic mathematically combines the effect layer with a second control layer (**Second Source Layer**, supplied as required image input `second_source`). It is a legacy AE compatibility effect; operations are applied per pixel to selected channels, with **Overflow Behavior** (Clip, Wrap, Scale), **Stretch Second Source To Fit** (AE parity) and **Blend With Original**.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `second_source` | image | yes | Second/control layer mathematically combined with the source (AE Second Source Layer). Pass with --effect-input second_source=layer.png. RGBA8 premultiplied; sampled 1:1 at the source pixel coordinates (x, y) with bilinear filtering and clamp wrap. |

The second layer is sampled as RGBA8 premultiplied at the source pixel coordinates `(x, y)` with bilinear filtering and clamp wrap: `input_r/g/b/a("second_source", x, y, 1.0, 0.0)`. It is always read 1:1 in source pixel space; the required input cannot be omitted.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| operator | enum | "Add" | Add, Subtract, Multiply, Screen, Overlay, Hard Light, Darker, Lighter, Difference, Maximum, Minimum, Average, Copy, And, Or, Xor | Per-channel operation between the source value a and the second_source value b. Math: Add a+b, Subtract a-b, Multiply a*b, Screen a+b-a*b, Overlay/Hard Light, Darker/Lighter (non-separable luma selection), Difference abs(a-b), Maximum max(a,b), Minimum min(a,b), Average (a+b)/2, Copy b. Bitwise: And, Or, Xor on 8-bit quantized code values 0..255. See README for exact formulas. |
| channels | enum | "RGB" | RGB, RGBA, Red, Green, Blue, Alpha | Channels to which the operator and overflow behavior apply: RGB (alpha passes through), RGBA (all four channels), or one of Red, Green, Blue, Alpha (only that channel is changed; other channels pass through). |
| overflow_behavior | enum | "Clip" | Clip, Wrap, Scale | How out-of-range 0..255 results are remapped: Clip clamps to 0..1; Wrap wraps modulo 256 in 8-bit code values (258 -> 2, 256 -> 0, -3 -> 253); Scale remaps the per-pixel minimum/maximum of the operated RGB/RGBA channels to 0/1 (single-channel modes fall back to Clip; see README limitation). |
| stretch_second_source | bool | true | bool | AE parity control. NinoCut 1.5.1 passes extra image inputs at native pixel dimensions and DSL v3 cannot query an extra input size, so second_source is always sampled 1:1 at source pixel coordinates and never stretched, centered or offset. Both options behave identically; supply a second_source with the same dimensions as the source for exact results. |
| blend_with_original | float | 0 | 0..100 (%) | Mixes the effect result back with the original source in premultiplied RGBA: 0% = full effect, 100% = original source unchanged (no visible effect), intermediate values fade between effect and original. |

## Operators and formulas

All operations run on **stored premultiplied channel values** normalized to 0..1 (the 8-bit code range 0..255 divided by 255). Let `a` be the source channel value, `b` the `second_source` channel value, `Ls = 0.2126R + 0.7152G + 0.0722B` the source luma and `Lt` the second layer luma (both computed from premultiplied RGB).

| Operator | Raw result f(a,b) |
| --- | --- |
| Add | `a + b` |
| Subtract | `a - b` |
| Multiply | `a * b` |
| Screen | `a + b - a*b` |
| Overlay | `a < 0.5 ? 2ab : 1 - 2(1-a)(1-b)` (source is the backdrop) |
| Hard Light | `b < 0.5 ? 2ab : 1 - 2(1-a)(1-b)` (second layer is the blend source) |
| Darker | `Ls <= Lt ? a : b` (takes the channel from the layer with lower overall luma) |
| Lighter | `Ls >= Lt ? a : b` (takes the channel from the layer with higher overall luma) |
| Difference | `abs(a - b)` |
| Maximum | `max(a, b)` |
| Minimum | `min(a, b)` |
| Average | `(a + b) / 2` |
| Copy | `b` (copies the second layer's channel onto the source) |
| And | `(q_a AND q_b) / 255`, 8-bit bitwise AND |
| Or | `(q_a OR q_b) / 255`, 8-bit bitwise OR |
| Xor | `(q_a XOR q_b) / 255`, 8-bit bitwise XOR |

For And/Or/Xor, `q_a = round(clamp(a,0,1) * 255)` and `q_b = round(clamp(b,0,1) * 255)` are the 8-bit code values; the shader extracts bits LSB-first in an 8-iteration loop and accumulates the result / 255. Bitwise results are always in 0..1, so Overflow Behavior does not change them. **Darker** and **Lighter** are non-separable layer choices based on RGB luma, making them distinct from the per-channel **Minimum** and **Maximum**.

## Channel and overflow behavior

- **Operate On Channels**:
  - `RGB`: apply the operator to R, G and B; alpha passes through from the source.
  - `RGBA`: apply the operator to R, G, B and A (alpha is combined with `second_source` alpha using the same operator/luma logic; for bitwise modes alpha is quantized too).
  - `Red / Green / Blue / Alpha`: only the selected channel is operated; the other three pass through from the source.
- **Clip**: values above 1 (255) become 255 and values below 0 become 0 (all output channels also clamp to 0..1 at RGBA8 output).
- **Wrap**: exact documented 8-bit wrap: `out = mod(floor(v * 255 + 0.5), 256) / 255`. Examples: 258 -> 2, 256 -> 0, -3 -> 253. Values already inside 0..255 stay unchanged.
- **Scale**: per-pixel normalization of the raw operated channels. For `RGB` (three raw values) or `RGBA` (four raw values), let `mn = min(...)` and `mx = max(...)`; if `mx - mn > 0.000001`, each operated value maps to `(v - mn) / (mx - mn)` (mn -> 0, mx -> 1, intermediate values stretched/compressed). If all operated values are equal, it falls back to Clip. For single-channel selections (Red/Green/Blue/Alpha), there is no cross-channel range, so Scale falls back to Clip. Unoperated channels are not rescaled; in RGB mode alpha stays the source alpha.
- **Stretch Second Source To Fit**: AE parity control only. NinoCut 1.5.1 extra image inputs keep their native pixel dimensions and DSL v3 has no built-in to query an input's width/height, so `second_source` is always sampled 1:1 at source coordinates (no stretching, centering or offset). Both `true` and `false` behave identically; supply a same-size second layer for pixel-accurate results. A smaller second layer clamps to its edge pixels; a larger one uses its top-left region.
- **Blend With Original**: `out = mix(effect_rgba, source_premultiplied_rgba, clamp(blend_with_original, 0, 100) / 100)`. 0% = full effect, 100% = original source unchanged, intermediate values fade linearly toward the original in premultiplied space.

## Defaults and AE compatibility notes

- Adobe documents the controls, the Clip/Wrap/Scale semantics (including the 258 -> 2, 256 -> 0, -3 -> 253 wrap examples), Stretch Second Source To Fit, Blend With Original (0% no original, 100% no visible effect), and that the effect is 8-bpc only. Adobe does **not** enumerate Operator or Operate On Channels options, defaults, numeric ranges, overflow formula details or alpha handling.
- NinoCut exposes the operator menu `Add, Subtract, Multiply, Screen, Overlay, Hard Light, Darker, Lighter, Difference, Maximum, Minimum, Average, Copy, And, Or, Xor` and channel menu `RGB, RGBA, Red, Green, Blue, Alpha`, and documents exact formulas above. NinoCut defaults (explicit choices): **Operator = Add**, **Operate On Channels = RGB**, **Overflow Behavior = Clip**, **Stretch Second Source To Fit = true (parity only)**, **Blend With Original = 0%**.
- **Scale limitation**: Adobe's wording describes remapping maximum and minimum values without specifying whether the range is per pixel or across the layer. A single-pass per-pixel NinoCut DSL effect cannot compute full-frame minima/maxima for arbitrary dimensions, so Scale is explicitly defined per pixel across the operated RGB/RGBA channels (and falls back to Clip for single-channel modes).
- **Alpha / color space**: operations use premultiplied RGBA values directly in 8-bit code space (0..255 normalized). There is no gamma or linear-light conversion and no unpremultiplication. For bitwise ops, quantization to the nearest 8-bit code value is applied first.

## Limits

- Single pass, no buffers; RGBA8 output, same dimensions as source.
- Cost per pixel: 4 bilinear samples from `second_source`; constant arithmetic, except bitwise modes use an 8-iteration loop (8 bits x 4 channels). Fuel budget 200M per frame.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `add_clip` | Add source + second_source per RGB channel, clipping overflow. | `{"operator":"Add","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `add_wrap` | Add source + second_source per RGB channel, wrapping overflow modulo 256. | `{"operator":"Add","channels":"RGB","overflow_behavior":"Wrap","stretch_second_source":true,"blend_with_original":0}` |
| `add_scale` | Add per RGB channel with per-pixel Scale overflow remapping. | `{"operator":"Add","channels":"RGB","overflow_behavior":"Scale","stretch_second_source":true,"blend_with_original":0}` |
| `subtract_clip` | Subtract second_source from source per RGB channel, clipping below 0. | `{"operator":"Subtract","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `multiply_rgb` | Multiply source by second_source per RGB channel. | `{"operator":"Multiply","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `screen_rgb` | Screen source with second_source per RGB channel. | `{"operator":"Screen","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `overlay_rgb` | Overlay blend per RGB channel using source as backdrop and second_source as source. | `{"operator":"Overlay","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `hard_light_rgb` | Hard Light blend per RGB channel using second_source as the blend layer. | `{"operator":"Hard Light","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `lighter_rgb` | Lighter (luma-chosen layer values, per channel) with second_source. | `{"operator":"Lighter","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `darker_rgb` | Darker (luma-chosen layer values, per channel) with second_source. | `{"operator":"Darker","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `difference_rgb` | Absolute difference between source and second_source per RGB channel. | `{"operator":"Difference","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `average_rgb` | Average of source and second_source per RGB channel. | `{"operator":"Average","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `copy_second_rgba` | Copy the full premultiplied RGBA of second_source (Copy, RGBA). | `{"operator":"Copy","channels":"RGBA","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `and_rgb` | 8-bit bitwise AND of source and second_source RGB values. | `{"operator":"And","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `or_rgb` | 8-bit bitwise OR of source and second_source RGB values. | `{"operator":"Or","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `xor_rgb` | 8-bit bitwise XOR of source and second_source RGB values. | `{"operator":"Xor","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":0}` |
| `add_blend_half` | Add RGB with Clip, then blend 50% with the original source. | `{"operator":"Add","channels":"RGB","overflow_behavior":"Clip","stretch_second_source":true,"blend_with_original":50}` |

All presets require `--effect-input second_source=layer.png`.

## CLI examples

```pwsh
ninocut render start project.json --output add.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.compound_arithmetic --effect-preset add_clip `
  --effect-input second_source=control.png --session-id <ID> --json

# Subtract with Wrap overflow on RGB only, then blend 25% with original
ninocut render start project.json --output subtract.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.compound_arithmetic `
  --effect-params '{"operator":"Subtract","channels":"RGB","overflow_behavior":"Wrap","blend_with_original":25}' `
  --effect-input second_source=control.png --session-id <ID> --json
```

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/compound_arithmetic' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/compound_arithmetic' --json
```

License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
