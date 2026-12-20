# BCC+ Dual Gradient

NinoCut MainFX effect `com.themikudev.mainfx.bcc_dual_gradient` - clean-room v3 implementation of **BCC+ Dual Gradient** (Boris FX Continuum 2027, category *BCC Grads and Tints*).

The filter applies two photographic colour filters to an image and blends them with a gradient; presets cover popular colour-gradient filter looks and custom colours can be created. Built only from public documentation; no vendor code or binaries were used.

## Documentation mapping

| Documented control / group | Implementation |
| --- | --- |
| View (Output / Grad) | `view`: Output shows the filtered image; Grad shows the dual gradient (Color 1 fading into Color 2 through the gradient mask) as a colour layer. |
| Color 1 Group -> Presets, Color, Opacity | `color_1_preset` (Custom, Warming, Cooling, Tobacco, Sky, Sepia), `color_1` picker, `color_1_opacity` 0..100%. `color_2_preset`, `color_2`, `color_2_opacity` mirror the same controls for the second photographic filter (the public control table lists only Color 1 explicitly while the function describes two filters). |
| Highlights -> Preserve Highlights | `preserve_highlights` 0..100%: reduces both filter weights on bright pixels. |
| Highlights -> Exposure Compensation | `exposure_compensation` 0..100%: uniform gain that adds back a fraction of the luma lost to the filters. |
| Grad -> Type, Size, Angle | `type` (Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip), `size` 0..100%, `angle` -180..180 degrees. |
| Grad -> Corner Pin: Upper-Left, Upper-Right, Lower-Right, Lower-Left | `upper_left`, `upper_right`, `lower_right`, `lower_left` normalised vec2 corners. |
| Grad -> Mix with Original | `mix_with_original` 0..100%; 0 = filtered, 100 = original. |
| Grad -> GPU Rendering | `gpu_rendering` compatibility enum (Default, 16 Bit Float, 32 Bit Float, Disabled); NinoCut always computes in f32, so it has no visual effect. |

Boris FX does not publish numeric defaults, ranges, exact filter colours or internal formulas for this filter. The defaults, bounds, preset filter colours and formulas below are clean-room choices. Mocha/Pixel Chooser masks, Compare Mode, FX Editor preset management and host GPU/colour-management controls are omitted.

## Formulas (clean-room)

1. **Coordinates and corner pin.** Pixel centres are `(pu, pv) = ((x + 0.5) / width, (y + 0.5) / height)`. Identity corners skip the solve. Otherwise the forward bilinear quad map is inverted with 3 fixed Newton iterations; steps with |det| <= 1e-6 are skipped.
2. **Direction.** Base vector: Top-to-bottom `(0,1)`, Bottom-to-top `(0,-1)`, Left-to-right `(1,0)`, Right-to-left `(-1,0)`; Horizontal Strip uses symmetric axis `(0,1)`, Vertical Strip `(1,0)`. Angle rotates the vector. Linear coordinate is `coord = 0.5 + proj/(2*ext)`; strip coordinate is `|proj|/ext`, clamped 0..1.
3. **Gradient mask.** With `s = size/100`: `gm = 1 - smoothstep(0, s, coord)` when `s > 0`, else 0. `gm = 1` at the gradient edge/centre line (Color 1 only), `gm = 0` beyond Size (Color 2 only).
4. **Resolved filter colours.** Preset colours: Warming (1.00, 0.62, 0.33), Cooling (0.36, 0.58, 1.00), Tobacco (0.72, 0.48, 0.26), Sky (0.30, 0.68, 0.98), Sepia (0.64, 0.48, 0.30). `Custom` uses the colour picker values.
5. **Highlight preservation.** Rec.709 luma `Y0 = 0.2126R + 0.7152G + 0.0722B` on straight RGB; `hp = 1 - preserve_highlights/100 * smoothstep(0.5, 1.0, Y0)`; effective opacities `o1 = color_1_opacity/100 * hp`, `o2 = color_2_opacity/100 * hp`.
6. **Photographic filters.** Multiplicative transmission in straight RGB: `f1 = c * (1 - o1 + o1 * col1)`, `f2 = c * (1 - o2 + o2 * col2)`.
7. **Gradient blend.** `f = mix(f2, f1, gm)`.
8. **Exposure compensation.** `Y1` is the luma of `f`; `gain = min(1 + exposure_compensation/100 * max(Y0 - Y1, 0) / max(Y1, 0.001), 4)`; `f = clamp(f * gain, 0, 1)`.
9. **Mix and output.** Output RGB = `mix(f, c, mix_with_original/100)`, premultiplied by the unchanged source alpha. Grad view outputs `mix(col2, col1, gm)` as the layer, premultiplied by source alpha, and ignores Mix with Original.

## Alpha and colour handling

