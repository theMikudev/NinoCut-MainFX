# BCC+ Light Wrap

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_light_wrap` (BCC Key and Blend remake, catalog slug `bcc_light_wrap`, type effect).

## Clean-room note and fuel

BCC+ Light Wrap (Continuum 2027, BCC Key and Blend category) "reflects the background image around the foreground's edges to create a border", giving the illusion that light from the background reflects onto the foreground for a more convincing composite. Public documentation lists 20 controls/notes in 1 group: View (Output, Wrap Only, Wrap on Black, Edge Map), Wrap Source (Background Layer / Solid Color), Background Layer, Solid Color, Background, Wrap Color, Softness (softens the edges of the border), Lightness (negative darkens / positive lightens the reflected image), Width (sets the width of the reflection/wrap; higher = larger border), Blend Mode, Mix with Original and GPU Rendering (Default, 16 Bit Float, 32 Bit Float, Disabled). Internal formulas, defaults and ranges are unpublished. Every formula, constant, bound and preset here is a clean-room choice; no vendor code, presets or stock data were used.

Fuel: 2 passes + shader. Pass `lw_edge` probes 8 nearest alpha neighbors (4 axis + 4 diagonal at Width/sqrt(2)) and early-outs at 0 taps when `width < 0.5` or foreground alpha is 0. Pass `lw_soft` is a 5-tap bilinear cross blur and early-outs to 1 tap when `softness < 0.5`. Shader: ≤ 2 source/background sets (≤ 8 nearest taps) and no loops. Worst case ≈ 13 alpha taps + 8 color/alpha taps per pixel, deterministic RGBA8.

## Behavior and formulas

1. **Foreground edge band (pass `lw_edge`)**: foreground alpha for edge detection is the optional `matte` input's alpha when supplied, else source alpha. For `Width w >= 0.5` and alpha `> 0`, probe 8 nearest neighbor alphas at offsets `(±w, 0), (0, ±w), (±w/sqrt2, ±w/sqrt2)` (clamped at borders) and take minimum `m`. Raw edge weight `e = foreground_alpha * clamp(1 - m, 0, 1)`: pixels whose probe ring reaches transparency (or semi-transparency) receive wrap; pixels deeper than Width inside an opaque area receive none. `w < 0.5` gives weight 0.
2. **Softness (pass `lw_soft`)**: if `Softness s >= 0.5`, blur the edge band with a 5-tap bilinear cross, radius `s*0.5` px, weights 0.4 center + 0.15 for each of left/right/up/down. `s < 0.5` copies the raw band. The result is the wrap weight `wt`.
3. **Wrap source color**: `Solid Color` uses `Wrap Color`. `Background Layer` reads the optional `background` input nearest-sampled at the pixel, unpremultiplies its RGB by its alpha (0 if background alpha is 0) and falls back to `Wrap Color` when no background input is connected.
4. **Lightness**: `L = lightness/100`. If `L < 0`, wrap RGB is multiplied by `1 + L` (L = -1 gives black). If `L >= 0`, wrap RGB is lifted toward white: `c + (1 - c) * L` (L = +1 gives white). 0 leaves the sampled wrap color unchanged.
5. **Blend Mode** (wrap color `w` over foreground straight RGB `f`): Screen `1 - (1 - f)(1 - w)`; Add `clamp(f + w, 0, 1)`; Lighten `max(f, w)`; Overlay with foreground as base `f < 0.5 ? 2fw : 1 - 2(1-f)(1-w)`; Soft Light with wrap as blend over foreground base `(1 - 2w)f^2 + 2wf`.
6. **Output view**: wrapped foreground straight RGB `= mix(f, blended, wt)`, premultiplied by source alpha, then mixed toward the original premultiplied source by `mix_with_original/100`. If the `background` input is connected it is composited `over` (nearest premultiplied RGBA): `out = fg + bg*(1 - source_alpha)`, `alpha = source_alpha + bg_alpha*(1 - source_alpha)`. Without a background input the wrapped foreground is output over transparency.
7. **Wrap Only view**: only the wrap light layer (`wrap_color * wt` premultiplied, alpha `wt`) composited `over` the `background` input when present, else output over transparency.
8. **Wrap on Black view**: the wrap light layer over opaque black: `out_rgb = wrap_color * wt`, alpha 1.
9. **Edge Map view**: opaque grayscale `wt` (alpha 1) showing the softened edge band where the wrap is composited.
10. **Early-outs**: `width < 0.5` gives weight 0 (no wrap; Output equals source over background); foreground alpha 0 gives weight 0; `softness < 0.5` skips the blur taps; solid source skips background color sampling (except backdrop compositing).

## Parameters

| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Wrap Only, Wrap on Black, Edge Map | Effect Controls | Output = wrapped foreground (mixed with original) over optional background; Wrap Only = wrap light layer over background/transparency; Wrap on Black = opaque wrap light only; Edge Map = softened edge matte as opaque grayscale. |
| wrap_source | enum | "Background Layer" | Background Layer, Solid Color | Wrap Source | Reflected light source: background input RGB (falls back to Wrap Color when absent) or solid Wrap Color. Collapses the documented Background Layer / Solid Color selectors. |
| wrap_color | color | "#ffffff" | color | Wrap Source | Solid wrap light color (also fallback when no background input is connected). |
| width | float | 12 | 0..50 (pixels) | Wrap | Wrap border width; 8 alpha probes at Width (axis) and Width/sqrt(2) (diagonal); raw weight = alpha*(1 - min probe alpha); < 0.5 disables. |
| softness | float | 8 | 0..50 (pixels) | Wrap | Softens the border by a 5-tap bilinear cross blur (0.4 center + 0.15 per arm) at radius Softness*0.5 px; < 0.5 skips. |
| lightness | float | 0 | -100..100 (%) | Wrap | Negative multiplies the wrap color by 1 + L (darker); positive lifts toward white by (1 - c)*L (lighter). |
| blend_mode | enum | "Screen" | Screen, Add, Lighten, Overlay, Soft Light | Composite | Blend of wrap color over foreground straight RGB before mixing by edge weight. |
| mix_with_original | float | 0 | 0..100 (%) | Composite | Output view only: blends the wrapped foreground back toward the original source before backdrop compositing. |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility | Documented compatibility control; all options use the same deterministic f32 RGBA8 path. |

## Presets

| Preset | Description |
| --- | --- |
| studio_soft | Background layer, Width 12, Softness 8, Lightness 10, Screen, Mix 0, Output. |
| strong_wrap | Width 24, Softness 14, Lightness 25, Screen. |
| warm_solid | Solid #ffcf8a, Width 16, Softness 10, Lightness 15, Screen. |
| cool_rim_add | Solid #7fb8ff, Width 10, Softness 6, Lightness 20, Add. |
| subtle_lighten | Background layer, Width 8, Softness 5, Lightness 0, Lighten, Mix with Original 30. |
| edge_map_debug | View Edge Map, Width 14, Softness 8. |
| wrap_only_preview | View Wrap Only, Width 16, Softness 10, Lightness 15, Screen. |

## Inputs and output

Implicit `source` (foreground) plus optional `background` (`role: background`) and `matte` (`role: matte`), both nearest sampled and `required: false`. `matte` alpha overrides source alpha for edge detection only; `background` supplies the wrap color (Background Layer) and the backdrop for Output/Wrap Only. Output is `rgba8`, `dimensions: same`, premultiplied RGBA.

## Caps, approximations, and fuel

- **Clean-room edge band**: the vendor does not publish how the wrap border is derived from the foreground. This plugin computes an 8-probe alpha ring at Width and builds an inward band whose raw weight is `alpha*(1 - min probe alpha)`; softness is a compact 5-tap cross blur, not a full Gaussian. The wrap appears where the probe ring reaches transparency, i.e., within Width px inside the foreground edge.
- **Wrap source selection**: the documented Background Layer / Solid Color / Background / Wrap Color controls are collapsed into `wrap_source` (enum) + `wrap_color` (color) + optional `background` input. With Background Layer selected but no background input, the wrap falls back to `wrap_color` so the effect still operates; with a transparent background input, sampled wrap RGB is 0 (no light).
- **Views**: Wrap Only shows the wrap light layer * composited over the background input (or transparency); Wrap on Black shows the wrap light over opaque black; Edge Map shows the softened edge weight as opaque grayscale. Output composites the wrapped foreground over the background input when connected (using source alpha), otherwise outputs the wrapped foreground over transparency.
- **Blend Modes**: Screen, Add, Lighten, Overlay and Soft Light are clean-room choices (the vendor list is not enumerated in the researched docs); Lightness curve, Width cap 0..50 px, Softness cap 0..50 px and all defaults/presets are clean-room. Mix with Original affects Output view only. GPU Rendering is compatibility-only.
- **Fuel**: 2 passes + shader; worst case 8 nearest alpha probes + 5 bilinear blur taps + ≤ 8 shader color/alpha taps per pixel; early-outs for width 0/alpha 0 (0 edge probes) and softness 0 (no blur taps). Low, bounded cost at any frame size within host limits.
