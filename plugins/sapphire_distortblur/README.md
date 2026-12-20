# DistortBlur

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_distortblur` (Sapphire 2027 **DistortBlur**, S_DistortBlur, Distort Effects). Clean-room remake from public documentation and paraphrased research notes only.

Blurs the Source in the direction of the **Lens** gradient and can add a non-blurred **Warp Amount** lens distortion. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** Internal formulas are undocumented. The directional 5-tap blur, gradient scaling, wrap mapping and matte handling below are exact for this plugin, not 1:1 with Sapphire.

## Pipeline and formulas

### Passes `dbl_lens` and `dbl_lens_blur`

- **Lens height:** Use Lens Input on => straight Rec.709 luminance of the optional `lens` input (missing = 0); off (default) => straight source luminance. Clamped 0..1.
- **Blur Lens:** `sigma = clamp(Blur Lens, 0, 50)` px; `sigma <= 0.0001` copies the height, else a 5-tap cross Gaussian (centre 1, four cardinal neighbours at `±sigma` weight `exp(-0.5)`, bilinear).

### Shader

1. **Crop early-out:** outside the crop rectangle outputs transparent black.
2. **Matte coverage:** optional 5-tap cross Gaussian at `Blur Matte` px, Luma or Alpha, optional Invert. Missing matte => 0.
3. **Early-outs:** masked-out (coverage < 0.00001) => untouched source. Both Blur Amount and Warp Amount zero => untouched source.
4. **Gradient:** `hx, hy` from four nearest taps of the blurred height pass; rotated by `Rotate Blur Dir` (degrees) and scaled by `Amount Rel` (clamped 0..4) into `(gx, gy)`.
5. **Vectors:** Warp `(wdx, wdy) = (gx, gy) * Warp Amount * 32` px; blur half-length `(bdx, bdy) = (gx, gy) * Blur Amount * 24` px. Blur Amount clamped 0..10, Warp Amount -10..10.
6. **Zero-radius early-out:** if `hypot(bdx,bdy) <= 0.0001`, a single source sample at `(x-wdx, y-wdy)` is taken.
7. **Blur kernel:** 5 taps at `(x - wdx + k*bdx, y - wdy + k*bdy)` for `k in {-1, -0.5, 0, 0.5, 1}`, equal weights 0.2. Subpixel on => fractional offsets with bilinear filtering; off => offsets rounded to whole pixels with nearest sampling.
8. **Wrap:** per-axis Wrap X/Y: No = black outside `[0,W-1] x [0,H-1]`; Tile = mod; Reflect = pixel-centre mirror. Mapped coordinates sample with clamp wrap 0.
9. **Opacity handling:** Normal = unpremultiply averaged sample alpha, output premultiplied; All Opaque = stored RGB, alpha 1; As Premult = stored RGB clamped to alpha.
10. **Matte blend:** `result = mix(untouched source, blurred/warped result, coverage)`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_amount | float | 1 | 0..10 (x) | Directional blur magnitude (half-length 24 px per unit slope). 0 disables blur. |
| warp_amount | float | 0 | -10..10 (x) | Additional non-blurred lens warp (32 px per unit slope); negative inverts. |
| blur_lens | float | 0.4 | 0..50 (px) | 5-tap cross Gaussian sigma on the lens height field. |
| rotate_blur_dir | float | 0 | -360..360 (deg) | Rotates blur and warp direction. |
| amount_rel | vec2 | [1,1] | clamped 0..4 each | Relative horizontal/vertical distortion. |
| wrap_x / wrap_y | enum | "Reflect" | No, Tile, Reflect | Border handling per axis. |
| subpixel | bool | true | — | Bilinear fractional taps (on) or rounded nearest taps (off). |
| blur_matte | float | 0 | 0..50 (px) | 5-tap cross Gaussian sigma on the optional matte. |
| invert_matte | bool | false | — | Flips matte coverage. |
| matte_use | enum | "Luma" | Luma, Alpha | Monochrome conversion for the matte. |
| opacity | enum | "Normal" | Normal, All Opaque, As Premult | Opacity/alpha handling. |
| crop_top / crop_bottom / crop_left / crop_right | float | 0 | 0..4096 (px) | Crop margins; outside outputs transparent black. |
| use_lens_input | bool | false | — | NinoCut switch for Lens = None: off = source luminance fallback, on = optional lens input. |
| use_matte | bool | false | — | NinoCut switch for Matte = None: off = whole frame, on = optional matte input. |

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| lens | map | no | Optional lens height image, used when Use Lens Input is on (straight Rec.709 luminance). |
| matte | matte | no | Optional matte used when Use Matte is on; white = blurred/warped result, black = source clip; missing matte leaves the source unchanged. |

## Presets

`default_distortblur` (documented defaults), `directional_smear`, `warp_plus_blur`, `glass_twist`, `subtle_warp` (warp-only), `crisp_no_subpixel`, `lens_map_blur` (needs lens input), `masked_blur` (needs matte input).

## Clean-room approximations, caps and fuel

- **Lens = None fallback:** source luminance is used as the default lens height field; use `use_lens_input` for an external map.
- **Blur kernel:** 5 evenly spaced taps along a straight line (box weights) instead of a continuous directional blur; the blur length is gradient magnitude times 24 px per unit slope at Blur Amount 1. No adaptive filtering.
- **Blur Lens / Blur Matte:** pixel sigma with 5-tap cross Gaussian, caps 50 px.
- **Opacity:** alpha of the averaged 5-tap sample sets output alpha in Normal/As Premult.
- **Performance/fuel:** 2 passes (1 raw read; 5 blur taps) + shader (4 gradient taps, 5 blurred taps × 4 channels, optional 5-tap matte). No dynamic loops; early-outs for crop, masked-out pixels, zero amounts and zero blur radius. Well within SDK 1.8.0 fuel `min(2B, 200M + W*H*1024)`.
- **Not implemented:** Mocha/tracking, preset UI, OCIO.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distortblur' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distortblur' --out 'D:\fx\ninocut-fx-test\wave18\sapphire_distortblur\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and DistortBlur are trademarks of Boris FX, used only to identify the documented effect.