Input and output are premultiplied RGBA8. The shader unpremultiplies with `rgb / alpha` when `alpha > 1e-6` (otherwise RGB is 0), clamps straight RGB to 0..1, performs all filtering on straight RGB and re-premultiplies by the unchanged source alpha. Fully transparent pixels output transparent black in Output view and in Grad view.

## Caps, approximations and performance

- Single `shader` pass with zero texture taps or auxiliary passes. Geometry (corner pin, direction, mask) is skipped completely on neutral Output settings (Mix with Original 100% or both filter opacities 0%). Corner-pin inversion only runs when corners differ from identity and uses 3 fixed iterations.
- **Filter model:** photographic filters are clean-room multiplicative transmission colours; the vendor's spectral filter curves are undocumented. **Preset filter colours**, the 0.5..1.0 luma highlight-protection band, the exposure compensation gain (with 4x cap) and all numeric defaults/ranges are clean-room choices. The six colour-preset names are descriptive starting points, not vendor preset names.
- Grad view is a diagnostic dual-colour gradient layer, not a literal vendor preview.
- Fuel: NinoCut image calls get `min(2,000,000,000, 200,000,000 + width*height*1024)` wasm instructions. This single-pass, tap-free shader uses only per-pixel arithmetic (at most 3 Newton iterations for non-identity corner pins), so it stays far below the budget at any supported resolution. Output is `rgba8`, dimensions `same`.

## Parameters

| Name | Type | Default | Range / options | Description |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Grad | Output = filtered image; Grad = dual-gradient colour layer. |
| color_1_preset | enum | Custom | Custom, Warming, Cooling, Tobacco, Sky, Sepia | Photographic filter starting point for Color 1. |
| color_1 | color | #ffb36b | colour | Color 1 picker (used when color_1_preset is Custom). |
| color_1_opacity | float | 80 | 0..100 (%) | Strength of filter 1 where the gradient mask is 1. |
| color_2_preset | enum | Custom | Custom, Warming, Cooling, Tobacco, Sky, Sepia | Photographic filter starting point for Color 2. |
| color_2 | color | #3b6fd9 | colour | Color 2 picker (used when color_2_preset is Custom). |
| color_2_opacity | float | 80 | 0..100 (%) | Strength of filter 2 where the gradient mask is 0. |
| preserve_highlights | float | 20 | 0..100 (%) | Reduces filter weight on bright pixels (luma smoothstep 0.5..1.0). |
| exposure_compensation | float | 25 | 0..100 (%) | Restores a fraction of the luma lost to the filters (gain capped at 4x). |
| type | enum | Top-to-bottom | Top-to-bottom, Bottom-to-top, Left-to-right, Right-to-left, Horizontal Strip, Vertical Strip | Gradient direction or symmetric strip orientation. |
| size | float | 50 | 0..100 (%) | Extent of the Color 1 -> Color 2 transition; 0 = Color 2 everywhere. |
| angle | float | 0 | -180..180 (degrees) | Rotates the gradient direction vector. |
| upper_left | vec2 | [0,0] | normalised vec2 | Upper-left corner of the gradient quad. |
| upper_right | vec2 | [1,0] | normalised vec2 | Upper-right corner of the gradient quad. |
| lower_right | vec2 | [1,1] | normalised vec2 | Lower-right corner of the gradient quad. |
| lower_left | vec2 | [0,1] | normalised vec2 | Lower-left corner of the gradient quad. |
| mix_with_original | float | 0 | 0..100 (%) | Blends filtered result toward the original; 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility enum; no visual effect in NinoCut (always f32). |

No extra inputs are declared.

## Presets

| Preset | Description |
| --- | --- |
| sky_warmup | Warming filter at the top fading into a gentle cooling filter, with strong highlight protection. |
| teal_orange | Orange top-to-bottom gradient into teal, the classic blockbuster split. |
| tobacco_sepia | Vintage Tobacco-to-Sepia blend sweeping from left to right. |
| cool_steel | Steel-blue cooling rising from the bottom into a pale cool grade. |
| strip_duotone | Symmetric vertical-strip duotone: magenta centre fading to cyan edges. |
| soft_nd_warm | Subtle warm-to-slate graduated tint mixed 25% back with the original. |
| grad_preview | Diagnostic Grad view of Warming fading into Cooling with no image filtering. |

## Build

```pwsh
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_dual_gradient' --check --json
& 'D:/fx/ninocut-sdk-v1.8.0/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/bcc_dual_gradient' --out 'D:/fx/ninocut-fx-test/wave20/bcc_dual_gradient/plugin.wasm' --no-package --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/continuum/bcc-dual-gradient/
- https://borisfx.com/documentation/continuum/bcc-effects-list/
- https://borisfx.com/documentation/continuum/bcc-common-controls/
- Research summary: `research/parts/third_continuum.md` (Continuum - BCC+ Dual Gradient)

License: MIT. BCC and Continuum are trademarks of Boris FX; this is an independent clean-room implementation.
