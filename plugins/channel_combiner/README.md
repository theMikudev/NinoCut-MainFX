# Channel Combiner

NinoCut MainFX effect `com.themikudev.mainfx.channel_combiner` (After Effects 27.0.1 Channel, catalog `fx-native-channel-combiner`). Primary source: Adobe "Channel effects" page (https://helpx.adobe.com/after-effects/desktop/apply-effects-and-animation-presets/list-of-effects/channel-effects.html).

Channel Combiner extracts, displays and remaps channel values of the source layer, optionally retrieving its values from a second image layer (**Use 2nd Layer** / optional input `second_layer`). A scalar **From** value (Red, Green, Blue, Alpha, Hue, Lightness, Saturation, Saturation Multiplied, Min RGB, Max RGB) is mapped through **To** (single-channel replacements, HSL component edits, or the `* Only` builders). Five multichannel **From** combinations convert between RGB, HLS and BT.601 YUV representations without using **To**. **Invert** subtracts remapped values from 1.0, and **Solid Alpha** forces alpha to 1.0.

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| `second_layer` | image | no | Optional second/source layer used when Use 2nd Layer is enabled (AE Source Layer). Pass with --effect-input second_layer=layer.png. RGBA8 premultiplied; sampled 1:1 at the source pixel coordinates (x, y) with bilinear filtering and clamp wrap. If omitted while Use 2nd Layer is on, samples are transparent black (0,0,0,0). |

- With **Use 2nd Layer** off, the implicit source layer is used.
- With **Use 2nd Layer** on, all four channels are sampled from `second_layer` with `input_r/g/b/a("second_layer", x, y, 1.0, 0.0)` (bilinear filtering, clamp wrap, 1:1 at the source pixel coordinates `(x, y)`). NinoCut 1.5.1 has no input-dimension query in DSL v3, so the second layer is never resized or centered; supply a layer with the same dimensions as the source for exact results. If the optional input is omitted, samples read as transparent black (0,0,0,0).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| use_second_layer | bool | false | bool | Off: extract/remap values from the source layer. On: retrieve the values from the optional second_layer image input (AE Source Layer). |
| from | enum | "Red" | RGB to RGB, RGB to HLS, HLS to RGB, RGB to YUV, YUV to RGB, Red, Green, Blue, Alpha, Hue, Lightness, Saturation, Saturation Multiplied, Min RGB, Max RGB | Input values to use. The first five entries are multichannel pass-through/color-space combinations (RGB to RGB, RGB to HLS, HLS to RGB, RGB to YUV, YUV to RGB) that ignore To. The scalar entries extract Red, Green, Blue, Alpha, Hue, Lightness, Saturation, Saturation Multiplied, Min RGB or Max RGB and are written through To. |
| to | enum | "Red Only" | Red, Green, Blue, Alpha, Hue, Lightness, Saturation, Red Only, Green Only, Blue Only, Alpha Only, Hue Only, Lightness Only, Saturation Only | Target for scalar From values (ignored by the five multichannel From combinations). Red/Green/Blue replace one channel and keep the others; Alpha sets alpha and keeps RGB; Hue/Lightness/Saturation modify that HSL component while keeping the others; the *Only variants build a fresh output: one color channel only, Alpha Only (white RGB plus alpha = value), Hue Only (S=100%, L=50%), Lightness Only (grayscale value), Saturation Only (H=0, L=50%). |
| invert | bool | false | bool | Inverts remapped output values by subtracting from 1.0: for scalar From it flips the extracted value v to 1-v before To; for multichannel combos it flips the three mapped RGB output channels. Alpha is not flipped by Invert. |
| solid_alpha | bool | false | bool | Forces final alpha to 1.0 (complete opacity) after Invert and To mapping. |

## From and To menus

**From** options (in menu order):

- Multichannel combinations (ignore **To**): `RGB to RGB`, `RGB to HLS`, `HLS to RGB`, `RGB to YUV`, `YUV to RGB`.
- Scalar extractions (mapped through **To**): `Red`, `Green`, `Blue`, `Alpha`, `Hue`, `Lightness`, `Saturation`, `Saturation Multiplied`, `Min RGB`, `Max RGB`.

**To** options (ignored by multichannel From combinations): `Red`, `Green`, `Blue`, `Alpha`, `Hue`, `Lightness`, `Saturation`, `Red Only`, `Green Only`, `Blue Only`, `Alpha Only`, `Hue Only`, `Lightness Only`, `Saturation Only`.

## Formulas

### Selected layer and straight color

Let the selected layer sample be premultiplied `(pr,pg,pb,pa)` (source RGBA, or `input_*("second_layer", x, y, 1.0, 0.0)` when Use 2nd Layer is on). Then:

- `A = clamp(pa, 0, 1)`, `(R,G,B) = clamp((pr,pg,pb) / A, 0, 1)` (zero when `A = 0`).
- HSL of straight RGB: `mx = max(R,G,B)`, `mn = min(R,G,B)`, `L = 0.5*(mx+mn)`, `d = mx-mn`; if `d > 0.00001` then `S = d / max(1 - |2L-1|, 0.00001)` and `H` is the standard 6-sector hue in `[0,1)` (0 for achromatic pixels), else `S = 0` and `H = 0`. HSL -> RGB uses the standard `C = (1 - |2L-1|) * S`, `H' = mod(H,1) * 6`, `X = C * (1 - |mod(H',2) - 1|)`, sector reconstruction plus `L - C/2`.

### Multichannel From combinations (To ignored)

| From | Output straight RGB (before Invert and Solid Alpha) | Alpha |
| --- | --- | --- |
| RGB to RGB | `(R, G, B)` (identity on the selected layer) | `A` |
| RGB to HLS | `(H, L, S)`: hue in red, HSL lightness in green, HSL saturation in blue | `A` |
| HLS to RGB | Interpret straight `(R, G, B)` as `(H, L, S)` and convert HSL -> RGB | `A` |
| RGB to YUV | `Y = 0.299R + 0.587G + 0.114B`; `U+0.5 = -0.14713R - 0.28886G + 0.436B + 0.5`; `V+0.5 = 0.615R - 0.51499G - 0.10001B + 0.5`; output `(clamp(Y), clamp(U+0.5), clamp(V+0.5))` | `A` |
| YUV to RGB | Interpret straight `(R, G, B)` as `Y = R`, `U = G - 0.5`, `V = B - 0.5`; `R' = Y + 1.13983V`, `G' = Y - 0.39465U - 0.58060V`, `B' = Y + 2.03211U`, each clamped 0..1 | `A` |

With **Invert** on, each of the three mapped RGB output values becomes `1 - value` (alpha is unchanged). **Solid Alpha** then sets alpha to 1.0.

### Scalar From extractions

| From | Scalar value v (0..1) |
| --- | --- |
| Red / Green / Blue | `R` / `G` / `B` |
| Alpha | `A` (selected layer alpha) |
| Hue | HSL `H` in [0,1) |
| Lightness | HSL `L = 0.5*(mx+mn)` |
| Saturation | HSL `S` |
| Saturation Multiplied | `S * min(mx, 1 - mn)`, where `min(mx, 1-mn)` is the minimum distance to black (mx) or white (1-mn). This peaks for pure bright colors and drops for dark, light or neutral pixels. |
| Min RGB | `mn = min(R,G,B)` |
| Max RGB | `mx = max(R,G,B)` |

If **Invert** is on, `v' = 1 - v` is used by the To mapping.

### To mappings for scalar From

The base output straight RGB is the selected layer's `(R,G,B)` and base alpha is `A`.

| To | Output straight RGB | Output alpha |
| --- | --- | --- |
| Red | `(v', G, B)` | `A` |
| Green | `(R, v', B)` | `A` |
| Blue | `(R, G, v')` | `A` |
| Alpha | `(R, G, B)` | `v'` |
| Hue | HSL `(H=v', S=S, L=L) -> RGB` (keeps selected lightness and saturation) | `A` |
| Lightness | HSL `(H=H, S=S, L=v') -> RGB` (keeps selected hue and saturation) | `A` |
| Saturation | HSL `(H=H, S=v', L=L) -> RGB` (keeps selected hue and lightness) | `A` |
| Red Only | `(v', 0, 0)` | `A` |
| Green Only | `(0, v', 0)` | `A` |
| Blue Only | `(0, 0, v')` | `A` |
| Alpha Only | `(1, 1, 1)` (white straight RGB) | `v'` |
| Hue Only | HSL `(H=v', S=1, L=0.5) -> RGB` | `A` |
| Lightness Only | `(v', v', v')` (achromatic grayscale) | `A` |
| Saturation Only | HSL `(H=0, S=v', L=0.5) -> RGB` (0% hue, 50% lightness) | `A` |

Finally **Solid Alpha** (if on) sets output alpha to 1.0, and the output is premultiplied: `rgb_out = clamp(out_straight_rgb, 0, 1) * out_alpha`, `a_out = clamp(out_alpha, 0, 1)`.

## Defaults and AE compatibility notes

- Adobe documents the From entries **Saturation Multiplied**, **Min RGB**, **Max RGB** (and their definitions), the To entries **Red/Green/Blue Only**, **Alpha Only**, **Hue Only**, **Lightness Only**, **Saturation Only**, and the **Invert** / **Solid Alpha** meanings. Adobe's page does **not** enumerate the full From/To menus, defaults, numeric ranges or alpha rules.
- NinoCut exposes the full AE-style menu set including RGB/HLS/YUV multichannel combinations and the non-Only scalar targets, and defines their formulas above. NinoCut defaults (explicit choices, since Adobe does not document them): **Use 2nd Layer = off**, **From = Red**, **To = Red Only**, **Invert = off**, **Solid Alpha = off**.
- **Invert** flips the extracted scalar `v` before To mapping, or flips the three mapped RGB outputs for multichannel combinations. It never flips alpha; use **To = Alpha/Alpha Only** with Invert to invert extracted alpha values.
- **Saturation Multiplied** uses HSL saturation multiplied by the minimum distance to black or white, matching Adobe's emphasis that dark and light blues score lower than a bright, pure blue. The plain **Lightness** From entry is HSL lightness (contrast with Saturation Multiplied's distance-to-black-or-white weight).
- The multichannel combos use standard HSL and BT.601 full-range YUV matrices (U/V stored centered at 0.5 in the green/blue channels). These coefficients and the channel order (H,L,S and Y,U,V in R,G,B) are NinoCut definitions because Adobe does not publish formulas.

