# BCC+ Colorize Gradient

NinoCut MainFX effect `com.themikudev.mainfx.bcc_colorize_gradient` — clean-room v3 implementation of **BCC+ Colorize Gradient** (Boris FX Continuum 2027, category *BCC Grads and Tints*).

Uses multiple colours to colorize the image according to its brightness values. Shadows, Midtones and Highlights each define a colour stop at an adjustable brightness Position; a directional gradient limits where the colorization is applied. Built only from public documentation; no vendor code was used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Output / Grad) | `view`: Output shows the colorized image; Grad shows the sampled colour ramp, ND-darkened and grad-weighted, over black. |
| Opacity | `opacity` 0..100%: overall opacity of the colorization. |
| Shadows / Midtones / Highlights → Enable | `shadows_enabled`, `midtones_enabled`, `highlights_enabled` booleans: whether that colour contributes to the brightness gradient. |
| Shadows / Midtones / Highlights → Color | `shadows_color`, `midtones_color`, `highlights_color` colour stops. |
| Shadows / Midtones / Highlights → Position | `shadows_position`, `midtones_position`, `highlights_position` 0..100%: brightness location of each colour (0 = shadows, 50 = midtones, 100 = highlights). Clean-room defaults 0 / 50 / 100. |
| Grad → ND Brightness | `nd_brightness` 0..4 stops: multiplies the colorized grad result by 2^-ND. |
| Grad → Type | `type`: Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip. |
| Grad → Size / Angle | `size` 0..100%, `angle` -180..180 degrees. |
| Grad → Corner Pin | `upper_left`, `upper_right`, `lower_right`, `lower_left` normalised vec2 corners. |
| Mix with Original | `mix_with_original` 0..100%; 0 = filtered, 100 = original. |
| GPU Rendering | `gpu_rendering` compatibility enum; NinoCut always computes in f32, so it has no visual effect. |

Boris FX does not publish numeric defaults, ranges or internal formulas. Defaults, bounds, presets and formulas below are clean-room choices. Mocha/Pixel Chooser masks, Compare Mode, FX Editor preset management and host GPU/colour-management controls are omitted.

## Formulas (clean-room)

