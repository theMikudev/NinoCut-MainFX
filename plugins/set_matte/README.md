# Set Matte

NinoCut MainFX effect `com.themikudev.mainfx.set_matte` (After Effects 27.0.1 Channel, catalog `fx-native-set-matte`). Primary source: Adobe "Channel effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/channel-effects.html).

Replaces the alpha channel (matte) of the source layer with a channel taken from a separate **matte layer** supplied through the required extra input **`matte`** (role `matte`). One matte image can drive this effect on any number of renders; it does not have to be stacked above the layer. Options cover the channel used, inversion, compositing with the original alpha, and premultiplied vs straight matte RGB interpretation.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `matte` | matte | yes | Matte layer whose channel replaces (or combines with) the source alpha (AE "Take Matte From Layer"). Supply with --effect-input matte=matte.png. RGBA8 premultiplied, sampled 1:1 at source pixel coordinates (x, y) with bilinear filtering and clamp wrap; use the same dimensions as the source. |

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| use_for_matte | enum | "Alpha" | Alpha, Red, Green, Blue, Luminance, Hue, Lightness, Saturation | Channel of the matte layer that supplies the new matte: Alpha, Red, Green, Blue, Luminance (Rec.709 0.2126R+0.7152G+0.0722B), or Hue / Lightness / Saturation (HSL of the matte RGB). |
| invert_matte | bool | false | bool | Invert the extracted matte: 1 - matte. |
| stretch_matte_to_fit | bool | true | bool | AE control parity (default on). NinoCut 1.5.1 passes extra image inputs at native dimensions and DSL v3 cannot query input dimensions, so the matte is always sampled 1:1 at source pixel coordinates and is never rescaled or centered; both values behave identically. Supply a matte with the same dimensions as the source. |
| composite_matte_with_original | bool | false | bool | When on, the new matte is combined with the original source alpha (out_alpha = source_alpha * matte) instead of replacing it, so the image shows through only where both the original layer and the new matte have opacity. |
| premultiply_matte_layer | bool | false | bool | When on, the matte layer RGB is read as premultiplied (stored RGB = straight RGB * matte alpha) for Red/Green/Blue/Luminance/Hue/Lightness/Saturation extraction. When off, matte RGB is unpremultiplied (straight) first. Alpha selection is unaffected. |

## Formulas

