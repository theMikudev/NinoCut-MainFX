# EdgesInDirection

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_edgesindirection` (Sapphire 2027 **EdgesInDirection**, S_EdgesInDirection, Edge Effects). Clean-room remake from public documentation and paraphrased research notes only.

Finds edges that are perpendicular to a chosen **Direction** vector and suppresses edges facing other ways. **Bidirectional** makes edges facing toward and away from Direction equal; **Offset Color** is added to the result, so a gray offset makes the dark side of edges visible. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** Internal kernels are undocumented. This plugin uses a four-tap diagonal RGB gradient stencil, projects gradients onto the normalized Direction vector, and shapes the result with brightness, saturation and additive Offset Color. Math below is exact for this plugin, not 1:1 with Sapphire.

## Pipeline and formulas

Coordinates are `x` right, `y` down; `s = min(W,H)`.

1. **Reach.** `d = max(1, 1 + Edge Smooth * s)`. Subpixel Smooth on: fractional `d`, bilinear taps. Off: `d = max(1, round(d))`, nearest taps.
2. **Four diagonal RGB taps** NW, NE, SW, SE at `(x±d, y±d)`. In Normal opacity, each tap's RGB is divided by its alpha (0 when alpha <= 0.00001); All Opaque and As Premult use stored RGB.
3. **Per-channel gradients.** `gx_c = 0.25*((NE+SE)-(NW+SW))`, `gy_c = 0.25*((SW+SE)-(NW+NE))` (c = R,G,B).
4. **Direction projection.** Direction vector `(dx, dy)` (default `[0.389, 0.361]`) is normalized to `u = (dx, dy) / hypot(dx, dy)`; a zero vector gives `u = (0, 0)`. Per-channel projection `p_c = gx_c * ux + gy_c * uy`. An edge whose gradient normal is parallel to `u` (edge contour perpendicular to Direction) responds maximally. With **Bidirectional off**, `e_c = max(p_c, 0)` keeps only the side facing along Direction; with it on, `e_c = abs(p_c)` treats both sides equally. Projection is done per channel, so coloured edges retain channel-dependent strengths.
5. **Appearance.** `m_c = 2 * e_c * Brightness`; `L = 0.2126*m_R + 0.7152*m_G + 0.0722*m_B`; `F_c = L + (m_c - L) * Saturation + OffsetColor_c` (Saturation default 1; 0 = monochrome; negative allowed -2..10). In non-bidirectional mode the suppressed negative side shows only **Offset Color** (for example gray 0.25), matching the documented hint.
6. **Opacity.** Normal: output RGB = `clamp(F, 0, 1) * a`, alpha = source alpha `a`; All Opaque: `clamp(F, 0, 1)`, alpha = 1; As Premult: detection on stored RGB and output `min(clamp(F,0,1), a)`, alpha = `a`.
7. **Mask.** Off ignores the optional mask. On: 5-tap cross blur at centre + four cardinal offsets `±Blur Mask * s` with weights centre 1, neighbours `exp(-0.5)` (~0.6065; total 3.4260), or centre only when `sigma_m <= 0.0001`. Mask Use Luma = Rec.709 luminance of stored mask RGB, Alpha = mask alpha. Invert flips. Final RGB = `mix(source_stored_RGB, premult_result_RGB, m)`; output alpha from Opacity (mask does not alter alpha). Missing mask = black (source output unless inverted).
8. **Show Direction** is the documented on-screen Direction widget switch for AE/Premiere; it is accepted as a no-op compatibility parameter and draws nothing in NinoCut.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| edge_smooth | float | 0.0224 | 0..4 (x short side) | Increase for thicker and smoother edges. Clean-room stencil reach d = max(1, 1 + Edge Smooth * min(width, height)) pixels; diagonal neighbour taps sit at +/-d. Documented default 0.0224, range 0 or greater (NinoCut cap 0..4). |
| subpixel_smooth | bool | true | — | On: the stencil reach is fractional and diagonal samples use bilinear filtering for smooth animation. Off: the reach is rounded to whole pixels and samples use nearest filtering. |
| brightness | float | 1 | 0..10 (x) | Scales the brightness of the directional edge result before Saturation and Offset Color. Documented default 1, range 0 or greater (NinoCut cap 0..10). |
| saturation | float | 1 | -2..10 (x) | Scales colour saturation around Rec.709 luminance. 1 unchanged, 0 monochrome, above 1 more intense, negative complementary chroma. Documented default 1, range -2..10. |
| offset_color | color | [0,0,0] | — | Colour added to the result after Saturation and before opacity/clamping. Use a gray (for example [0.2,0.2,0.2]) to make the darker side of edges facing away from Direction visible where the signed projection is clamped to zero. Documented default rgb [0 0 0]. |
| direction | vec2 | [0.389,0.361] | — | Direction vector (X right, Y down in image coordinates). Edges perpendicular to this direction are selected; the default [0.389, 0.361] is the documented Sapphire default. A zero-length vector produces no edge projection (Offset Color only). |
| bidirectional | bool | false | — | If on, edges facing toward and away from Direction are treated equally (absolute projection). If off (default), only the positive projection is kept and the opposite side of edges is suppressed (visible only through Offset Color). Documented default off. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity/transparency handling. Normal: unpremultiply stored RGB, detect or colour straight colour, output premultiplied by source alpha. All Opaque: ignore alpha, process stored RGB as opaque, output alpha 1. As Premult: process stored premultiplied RGB directly and clamp the premultiplied result to source alpha. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input is reduced to monochrome (used only when Use Mask is on). Luma: Rec.709 luminance of mask RGB. Alpha: mask alpha only. Documented default Luma. |
| blur_mask | float | 0.05 | 0..4 (x short side) | Softens the optional mask input with a 5-tap cross Gaussian whose tap offset is Blur Mask * min(width, height) pixels. Documented default 0.05, range 0 or greater (NinoCut cap 0..4). No effect unless Use Mask is on. |
| invert_mask | bool | false | — | Inverts the blurred mask so the effect applies where the mask is black instead of white. Documented default off. No effect unless Use Mask is on. |
| use_mask | bool | false | — | NinoCut port switch for Sapphire Mask = None: off (default) ignores the optional mask input and processes the whole frame; on enables the optional matte (white = effect result, black = source clip). Missing optional inputs sample as black, so enable only together with --effect-input mask=<image>. |
| show_direction | bool | true | — | Sapphire on-screen Direction widget switch. Accepted for compatibility; it has no pixel effect in headless NinoCut and no widget is drawn. Documented default on. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Optional Matte/Mask input (Sapphire Mask layer). White areas use the effect result, black areas use the Source clip. Read only when Use Mask is on; pass with --effect-input mask=<image>. When omitted while enabled it samples as black (source output unless Invert Mask is on). |

## Presets

| Preset | Description |
| --- | --- |
| `directional_default` | Documented defaults: Edge Smooth 0.0224, Direction [0.389, 0.361], Bidirectional off, Brightness 1, Saturation 1, black Offset Color, Normal opacity, no mask. |
| `bidirectional_soft` | Both sides of Direction-aligned edges equally visible with softer 0.04 Edge Smooth and Brightness 1.3. |
| `vertical_edges_mono` | Direction [1, 0] selects gradients along X, i.e. vertical edges, with Bidirectional off, monochrome output (Saturation 0) and Brightness 1.5. |
| `horizontal_edges_mono` | Direction [0, 1] selects gradients along Y, i.e. horizontal edges, with Bidirectional off, monochrome output and a softer 0.03 Edge Smooth. |
| `diagonal_neon` | Diagonal Direction [0.7, 0.7] with Bidirectional on, Brightness 2.0, Saturation 2.0 and 0.03 Edge Smooth for vivid two-sided diagonal outlines. |
| `chalk_outline` | Bidirectional directional edges with gray Offset Color [0.25, 0.25, 0.25] so both the lit and shadow side of the edge stay visible as a chalk-like outline, Saturation 0 and Brightness 1.6. |
| `masked_alpha_direction` | Bidirectional diagonal Direction edges gated by the optional mask Alpha (--effect-input mask=<image>): Use Mask on, Blur Mask 0.03, Brightness 1.5. Without a mask input the black matte leaves the source unchanged. |

## Caps, approximations and differences from Sapphire

- **Clean-room stencil/direction math:** four diagonal RGB taps, gradient projection `p_c = gx_c*ux + gy_c*uy`, doubled projection normalization, then Brightness -> Saturation -> additive Offset Color. Sapphire's kernel and internal ordering are undocumented.
- **Direction convention:** X right, Y down in image coordinates, as in the rest of the suite. Direction `[1, 0]` selects vertical edges (horizontal gradient); `[0, 1]` selects horizontal edges. Rotate a direction to select angled edges.
- **Caps:** Edge Smooth 0..4 (fraction of short side), Brightness 0..10, Saturation -2..10, Blur Mask 0..4, Direction arbitrary finite vec2, Bidirectional bool, Offset Color RGB, Opacity Normal/All Opaque/As Premult, Mask Use Luma/Alpha, Invert Mask/Use Mask bool, Show Direction bool no-op.
- **Not implemented:** Mocha/tracking suite, preset UI, OCIO, motion blur, host on-screen widget drawing.
- **Alpha/output:** RGBA8 premultiplied, same dimensions, clamped 0..1.

## Performance and fuel

One shader, no passes, no loops. Per pixel: 12 source RGB reads (four diagonal taps) + up to 4 alpha reads only when Opacity = Normal; optional mask adds 5 alpha reads (Mask Use Alpha) or 15 channel reads (Luma) when Use Mask is on, and zero otherwise; plus 4 centre/source reads for mask compositing. Bounded deterministic work far below SDK 1.8.0 fuel `min(2,000,000,000, 200,000,000 + W*H*1024)` for every preset.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgesindirection' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgesindirection' --out 'D:\fx\ninocut-fx-test\wave3\sapphire_edgesindirection\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and EdgesInDirection are trademarks of Boris FX, used only to identify the documented effect.
