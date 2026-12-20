# BCC+ ND Gradient

NinoCut MainFX effect `com.themikudev.mainfx.bcc_nd_gradient` — clean-room v3 implementation of **BCC+ ND Gradient** (Boris FX Continuum 2027, category *BCC Grads and Tints*).

Darkens only part of the image with a gradual transition back to the original, like a graduated neutral-density filter. It is intended for balancing sky and ground brightness while keeping hue and colour balance unchanged. Built only from public documentation; no vendor code was used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Output / Grad) | `view`: Output shows the ND-darkened image; Grad shows the neutral-density layer as greyscale (white = clear, darker = more attenuation). |
| F-Stop → Exposure | `exposure`: neutral-density darkening in F-stops, 0..4, default 1. |
| F-Stop → Preserve Highlights | `preserve_highlights`: 0..100%, attenuates density on bright pixels. |
| Grad → Type | `type`: Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip. |
| Grad → Size / Angle | `size` 0..100%, `angle` -180..180 degrees. |
| Grad → Corner Pin | `upper_left`, `upper_right`, `lower_right`, `lower_left` normalised vec2 corners. |
| Mix with Original | `mix_with_original` 0..100%; 0 = filtered, 100 = original. |
| GPU Rendering | `gpu_rendering` compatibility enum (Default, 16 Bit Float, 32 Bit Float, Disabled); NinoCut always computes in f32, so it has no visual effect. |

Boris FX does not publish numeric defaults, control ranges or internal formulas for this filter. The defaults, bounds, presets and formulas below are clean-room choices. Mocha/Pixel Chooser masks, Compare Mode, FX Editor preset management and host GPU/colour-management controls are omitted.

## Formulas (clean-room)

1. **Coordinates and corner pin.** Pixel centres are `(pu, pv) = ((x + 0.5) / width, (y + 0.5) / height)`. Identity corners skip the solve. Otherwise the forward bilinear quad map is inverted with 3 fixed Newton iterations; steps with |det| <= 1e-6 are skipped.
2. **Direction.** Base vector: Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`; Horizontal Strip uses symmetric axis `(0,1)`, Vertical Strip `(1,0)`. Angle rotates the vector. Linear coordinate is `coord = 0.5 + proj/(2*ext)`; strip coordinate is `|proj|/ext`, clamped 0..1.
3. **Graduated mask.** With `s = size/100`: `gm = 1 - smoothstep(0, s, coord)` when `s > 0`, else 0. `gm` is 1 at the darkened edge/centre line (coord 0) and fades to 0 at `coord = s`.
4. **Highlight preservation.** Rec.709 luma `Y = 0.2126*R + 0.7152*G + 0.0722*B` on straight RGB; `hp = 1 - preserve_highlights/100 * smoothstep(0.5, 1.0, Y)`.
5. **Attenuation.** `gw = gm * hp`; `w = gw * (1 - mix_with_original/100)`. Straight RGB is multiplied by `2^(-exposure * w)` per channel. Because all channels receive the same scalar, colour balance/hue is unchanged. Pure black and transparent pixels remain black/transparent.
6. **Grad view.** Shows `2^(-exposure * gw)` in each RGB channel, giving a white-to-grey neutral-density shape preview; mix with original is not applied to the diagnostic view.

## Alpha and colour handling

Input and output are premultiplied RGBA8. The shader unpremultiplies with `rgb / alpha` when `alpha > 1e-6` (otherwise 0), clamps straight RGB to 0..1, performs neutral-density multiplication and re-premultiplies by the unchanged source alpha. Fully transparent pixels output RGB 0.

## Caps, approximations and performance

- Single `shader` pass with zero texture taps or auxiliary passes. Geometry is skipped completely on neutral Output settings (exposure 0, size 0 or Mix with Original 100). Corner-pin inversion only runs when corners differ from identity and uses 3 fixed iterations.
- **Exposure** is a clean-room non-negative ND strength (0..4 stops); the docs describe only that it darkens in F-stops. **Preserve Highlights** uses a clean-room Rec.709 smoothstep band from luma 0.5 to 1.0; the vendor's exact protection curve is undocumented.
- Corner-pin inversion is iterative and intended for normal convex quads; extreme self-intersecting pins use the last iterate.
- Grad view is a diagnostic neutral-density layer, not a literal vendor preview.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Output shows the ND-darkened image; Grad shows the effective neutral-density gradient as a greyscale layer (white = clear, darker = more density), useful for positioning the filter. |
| exposure | float | 1 | 0..4 (stops) | Neutral-density darkening in F-stops (0 = neutral, 1 = one stop, 4 = four stops). Multiplies RGB by 2^(-Exposure * gradientWeight); colour balance and alpha are unchanged. |
| preserve_highlights | float | 25 | 0..100 (percent) | Reduces the ND weight on bright pixels with a smoothstep over Rec.709 luma 0.5..1.0 so white areas stay white. |
| type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left) or symmetric strip orientation (Horizontal Strip, Vertical Strip). |
| size | float | 50 | 0..100 (percent) | Extent of the graduated transition from the darkened edge (or strip centre line) to the untouched image, as a percentage of the frame; 0 disables the effect. |
| angle | float | 0 | -180..180 (degrees) | Rotates the gradient direction vector around the gradient-space centre. |
| upper_left | vec2 | [0,0] | normalised vec2 | Upper-left corner of the gradient quad in normalised layer coordinates (x right, y down). |
| upper_right | vec2 | [1,0] | normalised vec2 | Upper-right corner of the gradient quad. |
| lower_right | vec2 | [1,1] | normalised vec2 | Lower-right corner of the gradient quad. |
| lower_left | vec2 | [0,1] | normalised vec2 | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result back toward the original source; 0 = fully filtered, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented Continuum GPU Rendering menu kept for control parity; NinoCut always computes in f32, so it does not change output. |

## Presets

| Preset | Description |
| --- | --- |
| one_stop_top | Clean one-stop neutral-density darkening from the top of frame, fading to clear by half height. |
| sky_balance_two_stops | Two stops of ND from the top over 55% of the frame with gentle highlight preservation for balancing bright skies. |
| soft_three_stops | Strong three-stop graduated ND with low highlight preservation and a wider transition. |
| inverted_ground | Darkens the lower part of the frame, fading upward toward the original image. |
| diagonal_dusk | Rotated 25-degree graduated ND falloff with moderate highlight protection. |
| center_strip_nd | Symmetric vertical strip ND that darkens the centre of frame and clears toward both sides. |
| grad_preview | Diagnostic Grad view of a two-stop top-to-bottom ND gradient for positioning the filter. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_nd_gradient' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_nd_gradient' --out 'D:/fx/ninocut-fx-test/wave2/bcc_nd_gradient/plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-nd-gradient/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
