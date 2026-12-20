# EdgeColorize

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_edgecolorize` (Sapphire 2027 **EdgeColorize**, S_EdgeColorize, Edge Effects). Clean-room remake implemented only from public Boris FX documentation and paraphrased research notes (`research/parts/third_sapphire.md`). No Boris FX source, binaries, presets or assets were used.

Colours edges in the source clip according to the direction they face. **Top**, **Right**, **Bottom** and **Left** colours are blended by the edge-normal direction, **Rotate Colors** turns the palette around the direction wheel, **Brightness** scales the edge contribution, and **Background** is added underneath. **Edge Smooth** widens and softens the edges; **Subpixel Smooth** allows fractional, smoothly animatable reach.

> **Clean-room note.** Sapphire documents the controls, defaults and qualitative behaviour but not its internal kernel or colour-blending math. Everything below is an original clean-room choice, exact for this plugin and predictable, but not pixel-identical to Sapphire.

## Pipeline and formulas

Image coordinates are `x` right, `y` down; `W` and `H` are the frame dimensions and `s = min(W, H)`.

1. **Stencil reach.** `d = max(1, 1 + Edge Smooth * s)`. With **Subpixel Smooth** on, `d` is used fractionally and source taps use bilinear filtering (filter 1). With it off, `d = max(1, round(d))` and taps use nearest sampling (filter 0). At `Edge Smooth = 0` the reach stays at one pixel, so edges remain crisp.
2. **Four diagonal luminance taps** at `(x+d, y-d)`, `(x+d, y+d)`, `(x-d, y-d)`, `(x-d, y+d)` (NE, SE, NW, SW). Luminance is `Y = 0.2126 R + 0.7152 G + 0.0722 B`. Normal opacity uses straight colour: the premultiplied RGB of a tap is divided by its alpha (tap luma = 0 when alpha <= 0.00001). All Opaque and As Premult use the stored RGB directly.
3. **Gradient and strength.** `gx = 0.25 * ((NE + SE) - (NW + SW))`, `gy = 0.25 * ((SW + SE) - (NW + NE))`, length `L = hypot(gx, gy)`, strength `S = clamp(2 * L, 0, 1)`. A unit luma step gives strength 1 at the edge and a band roughly `2d` wide, so larger Edge Smooth produces thicker edges.
4. **Direction and palette.** For `L > 0`, the facing unit vector is `n = (gx / L, gy / L)` (it points towards the brighter side). With `R = radians(Rotate Colors)` and `ca = cos R, sa = sin R`, the palette lookup direction is `qx = nx*ca + ny*sa`, `qy = -nx*sa + ny*ca`. Positive Rotate Colors rotates the palette clockwise in screen space (Top colour moves to right-facing edges, Right to downward-facing, Bottom to left-facing, Left to upward-facing). Cardinal weights are `wt = max(-qy, 0)`, `wr = max(qx, 0)`, `wb = max(qy, 0)`, `wl = max(-qx, 0)`, normalized by their sum. Palette colour `C = (wt*Top + wr*Right + wb*Bottom + wl*Left) / (wt+wr+wb+wl)`; exactly diagonal edges blend the two adjacent colours. When `L = 0` (flat pixels), the trig/palette branch is skipped and the edge colour is zero.
5. **Edge/background composition.** Straight result `F = clamp(Background + C * S * Brightness, 0, 1)`. Background and edge colour are additive (black Background leaves non-edges black; a gray Background shows through under edges).
6. **Opacity.** Let `a` be the centre source alpha clamped to 0..1. Normal: output RGB = `F * a`, alpha = `a` (premultiplied). All Opaque: output RGB = `F`, alpha = 1. As Premult: detection is on stored premultiplied RGB and output RGB = `min(F, a)`, alpha = `a`.
7. **Mask.** With **Use Mask** off (default) the optional mask input is ignored and the whole frame is processed. With it on, the mask is sampled at the pixel and four cardinal offsets `±sigma_m`, `sigma_m = Blur Mask * s`; weights are centre 1 and each neighbour `exp(-0.5) ≈ 0.6065` (total 3.4260). If `sigma_m <= 0.0001` only the centre nearest sample is read. **Mask Use Luma** uses Rec.709 luminance of stored mask RGB; **Alpha** uses mask alpha. **Invert Mask** replaces `m` by `1 - m`. Final RGB = `mix(source_stored_RGB, premult_result_RGB, m)`; output alpha comes from the Opacity table (unchanged by the mask). A missing optional mask samples as black, so with Use Mask on and no input the output stays the source (unless Invert Mask is on).

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| edge_smooth | float | 0.0224 | 0..4 (x short side) | Increase for thicker and smoother edges. Clean-room stencil reach d = max(1, 1 + Edge Smooth * min(width, height)) pixels; diagonal neighbour taps sit at +/-d. Documented default 0.0224, range 0 or greater (NinoCut cap 0..4). |
| subpixel_smooth | bool | true | — | On: the stencil reach is fractional and diagonal samples use bilinear filtering for smooth animation. Off: the reach is rounded to whole pixels and samples use nearest filtering. |
| brightness | float | 1 | 0..10 (x) | Scales the coloured edge contribution before it is added to Background. Documented default 1, range 0 or greater (NinoCut cap 0..10). |
| rotate_colors | float | 0 | -360..360 (deg) | Rotates the Top/Right/Bottom/Left colour assignment around the edge-facing direction wheel. Positive angles rotate the palette clockwise in screen coordinates (Top colour moves toward right-facing edges); default 0, documented range any (capped -360..360). |
| background | color | [0,0,0] | — | Additive background colour of the result. Default rgb [0 0 0]. Non-edge areas show Background and edge colour is added on top. |
| top | color | [1,0.85,0.5] | — | Colour assigned to upward-facing edges (gradient pointing toward the top of the image). Documented default rgb [1 0.85 0.5]. |
| right | color | [0,0.1,0.5] | — | Colour assigned to right-facing edges (gradient pointing right). Documented default rgb [0 0.1 0.5]. |
| bottom | color | [0.3,0.3,0.3] | — | Colour assigned to downward-facing edges (gradient pointing toward the bottom of the image). Documented default rgb [0.3 0.3 0.3]. |
| left | color | [0.5,0,0] | — | Colour assigned to left-facing edges (gradient pointing left). Documented default rgb [0.5 0 0]. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity/transparency handling. Normal: unpremultiply stored RGB, detect or colour straight colour, output premultiplied by source alpha. All Opaque: ignore alpha, process stored RGB as opaque, output alpha 1. As Premult: process stored premultiplied RGB directly and clamp the premultiplied result to source alpha. |
| mask_use | enum | "Luma" | Luma, Alpha | How the optional mask input is reduced to monochrome (used only when Use Mask is on). Luma: Rec.709 luminance of mask RGB. Alpha: mask alpha only. Documented default Luma. |
| blur_mask | float | 0.05 | 0..4 (x short side) | Softens the optional mask input with a 5-tap cross Gaussian whose tap offset is Blur Mask * min(width, height) pixels. Documented default 0.05, range 0 or greater (NinoCut cap 0..4). No effect unless Use Mask is on. |
| invert_mask | bool | false | — | Inverts the blurred mask so the effect applies where the mask is black instead of white. Documented default off. No effect unless Use Mask is on. |
| use_mask | bool | false | — | NinoCut port switch for Sapphire Mask = None: off (default) ignores the optional mask input and processes the whole frame; on enables the optional matte (white = effect result, black = source clip). Missing optional inputs sample as black, so enable only together with --effect-input mask=<image>. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Optional Matte/Mask input (Sapphire Mask layer). White areas use the effect result, black areas use the Source clip. Read only when Use Mask is on; pass with --effect-input mask=<image>. When omitted while enabled it samples as black (source output unless Invert Mask is on). |

## Presets

| Preset | Description |
| --- | --- |
| `default_direction_colors` | Documented defaults: Edge Smooth 0.0224, Subpixel Smooth on, Brightness 1, Rotate Colors 0, black Background, sapphire Top/Right/Bottom/Left colours, Normal opacity, no mask. |
| `neon_direction_pop` | Brighter, slightly softer directional neon edges on black with the documented palette. |
| `rotated_palette_90` | Palette rotated 90 degrees clockwise (Top colour lands on right-facing edges) with a slightly thicker edge and extra brightness. |
| `pastel_over_charcoal` | Pastel custom direction colours over a charcoal Background ([0.12,0.12,0.12]) with soft 0.035 Edge Smooth and 1.2 Brightness. |
| `thin_crisp_edges` | Zero Edge Smooth with Subpixel Smooth off (reach stays at one pixel), 45 degree palette rotation and bright crisp colours. |
| `soft_warm_glow` | Wider 0.06 Edge Smooth, warm custom palette, darker amber Background and -30 degree rotation for soft warm directional outlines. |
| `masked_alpha_edges` | Directional edges gated by the optional mask Alpha (--effect-input mask=<image>); Use Mask on, Blur Mask 0.03, Edge Smooth 0.03, Brightness 1.5. Without a mask input the black matte leaves the source unchanged. |

## Caps, approximations and differences from Sapphire

- **Kernel is clean-room.** The four-tap diagonal luminance stencil, reach `d = 1 + Edge Smooth * min(W,H)`, gradient normalization `*2`, additive Background and cosine-weighted palette blending are original choices; the documentation does not publish Sapphire's kernel.
- **Direction convention.** Image coordinates are X right, Y down (same convention as the rest of this suite); Top means a gradient facing the top of the image. Rotate Colors positive direction is defined as clockwise screen-space rotation of the palette.
- **Smoothing.** One wide diagonal stencil rather than a multi-pass Gaussian: edges thicken roughly linearly with Edge Smooth. Subpixel Smooth off rounds the stencil reach to whole pixels and uses nearest taps.
- **Caps.** Documented "0 or greater" / "any" ranges are capped for manifest validation: Edge Smooth 0..4, Subpixel Smooth bool, Brightness 0..10, Rotate Colors -360..360 deg, Blur Mask 0..4, Mask Use Luma/Alpha, Invert Mask/Use Mask bool, Opacity Normal/All Opaque/As Premult.
- **Mask blur** is a 5-tap cross (not a separable Gaussian) with bilinear taps at `±sigma_m`; the mask is read only when Use Mask is on.
- **Not implemented:** Mocha tracking/mask suite, Load/Save Preset UI, OCIO colour management, motion blur and host on-screen widgets (shared Sapphire host controls).
- **Alpha/output:** RGBA8 premultiplied output, same dimensions, clamped 0..1. As Premult keeps RGB <= alpha; Normal scales by source alpha; All Opaque sets alpha 1.

## Performance and fuel

No loops, no intermediate pass buffers; bounded deterministic work per pixel. Per pixel: four source luminance taps = 12 channel reads, plus 4 alpha reads when Opacity = Normal for straight colour recovery; optional mask adds 5 alpha reads (Mask Use Alpha) or 15 channel reads (Luma), and none when Use Mask is off. Flat pixels skip the rotation trig and palette blend. Total is well below 1.8.0 fuel scaling `min(2,000,000,000, 200,000,000 + W*H*1024)` (for example 64x64 gets the 200M base, 1920x1080 gets 2B ≈ 964 fuel/pixel) for every preset, including the masked Luma preset.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgecolorize' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_edgecolorize' --out 'D:\fx\ninocut-fx-test\wave3\sapphire_edgecolorize\plugin.wasm' --no-package --json
```

Output is written outside the repository (for example `D:\fx\ninocut-fx-test\wave3\sapphire_edgecolorize\plugin.wasm`, with `--no-package`).

License MIT. Original NinoCut DSL v3 implementation; Sapphire and EdgeColorize are trademarks of Boris FX, used only to identify the documented effect.
