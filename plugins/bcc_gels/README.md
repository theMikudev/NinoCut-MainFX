# BCC+ Gels

NinoCut MainFX effect `com.themikudev.mainfx.bcc_gels` — clean-room v3 implementation of **BCC+ Gels** (Boris FX Continuum 2027, category *BCC Grads and Tints*).

Simulates the coloured filters, or gels, that photographers, cinematographers and lighting designers place in front of lights. A gel can cover the full frame or be limited by an optional directional gradient. Built only from public documentation; no vendor code was used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Output / Grad) | `view`: Output shows the gelled image; Grad shows the effective gel layer over black, premultiplied by source alpha. |
| Color → Color | `color`: lighting gel colour (clean-room default Moonlight Blue `#3a86ff`). |
| Color → Opacity | `opacity` 0..100%: opacity/strength of the colour filter. |
| Color → Preserve Highlights | `preserve_highlights` 0..100%; reduces gel weight on bright pixels. |
| Color → Exposure Compensation | `exposure_compensation` -4..4 stops; gain 2^stops applied to the gel result. |
| Grad → ND Brightness | `nd_brightness` 0..4 stops; multiplier 2^-ND on the coloured gel result. |
| Grad → Type | `type`: Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip. |
| Grad → Size / Angle | `size` 0..100%, `angle` -180..180 degrees. |
| Grad → Corner Pin | `upper_left`, `upper_right`, `lower_right`, `lower_left` normalised vec2 corners. |
| Mix with Original | `mix_with_original` 0..100%; 0 = gelled, 100 = original. |
| GPU Rendering | `gpu_rendering` compatibility enum; NinoCut always computes in f32, so it has no visual effect. |
| Optional gradient ("Gels can optionally use a gradient") | `use_gradient` boolean, default off (full-frame gel); on limits the gel with the Grad controls. |

Boris FX does not publish numeric defaults, ranges or internal formulas. Defaults, bounds, presets and formulas below are clean-room choices. Mocha/Pixel Chooser masks, Compare Mode, FX Editor preset management and host GPU/colour-management controls are omitted.

## Formulas (clean-room)

