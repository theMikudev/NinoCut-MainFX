# Calculations

NinoCut MainFX effect `com.themikudev.mainfx.calculations` (After Effects 27.0.1 Channel, catalog `fx-native-calculations`). Primary source: Adobe "Channel effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/channel-effects.html).

Calculations combines channel information of the effect layer (**Input Channel**) with a second layer (required image input `second_layer`, **Second Layer Channel**). Each layer can be inverted before channel extraction, the second layer has an **Opacity** and an AE-parity **Stretch Second Layer To Fit** control, the combined result uses one of 23 **Blending Mode** formulas, and **Preserve Transparency** keeps the original source alpha.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `second_layer` | image | yes | Second/control layer combined with the source (AE Second Layer). Pass with --effect-input second_layer=layer.png. RGBA8 premultiplied; sampled 1:1 at the source pixel coordinates (x, y) with bilinear filtering and clamp wrap. |

The second layer is sampled as RGBA8 premultiplied at the source pixel coordinates `(x, y)` with bilinear filtering and clamp wrap: `input_r/g/b/a("second_layer", x, y, 1.0, 0.0)`. Both layers are converted to straight RGB (premultiplied RGB / alpha, clamped 0..1) before channel extraction.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| input_channel | enum | "RGBA" | RGBA, Gray, Red, Green, Blue, Alpha | Channel information extracted from the source layer before blending: RGBA keeps all channels; Gray converts RGB to the Rec.709 luminance; Red, Green or Blue converts RGB to that channel; Alpha converts RGB to the alpha value. Layer coverage (alpha for compositing) is kept. |
| invert_input | bool | false | bool | Inverts the extracted input channel values before blending (subtracts the extracted value or RGB channels from 1.0; with Input Channel Alpha, 1 - alpha). Layer coverage alpha is not inverted. |
| second_layer_channel | enum | "RGBA" | RGBA, Gray, Red, Green, Blue, Alpha | Channel information extracted from second_layer before blending: RGBA, Gray (Rec.709 luminance), Red, Green, Blue or Alpha, using the same rule as Input Channel. |
| second_layer_opacity | float | 100 | 0..100 (%) | Opacity/coverage of the second layer in the blend. 0% gives the second layer no influence (output equals the extracted source); 100% uses the second layer fully. |
| invert_second_layer | bool | false | bool | Inverts the extracted second-layer channel values before blending (1 - value; with Second Layer Channel Alpha, 1 - alpha). Second-layer coverage alpha is not inverted. |
| stretch_second_layer | bool | true | bool | AE parity control. NinoCut 1.5.1 extra image inputs keep native dimensions (DSL v3 cannot query input dimensions), so second_layer is always sampled 1:1 at source pixel coordinates and never stretched or centered. Both options behave identically; supply a same-size second layer. |
| preserve_transparency | bool | false | bool | On: the original source layer alpha is kept unchanged as the output alpha (resulting straight color is re-premultiplied by the original source alpha). Off: output alpha is the composited alpha of the extracted source and second layer. |
| blend_mode | enum | "Normal" | Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Darken, Lighten, Difference, Classic Difference, Exclusion, Color Burn, Classic Color Burn, Color Dodge, Classic Color Dodge, Hue, Saturation, Color, Luminosity | Method used to blend the extracted source (backdrop) with the extracted second layer (source): Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Vivid Light, Linear Light, Pin Light, Darken, Lighten, Difference, Classic Difference, Exclusion, Color Burn, Classic Color Burn, Color Dodge, Classic Color Dodge, Hue, Saturation, Color, Luminosity. |

## Channel extraction and inversion