1. Sample the matte layer at the source pixel coordinates: premultiplied `(mr, mg, mb, ma) = input_r/g/b/a("matte", x, y, 1.0, 0.0)` (bilinear, clamp wrap).
2. Working matte RGB:
   - **Premultiply Matte Layer off** (default): straight matte RGB `(mr/ma, mg/ma, mb/ma)`, clamped to 0..1 (0 when `ma = 0`).
   - **Premultiply Matte Layer on**: stored premultiplied RGB `(mr, mg, mb)` (equivalent to straight RGB multiplied by the matte layer's alpha `ma`).
3. Extract the **Use For Matte** value `m` from the working matte RGB `(R, G, B)` (or from `ma`):
   - **Alpha**: `m = ma`
   - **Red / Green / Blue**: `m = R / G / B`
   - **Luminance**: `m = 0.2126*R + 0.7152*G + 0.0722*B` (Rec.709)
   - **Hue / Lightness / Saturation** (HSL of working matte RGB): with `mx = max(R,G,B)`, `mn = min(R,G,B)`, `d = mx - mn`:
     - Lightness `L = (mx + mn) / 2`
     - Saturation `S = d > 0 ? d / (1 - |2L - 1|) : 0`
     - Hue `H` in 0..1 (0 when `d = 0`): R max → `mod((G - B) / d, 6) / 6`; G max → `((B - R) / d + 2) / 6`; B max → `((R - G) / d + 4) / 6`
4. `matte = clamp(m, 0, 1)`; if **Invert Matte** is on, `matte = 1 - matte`.
5. Output alpha: `out_alpha = matte`; if **Composite Matte With Original** is on, `out_alpha = source_alpha * matte` (the image shows through only where both the original layer and the new matte have opacity).
6. Output RGB: unpremultiply the source to straight color `s = rgb / source_alpha` (clamped 0..1, 0 when alpha is 0), then `rgb_out = s * out_alpha`. This re-premultiplies the source color by the new alpha, so keyed-out pixels become `(0,0,0,0)`, partially transparent pixels keep their color, and a matte larger than the original source alpha reveals the full straight source color. All outputs are clamped to 0..1.

With the default parameters (`use_for_matte = Alpha`, Invert off, Composite off, Premultiply off) the result equals the source with its alpha channel replaced by the matte layer's alpha, and RGB re-premultiplied by that alpha.

## Defaults and AE compatibility notes

- AE's consulted documentation does not enumerate the "Use For Matte" channel options and states no defaults. NinoCut implements the eight standard channels **Alpha, Red, Green, Blue, Luminance, Hue, Lightness, Saturation** (default **Alpha**) and defaults Invert off, Composite Matte With Original off, Premultiply Matte Layer off, Stretch Matte To Fit on.
- **Premultiply Matte Layer**: the consulted AE summary says "Premultiplies the new matte layer with the current layer". NinoCut implements the standard interpretation: it selects whether the matte layer RGB is taken as premultiplied (stored RGB, i.e. straight RGB × the matte layer's own alpha) or straight before extracting RGB/Luminance/HSL channels. Alpha selection is unaffected. This matters when the matte layer contains transparency and a non-Alpha channel is used.
- HSL and Rec.709 luminance formulas are NinoCut choices; AE does not publish its internal channel math.

## Input dimensions and Stretch Matte To Fit

NinoCut 1.5.1 passes extra image inputs at their native pixel dimensions, and DSL v3 has no built-in to query an extra input's width or height. The matte layer is therefore always sampled 1:1 at the source pixel coordinates `(x, y)`: it is **not rescaled, centered or offset**. `stretch_matte_to_fit` is declared for AE control parity, but both `true` and `false` sample the matte identically.

- **Use a matte image with the same dimensions as the source.** In that case sampling is pixel-exact and Stretch vs Center is indistinguishable.
- If the matte image is smaller than the source, source coordinates outside it clamp to the matte's edge pixels (edge smear).
- If the matte image is larger, only its top-left region is used.
- An omitted `matte` input is rejected by the host because the input is required.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `matte_alpha` | Replace source alpha with the matte layer alpha channel (defaults). | `{"use_for_matte":"Alpha"}` |
| `luma_matte` | Use the matte layer Rec.709 luminance as the new alpha. | `{"use_for_matte":"Luminance"}` |
| `luma_matte_inverted` | Use inverted matte luminance (garbage matte): dark matte areas reveal the source. | `{"use_for_matte":"Luminance","invert_matte":true}` |
| `red_matte` | Use the matte layer red channel as the new alpha. | `{"use_for_matte":"Red"}` |
| `matte_intersect` | Multiply the matte luminance with the original source alpha (composite with original). | `{"use_for_matte":"Luminance","composite_matte_with_original":true}` |
| `premultiplied_luma` | Treat the matte layer RGB as premultiplied before luminance extraction. | `{"use_for_matte":"Luminance","premultiply_matte_layer":true}` |
| `saturation_matte` | Use the matte layer HSL saturation as the new alpha. | `{"use_for_matte":"Saturation"}` |

## CLI examples

```pwsh
ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.set_matte --effect-preset luma_matte `
  --effect-input matte=matte.png --session-id <ID> --json

ninocut render start project.json --output out.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.set_matte `
  --effect-params '{"use_for_matte":"Luminance","invert_matte":true,"composite_matte_with_original":true}' `
  --effect-input matte=matte.png --session-id <ID> --json
```