1. **Gel colour and gains.** Straight source RGB; gel colour `C` clamped 0..1. `ev = 2^exposure_compensation` and `nd = 2^(-nd_brightness)`; combined gain `g = ev * nd`.
2. **Gradient mask.** `gm = 1` when `use_gradient` is off. When on: normalised pixel centres `(pu, pv) = ((x+0.5)/width, (y+0.5)/height)`; identity corner pins skip the solve, otherwise the bilinear quad map is inverted with 3 fixed Newton iterations (steps skipped when |det| <= 1e-6). Direction vectors: Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`; strips use symmetric axes `(0,1)`/`(1,0)`. Angle rotates the vector. Linear `coord = 0.5 + proj/(2*ext)`; strip `coord = |proj|/ext`, clamped 0..1. With `s = size/100`: `gm = 1 - smoothstep(0, s, coord)` when `s > 0`, else 0.
3. **Highlight protection.** Rec.709 straight luma `Y`; `hp = 1 - preserve_highlights/100 * smoothstep(0.5, 1.0, Y)`.
4. **Filtered colour.** `filtered = clamp(src * C * g, 0, 1)` per channel on straight RGB. This is the photographic colour-filter (absorption) model; exposure compensation brightens after the gel multiplication and ND Brightness darkens it.
5. **Weights and output.** `wf = gm * opacity/100 * hp`; `w = wf * (1 - mix_with_original/100)`; `out = mix(src, filtered, w)`; re-premultiplied by unchanged source alpha.
6. **Grad view.** Shows `clamp(C * g, 0, 1) * wf` in RGB, multiplied by source alpha. Mix with Original is not applied to the diagnostic view.

## Alpha and colour handling

Input/output are premultiplied RGBA8. RGB is unpremultiplied when alpha > 1e-6, clamped to 0..1, processed on straight RGB and re-premultiplied by unchanged alpha. Transparent pixels output RGB 0. Colour parameters are clamped 0..1; any alpha component is ignored.

## Caps, approximations and performance

- Single `shader` pass, zero texture taps. In full-frame mode (`use_gradient` off) all gradient geometry is skipped. Neutral Output settings (opacity 0, mix 100, or gradient mode with size 0) return the source early; corner pin only runs when its corners are non-identity (3 fixed iterations).
- **Gel filter maths** uses the photographic multiplicative filter model; the vendor's exact spectral/gel response and default gel colour are unpublished. The default Moonlight Blue is a clean-room choice and the other classic gel looks are provided as effect presets, not as a documented menu.
- **use_gradient** is a clean-room integration switch representing the documented optional gradient; the docs do not publish the vendor toggle's exact UI shape.
- **ND Brightness** is a uniform neutral-density multiplier on the gelled colour in stops (0..4), not a separate spatial gradient; this matches "darkens the coloured portion of the grad".
- Preserve Highlights uses smoothstep over Rec.709 luma 0.5..1.0; Exposure Compensation is a linear-stop gain; corner pin uses 3 Newton iterations for convex quads.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Grad | Output shows the image through the gel filter; Grad shows the effective gel layer over black (premultiplied by source alpha) for positioning. |
| color | color | "#3a86ff" | colour | Colour of the lighting gel filter placed over the image. Clean-room default Moonlight Blue; presets offer other classic gel colours. |
| opacity | float | 75 | 0..100 (percent) | Opacity (strength) of the colour filter; 0 leaves the source unchanged. |
| preserve_highlights | float | 35 | 0..100 (percent) | Reduces the gel weight on bright pixels with a smoothstep over Rec.709 luma 0.5..1.0 so white areas stay white. |
| exposure_compensation | float | 0 | -4..4 (stops) | Brightens (positive) or darkens (negative) the gel result in stops to add back brightness lost through the filter; gain 2^stops. |
| nd_brightness | float | 0 | 0..4 (stops) | Neutral-density darkening of the coloured gel region in stops (multiplier 2^-ND); applies in full-frame and gradient modes. |
| use_gradient | bool | false | true / false | Clean-room integration switch matching the documented optional grad: off applies the gel over the full frame; on limits the gel with Type, Size, Angle and Corner Pin as a graduated transition back to the original image. |
| type | enum | "Top-to-bottom" | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left) or symmetric strip orientation (Horizontal Strip, Vertical Strip). Used when Use Gradient is on. |
| size | float | 60 | 0..100 (percent) | Extent of the graduated transition from the coloured edge (or strip centre line) to the untouched image when Use Gradient is on; 0 disables the gel. |
| angle | float | 0 | -180..180 (degrees) | Rotates the gradient direction vector around gradient-space centre. Used when Use Gradient is on. |
| upper_left | vec2 | [0,0] | normalised vec2 | Upper-left corner of the gradient quad in normalised layer coordinates (x right, y down). |
| upper_right | vec2 | [1,0] | normalised vec2 | Upper-right corner of the gradient quad. |
| lower_right | vec2 | [1,1] | normalised vec2 | Lower-right corner of the gradient quad. |
| lower_left | vec2 | [0,1] | normalised vec2 | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the gelled result back toward the original source; 0 = fully gelled, 100 = original. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Documented Continuum GPU Rendering menu kept for control parity; NinoCut always computes in f32, so it does not change output. |

## Presets

| Preset | Description |
| --- | --- |
| moonlight_blue | Full-frame cool blue moonlight gel with mild highlight protection and gentle ND darkening. |
| golden_amber | Full-frame warm amber gel with exposure compensation to recover brightness. |
| rose_pink | Full-frame rose-pink stage gel with moderate strength. |
| leaf_green | Full-frame leaf-green gel for a theatrical green wash. |
| lavender_wash | Soft full-frame lavender gel with stronger highlight preservation. |
| graduated_sky_blue | Sky-blue gel limited to the top of frame, fading out smoothly by 55% height. |
| graduated_cto_warm | Warm orange colour-temperature gel graduated upward from the bottom, rotated -15 degrees. |
| center_magenta_strip | Symmetric vertical-strip magenta gel concentrated at the centre of frame. |
| grad_preview | Diagnostic Grad view of a graduated blue gel with 0.2 stops ND for positioning. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_gels' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_gels' --out 'D:/fx/ninocut-fx-test/wave2/bcc_gels/plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-gels/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
