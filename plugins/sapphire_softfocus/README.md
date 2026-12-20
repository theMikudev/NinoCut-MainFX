# SoftFocus

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_softfocus` (clean-room remake of Boris FX Sapphire 2027 **SoftFocus**, `S_SoftFocus`, category Blur+Sharpen). Output is `rgba8`, same dimensions. The current layer is the source; an optional **`mask`** input limits the blur.

SoftFocus combines a blurred copy of the source with the original for a soft-focus / bloom look. Increase `soft_width` for a wider halo, `mix_with_blurred` for more blur, and `mix_with_source` to bring the sharp original back.

## Clean-room blur math

- **Kernel**: fixed 9-tap Gaussian-ring. Center tap weight 0.25; 4 axial taps at (±rx, 0) and (0, ±ry) weight 0.125 each; 4 diagonal taps at (±0.7071·rx, ±0.7071·ry) weight 0.0625 each (weights sum to 1). All taps use nearest-neighbor sampling clamped to the frame edge.
- **Radii**: `R = clamp(Soft Width, 0, 2) * 0.5 * min(width, height)`; `rx = R * Width Rel X`, `ry = R * Width Rel Y` (clamped 0..8). With Soft Width 0 all nine taps land on the current pixel.
- **Mix**: `b = 0.5 + 0.5*Mix With Blurred`; result = `mix(source, blurred, b)`, then `result = mix(result, source, Mix With Source)`. Defaults (Mix With Blurred 0, Mix With Source 0) give a 50/50 blend with the 9-tap blur.
- **Mask weighting**: when `mask` is connected, each tap is weighted by `tap_weight * mask_value` (after Mask Use Luma/Alpha and Invert Mask) and the blurred color is normalized by the sum of weights, so pixels outside the mask do not contribute to blurred pixels inside it. The final result is then mixed with the unblurred source by the mask value at the pixel.
- **Result grade**: `c = clamp(c * Brightness, 0, 4)`, then `c = clamp(c + Offset Darks * max(1 - c, 0), 0, 1)`.
- **Opacity**: All Opaque ignores alpha (source taps are un-premultiplied, output alpha 1). Normal convolves un-premultiplied straight colors and outputs premultiplied RGB = result × source alpha with the source alpha. As Premult convolves stored premultiplied RGB and alpha directly and keeps RGB ≤ alpha.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| soft_width | float | 0.224 | 0..2 (x short side) | Soft focus blur width (kernel radius = Soft Width·0.5·min(w,h)). |
| width_rel | vec2 | [1, 1] | 0..8 per axis | Relative horizontal / vertical blur widths (elliptical blur). |
| mix_with_blurred | float | 0 | 0..1 | Blur weight = 0.5 + 0.5·value (0 = 50/50, 1 = blurred only). |
| mix_with_source | float | 0 | 0..1 | Mixes the original source back into the result. |
| brightness | float | 1 | 0..4 | Scales result brightness. |
| offset_darks | float | 0 | -8..2 | Adds gray to darker regions (negative increases contrast). |
| subpixel | bool | true | bool | Parity only; taps are always nearest. |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Alpha/opacity model. |
| mask_use | enum | Luma | Luma, Alpha | Channel used for the optional mask. |
| invert_mask | bool | false | bool | Inverts the mask. |
| blur_mask | float | 0.05 | 0..4 | Parity only; mask is unsmoothed. |
| show_soft_width | bool | true | bool | UI widget toggle, parity only. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Bright areas are blurred; taps outside the mask are excluded; unblurred source outside the mask. |

## Presets

| Preset | Description |
| --- | --- |
| default_soft_focus | Soft Width 0.224, 50/50 blend. |
| subtle_soften | Small radius with Mix With Source 0.5. |
| dreamy_glow | Wide blur, lifted darks, brighter. |
| portrait_bloom | Medium bloom with light source mix-back. |
| anamorphic_soft | Horizontally stretched elliptical soft focus. |
| vertical_soft | Vertical streak-style soft focus. |
| strong_blur | Large blurred-only soft focus. |
| contrast_darks | Negative Offset Darks contrast look. |

## Clean-room approximations and fuel

- The documented Gaussian blur is approximated by a fixed 9-tap ring kernel with nearest sampling (no subpixel bilinear filtering and no true Gaussian integration). Wide Soft Width values therefore show the 8 ring taps as discrete ghost samples rather than a perfectly smooth Gaussian.
- Blur Mask is stored for parity only; the mask is sampled unsmoothed at the 9 tap positions (masked mode reads 9 extra nearest mask taps).
- Subpixel and Show Soft Width are stored for parity only.
- Fuel: single pass, 9 source taps (45 channel reads) plus 9 mask taps only when the mask input is connected; constant work per pixel, deterministic. No loops beyond the fixed 9-iteration tap loop.