1. **Brightness.** Straight source RGB -> Rec.709 luma `Y = 0.2126*R + 0.7152*G + 0.0722*B`, clamped 0..1.
2. **Active colour stops.** Enabled stops from Shadows, Midtones and Highlights (in that order) are collected with `position/100` and their clamped RGB colour. Three slots are kept sorted by Position via conditional insertion; disabled stops are removed from the ramp.
3. **Colour ramp.** With zero enabled stops the ramp is black (no colorization; Output returns the original early). With one stop the ramp is that colour everywhere. With two stops, brightness below the first Position uses Colour A, above the second uses Colour B, and the interval between is linearly interpolated (zero-width intervals clamp safely). With three sorted stops A/B/C, Y <= A uses A, A..B interpolates A->B, B..C interpolates B->C, and Y >= C uses C. This is a piecewise-linear gradient indexed by source brightness.
4. **ND darkening.** Sampled ramp RGB is multiplied by `2^(-nd_brightness)` and clamped 0..1.
5. **Grad geometry.** Normalised pixel centres `(pu, pv) = ((x+0.5)/width, (y+0.5)/height)`. Identity corner pins skip the solve; otherwise the forward bilinear quad map is inverted with 3 fixed Newton iterations, skipping steps when |det| <= 1e-6. Direction vectors: Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`; Horizontal/Vertical Strip use symmetric axes `(0,1)`/`(1,0)`. Angle rotates the vector. Linear coordinate `coord = 0.5 + proj/(2*ext)`; strip coordinate `|proj|/ext`, clamped 0..1.
6. **Graduated mask.** With `s = size/100`: `gm = 1 - smoothstep(0, s, coord)` when `s > 0`, else 0. `gm` is 1 at the colorized edge/centre line and fades to 0 at `coord = s`.
7. **Output.** `w = gm * opacity/100 * (1 - mix_with_original/100)`; `out = mix(src, ramp, w)` per channel on straight RGB, re-premultiplied by unchanged source alpha.
8. **Grad view.** Shows `ramp * gm * opacity/100`, multiplied by source alpha; Mix with Original is not applied to the diagnostic view.

## Alpha and colour handling

Input/output are premultiplied RGBA8. RGB is unpremultiplied when alpha > 1e-6, clamped 0..1 and processed as straight colour; output is re-premultiplied by unchanged alpha. Transparent pixels output RGB 0. Colour parameters are clamped 0..1; any alpha component is ignored.

## Caps, approximations and performance

- Single `shader` pass, zero texture taps. Output returns the source early when no colours are enabled, opacity is 0, size is 0 or Mix with Original is 100; corner pin only runs when corners differ from identity (3 fixed iterations).
- **Colour ramp interpolation** is clean-room: brightness positions sort the enabled colour stops and sample a piecewise-linear ramp. The vendor's exact sampling and default colours are unpublished. Positions may be equal or out of order; sorting handles them deterministically, and a single enabled stop becomes a constant colourisation (gradient semantics).
- **Enable** removes a stop from the ramp. With two remaining stops they interpolate across the whole brightness range; with one remaining stop that colour is used across the image. This is standard gradient-stop behavior and a clean-room interpretation of "determines whether or not the color contributes to the gradient".
- **ND Brightness** multiplies the sampled colorized gradient by 2^-ND (0..4 stops), matching "darkens the colored portion of the grad".
- Position uses 0..100% mapped to Rec.709 luma 0..1, matching the docs' 0 = shadows, 50 = midtones, 100 = highlights. Corner pin uses 3 Newton iterations for convex quads.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Output shows the colorized image; Grad shows the colorized gradient layer (the brightness-sampled colour ramp, darkened by ND Brightness and weighted by the grad mask) over black, premultiplied by source alpha. |
| opacity | float | 80 | 0..100 (percent) | Overall opacity of the colorization: blends the colorized gradient toward the original source inside the gradient region. |
| shadows_enabled | bool | true | true / false | Determines whether the Shadows colour contributes to the brightness gradient. |
| shadows_color | color | "#16264a" | colour | Colour applied at the Shadows Position in the brightness ramp. Clean-room default deep navy. |
| shadows_position | float | 0 | 0..100 (percent) | Source Rec.709 brightness at which the Shadows colour is applied: 0 = shadow areas, 50 = midtones, 100 = highlights. |
| midtones_enabled | bool | true | true / false | Determines whether the Midtones colour contributes to the brightness gradient. |
| midtones_color | color | "#b5523b" | colour | Colour applied at the Midtones Position in the brightness ramp. Clean-room default terracotta. |
| midtones_position | float | 50 | 0..100 (percent) | Source Rec.709 brightness at which the Midtones colour is applied: 0 = shadow areas, 50 = midtones, 100 = highlights. |
| highlights_enabled | bool | true | true / false | Determines whether the Highlights colour contributes to the brightness gradient. |
| highlights_color | color | "#ffe3a3" | colour | Colour applied at the Highlights Position in the brightness ramp. Clean-room default pale gold. |
| highlights_position | float | 100 | 0..100 (percent) | Source Rec.709 brightness at which the Highlights colour is applied: 0 = shadow areas, 50 = midtones, 100 = highlights. |
| nd_brightness | float | 0 | 0..4 (stops) | Neutral-density darkening of the colorized portion of the grad in stops (multiplier 2^-ND); 0 = none. |
| type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left) or symmetric strip orientation (Horizontal Strip, Vertical Strip). |
| size | float | 100 | 0..100 (percent) | Extent of the graduated transition from the colorized edge (or strip centre line) to the untouched image; 0 disables the effect. |
| angle | float | 0 | -180..180 (degrees) | Rotates the gradient direction vector around gradient-space centre. |
| upper_left | vec2 | [0,0] | normalised vec2 | Upper-left corner of the gradient quad in normalised layer coordinates (x right, y down). |
| upper_right | vec2 | [1,0] | normalised vec2 | Upper-right corner of the gradient quad. |
| lower_right | vec2 | [1,1] | normalised vec2 | Lower-right corner of the gradient quad. |
| lower_left | vec2 | [0,1] | normalised vec2 | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered result back toward the original source; 0 = fully filtered, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented Continuum GPU Rendering menu kept for control parity; NinoCut always computes in f32, so it does not change output. |

## Presets

| Preset | Description |
| --- | --- |
| cinematic_teal_orange | Deep teal-blue shadows, terracotta midtones and golden highlights with slight ND darkening. |
| classic_sepia | Warm sepia colorization from near-black umber through amber-brown to cream highlights. |
| vaporwave | Midnight-violet shadows, hot magenta midtones and neon cyan highlights in a slightly rotated gradient with ND darkening. |
| infrared | False-colour infrared look: dark green-black shadows, red-orange midtones and pale pink highlights. |
| golden_hour | Violet-brown shadows, warm terracotta midtones and golden highlights rotated 15 degrees. |
| faded_pastel | Soft pastel navy, dusty rose and cream ramp blended 65% opacity and mixed 20% back with the original. |
| shadows_highlights_only | Two-colour blue-to-gold ramp with the midtone stop disabled. |
| grad_preview | Diagnostic Grad view of the default three-colour ramp in a left-to-right gradient covering 70% of the frame. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_colorize_gradient' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_colorize_gradient' --out 'D:/fx/ninocut-fx-test/wave2/bcc_colorize_gradient/plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-colorize-gradient/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