## Limits

- Single pass, no buffers; RGBA8 output, same dimensions as source.
- Cost per pixel: no extra samples when Use 2nd Layer is off; 4 bilinear samples (R,G,B,A) from `second_layer` when on. Constant-time HSL/YUV conversions; fuel budget 200M per frame.

## Presets

| Preset | Description | Parameter overrides |
| --- | --- | --- |
| `red_grayscale` | View the red channel as grayscale (From Red, To Lightness Only). | `{"use_second_layer":false,"from":"Red","to":"Lightness Only"}` |
| `green_grayscale` | View the green channel as grayscale (From Green, To Lightness Only). | `{"use_second_layer":false,"from":"Green","to":"Lightness Only"}` |
| `blue_grayscale` | View the blue channel as grayscale (From Blue, To Lightness Only). | `{"use_second_layer":false,"from":"Blue","to":"Lightness Only"}` |
| `hue_rainbow` | Apply extracted hue as full-saturation 50%-lightness color (From Hue, To Hue Only). | `{"use_second_layer":false,"from":"Hue","to":"Hue Only"}` |
| `saturation_multiplied_matte` | Matte-like Saturation Multiplied view as grayscale (From Saturation Multiplied, To Lightness Only). | `{"use_second_layer":false,"from":"Saturation Multiplied","to":"Lightness Only"}` |
| `min_rgb_matte` | Lowest RGB channel as grayscale (From Min RGB, To Lightness Only). | `{"use_second_layer":false,"from":"Min RGB","to":"Lightness Only"}` |
| `max_rgb_matte` | Highest RGB channel as grayscale (From Max RGB, To Lightness Only). | `{"use_second_layer":false,"from":"Max RGB","to":"Lightness Only"}` |
| `invert_red_gray` | Inverted red channel as grayscale (From Red, To Lightness Only, Invert on). | `{"use_second_layer":false,"from":"Red","to":"Lightness Only","invert":true}` |
| `saturation_only` | Extracted saturation combined with 0% hue and 50% lightness (From Saturation, To Saturation Only). | `{"use_second_layer":false,"from":"Saturation","to":"Saturation Only"}` |
| `red_to_alpha_only` | Red channel as alpha with white RGB (From Red, To Alpha Only). | `{"use_second_layer":false,"from":"Red","to":"Alpha Only"}` |
| `alpha_from_luma` | Set alpha from HSL lightness while keeping RGB (From Lightness, To Alpha). | `{"use_second_layer":false,"from":"Lightness","to":"Alpha"}` |
| `green_to_red` | Move the green channel value into the red channel, keeping green and blue (From Green, To Red). | `{"use_second_layer":false,"from":"Green","to":"Red"}` |
| `red_only_solid` | Red-only output with Solid Alpha (From Red, To Red Only, Solid Alpha on). | `{"use_second_layer":false,"from":"Red","to":"Red Only","solid_alpha":true}` |
| `rgb_to_hls` | Multichannel RGB -> HLS representation (H in R, L in G, S in B). | `{"use_second_layer":false,"from":"RGB to HLS"}` |
| `hls_to_rgb` | Interpret source channels as H (R), L (G), S (B) and convert HLS -> RGB. | `{"use_second_layer":false,"from":"HLS to RGB"}` |
| `rgb_to_yuv` | Multichannel RGB -> BT.601 YUV representation (Y in R, U+0.5 in G, V+0.5 in B). | `{"use_second_layer":false,"from":"RGB to YUV"}` |
| `yuv_to_rgb` | Interpret source channels as Y (R), U+0.5 (G), V+0.5 (B) and convert BT.601 YUV -> RGB. | `{"use_second_layer":false,"from":"YUV to RGB"}` |
| `second_layer_copy` | Copy RGB and alpha from second_layer (Use 2nd Layer on, From RGB to RGB). | `{"use_second_layer":true,"from":"RGB to RGB"}` |
| `second_layer_saturation` | Use second_layer as source for Saturation Multiplied grayscale with Solid Alpha. | `{"use_second_layer":true,"from":"Saturation Multiplied","to":"Lightness Only","solid_alpha":true}` |
| `second_layer_hue` | Use second_layer hue as colorized output (Hue Only) with Solid Alpha. | `{"use_second_layer":true,"from":"Hue","to":"Hue Only","solid_alpha":true}` |

`second_layer_*` presets require `--effect-input second_layer=layer.png` (optional input, but those presets enable Use 2nd Layer).

## CLI examples

```pwsh
# Red channel as grayscale (no second input needed)
ninocut render start project.json --output red_gray.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.channel_combiner --effect-preset red_grayscale --session-id <ID> --json

# Use a second image layer for the Saturation Multiplied matte
ninocut render start project.json --output matte.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.channel_combiner --effect-preset second_layer_saturation `
  --effect-input second_layer=control.png --session-id <ID> --json

# Explicit parameters: saturation multiplied, grayscale, inverted, solid alpha
ninocut render start project.json --output custom.png --frame 0 `
  --effect-plugin com.themikudev.mainfx.channel_combiner `
  --effect-params '{"use_second_layer":false,"from":"Saturation Multiplied","to":"Lightness Only","invert":true,"solid_alpha":true}' `
  --session-id <ID> --json
```

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/channel_combiner' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/channel_combiner' --json
```

License MIT. Original NinoCut DSL v3 implementation, no third-party assets.