For each layer separately, let straight RGB be `(R,G,B)` and coverage alpha be `A` (the layer's original alpha).

| Channel | Extracted straight RGB before invert | Coverage alpha |
| --- | --- | --- |
| RGBA | `(R, G, B)` unchanged | `A` |
| Gray | `L = 0.2126R + 0.7152G + 0.0722B` (Rec.709 luminance), placed in R, G and B | `A` |
| Red / Green / Blue | Selected source channel value placed in R, G and B (grayscale) | `A` |
| Alpha | `A` placed in R, G and B (all color channels become the alpha value) | `A` |

- **Invert Input / Invert Second Layer**: subtracts extracted values from 1.0. For RGBA, each of R, G, B becomes `1 - channel`. For Gray/Red/Green/Blue, the scalar is computed first and then replaced by `1 - scalar`. For Alpha, the extracted value becomes `1 - A` and is placed in R, G, B. In all cases the layer's coverage alpha used for compositing stays the original layer alpha (inversion never makes an opaque layer transparent).
- Let **A** be the extracted source triple `(ar, ag, ab)` with coverage `aa = source alpha`, and **B** the extracted second-layer triple `(br, bg, bb)` with coverage `ba = second_layer alpha`.

## Blend modes and compositing formulas

Let `Cb` = A (backdrop) and `Cs` = B (source) be the straight RGB triples, and `p = clamp(second_layer_opacity, 0, 100) / 100`. The effective source coverage is `as = clamp(ba, 0, 1) * p` and backdrop coverage is `ab = clamp(aa, 0, 1)`.

**1. Blend function B(Cb,Cs)** (per channel for separable modes; each output clamped to 0..1 in the final composite):

| Mode | Formula B(Cb,Cs) |
| --- | --- |
| Normal | `Cs` |
| Add | `Cb + Cs` |
| Multiply | `Cb * Cs` |
| Screen | `Cb + Cs - Cb*Cs` |
| Overlay | `Cb <= 0.5 ? 2*Cb*Cs : 1 - 2*(1-Cb)*(1-Cs)` |
| Soft Light | W3C soft light: if `Cs <= 0.5` then `Cb - (1 - 2Cs) * Cb * (1 - Cb)`; else if `Cb <= 0.25` then `Cb + (2Cs - 1) * ((((16Cb - 12)Cb + 4)Cb) - Cb)`; else `Cb + (2Cs - 1) * (sqrt(Cb) - Cb)` |
| Hard Light | `Cs <= 0.5 ? 2*Cb*Cs : 1 - 2*(1-Cb)*(1-Cs)` |
| Vivid Light | `Cs <= 0.5 ? ColorBurn(Cb, 2Cs) : ColorDodge(Cb, 2Cs - 1)` using the modern Color Burn/Dodge below |
| Linear Light | `Cb + 2*Cs - 1` |
| Pin Light | `Cs <= 0.5 ? min(Cb, 2Cs) : max(Cb, 2Cs - 1)` |
| Darken | `min(Cb, Cs)` |
| Lighten | `max(Cb, Cs)` |
| Difference | `abs(Cb - Cs)` |
| Classic Difference | `abs(Cb - Cs)` (same normalized formula as Difference; AE's Classic label refers to legacy color/bit-depth handling) |
| Exclusion | `Cb + Cs - 2*Cb*Cs` |
| Color Burn | `Cb >= 1 ? 1 : (Cs <= 0 ? 0 : 1 - min(1, (1 - Cb) / Cs))` |
| Classic Color Burn | `Cs <= 0 ? 0 : clamp(1 - (1 - Cb) / Cs, 0, 1)` |
| Color Dodge | `Cb <= 0 ? 0 : (Cs >= 1 ? 1 : min(1, Cb / (1 - Cs)))` |
| Classic Color Dodge | `Cs >= 1 ? 1 : clamp(Cb / (1 - Cs), 0, 1)` |
| Hue | `SetLum(SetSat(Cs, Sat(Cb)), Lum(Cb))` |
| Saturation | `SetLum(SetSat(Cb, Sat(Cs)), Lum(Cb))` |
| Color | `SetLum(Cs, Lum(Cb))` |
| Luminosity | `SetLum(Cb, Lum(Cs))` |

Non-separable helpers (W3C/Photoshop definitions, as used by NinoCut Blend and Solid Composite): `Lum(c) = 0.3R + 0.59G + 0.11B`; `Sat(c) = max(c) - min(c)`; `SetSat(c, s)` replaces max with `s`, min with 0 and scales middle channels linearly between min and max (0 when max = min); `SetLum(c, l)` adds `l - Lum(c)` to every channel, then ClipColor: with `n = min(c)` and `x = max(c)`, if `n < 0` replace with `l + (c - l) * l / (l - n)`; else if `x > 1` replace with `l + (c - l) * (1 - l) / (x - l)`; else keep `c`.

**2. Premultiplied source-over composite with blend**:

```text
ao = as + ab * (1 - as)
Co = as * (1 - ab) * Cs + as * ab * B(Cb, Cs) + (1 - as) * ab * Cb
```

`Co` is premultiplied RGB, `ao` is output alpha, and the straight result color is `Co / ao` (0 when `ao = 0`). Final RGBA8 output is `clamp(Co)`, `clamp(ao)`.

- At **Second Layer Opacity = 0%**, `as = 0` so `Co = ab * Cb` and `ao = ab`: the second layer has no influence and the extracted source passes through.
- With both layers opaque (`aa = ba = 1`) and opacity 100%, `ao = 1` and `Co = B(Cb, Cs)`: the result is exactly the selected blend mode. At 50% opacity with opaque layers, the result is `0.5 * B(Cb,Cs) + 0.5 * Cb` (fill opacity style blend).
- With varying alpha, the formula includes the standard source-over terms so transparent second-layer pixels leave the backdrop intact and transparent backdrop areas receive the second layer's color and coverage.

**3. Preserve Transparency**:

- Off (default): output is the composite above (alpha may change).
- On: let `Sa` be the original source layer's alpha (before extraction/inversion), and `straight = Co / ao`. Then `out_rgb = straight * Sa` (premultiplied) and `out_a = Sa`. The original source alpha channel is therefore unchanged, and RGB is kept premultiplied-consistent with that alpha.

## Stretch Second Layer To Fit

NinoCut 1.5.1 passes extra image inputs at native pixel dimensions and DSL v3 has no built-in to query an extra input's width or height. `second_layer` is therefore always sampled 1:1 at source pixel coordinates `(x, y)`: it is never stretched, centered or offset. `stretch_second_layer` is declared for AE control parity; both `true` and `false` sample the second layer identically. Supply a `second_layer` with the same dimensions as the source for pixel-accurate results. A smaller second layer clamps to its edge pixels; a larger one uses its top-left region. The required input cannot be omitted.

## Defaults and AE compatibility notes

- Adobe documents Input Channel options (RGBA, Gray, Red, Green, Blue, Alpha), Invert Input, Second Layer Channel, Second Layer Opacity (0% = no influence), Invert Second Layer, Stretch Second Layer To Fit (stretch vs center), Preserve Transparency, and that Stretch is a checkbox control. Adobe's consulted page does **not** list Second Layer Channel options, numeric defaults/ranges, the blending-mode formula, or the full Blending Mode menu.
- NinoCut exposes the 23-mode Blending Mode menu including Normal, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Vivid/Light/Linear/Pin Light, Darken/Lighten, Difference, Classic Difference, Exclusion, modern and Classic Color Burn/Dodge, and the four non-separable modes. NinoCut defaults (explicit choices): **Input Channel = RGBA**, **Invert Input = off**, **Second Layer Channel = RGBA**, **Second Layer Opacity = 100%**, **Invert Second Layer = off**, **Stretch Second Layer To Fit = true (parity only)**, **Preserve Transparency = off**, **Blending Mode = Normal**.
- **Invert rule**: NinoCut subtracts the extracted channel values from 1.0 (RGB for RGBA, scalar for Gray/Red/Green/Blue, `1 - alpha` for Alpha). Coverage alpha used for compositing is not inverted. This is an explicit NinoCut definition because Adobe does not state alpha behavior for the invert checkboxes.
- **Classic vs modern**: On normalized 0..1 colors, Classic Difference equals Difference; Classic Color Burn/Dodge differ from the modern W3C formulas only at the `Cb = 1, Cs = 0` and `Cb = 0, Cs = 1` edge cases. AE's Classic modes are legacy compatibility modes; NinoCut defines these normalized formulas.
- **Color space**: layers are treated as straight sRGB-encoded values (no linear-light conversion). Gray extraction uses Rec.709 luminance coefficients `0.2126, 0.7152, 0.0722`.

## Limits

- Single pass, no buffers; RGBA8 output, same dimensions as source.
- Cost per pixel: 4 bilinear channel samples from `second_layer`, channel extraction, one separable blend (two helper levels) or one of the four non-separable W3C transforms, and compositing. Fuel budget 200M per frame.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `normal_50` | Normal blend at 50% second-layer opacity. | `{"blend_mode":"Normal","second_layer_opacity":50}` |
| `add_50` | Add at 50% second-layer opacity. | `{"blend_mode":"Add","second_layer_opacity":50}` |
| `multiply_full` | Multiply at full second-layer opacity. | `{"blend_mode":"Multiply","second_layer_opacity":100}` |
| `screen_full` | Screen at full second-layer opacity. | `{"blend_mode":"Screen","second_layer_opacity":100}` |
| `overlay_50` | Overlay at 50% second-layer opacity. | `{"blend_mode":"Overlay","second_layer_opacity":50}` |
| `soft_light_50` | Soft Light at 50% second-layer opacity. | `{"blend_mode":"Soft Light","second_layer_opacity":50}` |
| `hard_light_50` | Hard Light at 50% second-layer opacity. | `{"blend_mode":"Hard Light","second_layer_opacity":50}` |
| `vivid_light_50` | Vivid Light at 50% second-layer opacity. | `{"blend_mode":"Vivid Light","second_layer_opacity":50}` |
| `linear_light_50` | Linear Light at 50% second-layer opacity. | `{"blend_mode":"Linear Light","second_layer_opacity":50}` |
| `pin_light_50` | Pin Light at 50% second-layer opacity. | `{"blend_mode":"Pin Light","second_layer_opacity":50}` |
| `darken_50` | Darken at 50% second-layer opacity. | `{"blend_mode":"Darken","second_layer_opacity":50}` |
| `lighten_50` | Lighten at 50% second-layer opacity. | `{"blend_mode":"Lighten","second_layer_opacity":50}` |
| `difference_50` | Difference at 50% second-layer opacity. | `{"blend_mode":"Difference","second_layer_opacity":50}` |
| `classic_difference_50` | Classic Difference at 50% second-layer opacity. | `{"blend_mode":"Classic Difference","second_layer_opacity":50}` |
| `exclusion_50` | Exclusion at 50% second-layer opacity. | `{"blend_mode":"Exclusion","second_layer_opacity":50}` |
| `color_burn_50` | Color Burn at 50% second-layer opacity. | `{"blend_mode":"Color Burn","second_layer_opacity":50}` |
| `classic_color_burn_50` | Classic Color Burn at 50% second-layer opacity. | `{"blend_mode":"Classic Color Burn","second_layer_opacity":50}` |
| `color_dodge_50` | Color Dodge at 50% second-layer opacity. | `{"blend_mode":"Color Dodge","second_layer_opacity":50}` |
| `classic_color_dodge_50` | Classic Color Dodge at 50% second-layer opacity. | `{"blend_mode":"Classic Color Dodge","second_layer_opacity":50}` |
| `hue_50` | Hue (non-separable) at 50% second-layer opacity. | `{"blend_mode":"Hue","second_layer_opacity":50}` |
| `saturation_50` | Saturation (non-separable) at 50% second-layer opacity. | `{"blend_mode":"Saturation","second_layer_opacity":50}` |
| `color_50` | Color (non-separable) at 50% second-layer opacity. | `{"blend_mode":"Color","second_layer_opacity":50}` |
| `luminosity_50` | Luminosity (non-separable) at 50% second-layer opacity. | `{"blend_mode":"Luminosity","second_layer_opacity":50}` |
| `gray_overlay_50` | Extract Gray from both layers, then Overlay at 50% opacity. | `{"input_channel":"Gray","second_layer_channel":"Gray","blend_mode":"Overlay","second_layer_opacity":50}` |
| `red_green_screen` | Extract Red from the source and Green from the second layer, then Screen at 100%. | `{"input_channel":"Red","second_layer_channel":"Green","blend_mode":"Screen","second_layer_opacity":100}` |
| `invert_second_normal` | Invert the second layer before extraction, Normal blend at 50%. | `{"blend_mode":"Normal","second_layer_opacity":50,"invert_second_layer":true}` |
| `invert_input_add` | Invert the input before extraction, Add at 100%. | `{"blend_mode":"Add","second_layer_opacity":100,"invert_input":true}` |
| `preserve_alpha_overlay` | Overlay at 50% while preserving the original source alpha (Preserve Transparency on). | `{"blend_mode":"Overlay","second_layer_opacity":50,"preserve_transparency":true}` |

All presets require `--effect-input second_layer=layer.png`.

## CLI examples

```pwsh
ninocut render start project.json --output overlay.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.calculations --effect-preset overlay_50 `
  --effect-input second_layer=control.png --session-id <ID> --json

# Red of source screened with Green of second layer, preserving source alpha
ninocut render start project.json --output red_green.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.calculations `
  --effect-params '{"input_channel":"Red","second_layer_channel":"Green","second_layer_opacity":100,"blend_mode":"Screen","preserve_transparency":true}' `
  --effect-input second_layer=control.png --session-id <ID> --json
```

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/calculations' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/calculations' --json
```

License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
