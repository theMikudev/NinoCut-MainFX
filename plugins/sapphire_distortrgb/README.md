# DistortRGB

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_distortrgb` (Sapphire 2027 **DistortRGB**, S_DistortRGB, Distort Effects). Clean-room remake from public documentation and paraphrased research notes only.

Warps the red, green and blue Source channels by different amounts using the gradient of the **Lens** height field. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** Internal formulas are undocumented. The per-channel sampling, wrap and matte handling below are exact for this plugin, not 1:1 with Sapphire.

## Pipeline and formulas

### Passes `dr_lens` and `dr_lens_blur`

- **Lens height:** Use Lens Input on => straight Rec.709 luminance of optional `lens` (missing = 0); off (default) => straight source luminance. Clamped 0..1.
- **Blur Lens:** pixel sigma clamped 0..50; `<= 0.0001` copies height, else 5-tap cross Gaussian (centre 1, four cardinal neighbours at `±sigma` weight `exp(-0.5)`, bilinear).

### Shader

1. **Crop early-out:** outside crop rectangle => transparent black.
2. **Matte coverage:** optional 5-tap cross Gaussian at `Blur Matte` px, Luma/Alpha, invert; missing matte => 0. Coverage < 0.00001 early-outs to untouched source.
3. **Warp vector:** gradient from four nearest blurred-height taps; rotated by `Rotate Warp Dir`; scaled by `Amount Rel` (clamp 0..4) and `Amount` (clamp -10..10); `(dx0, dy0) = (rx*relX, ry*relY) * Amount * 32` px.
4. **Channel warps:** `wr, wg, wb = clamp(Warp Red/Green/Blue, -4, 4)` (defaults 0.5, 0.75, 1).
5. **Single-sample early-out:** if `|dx0|+|dy0| <= 1e-6` or all three warps equal within 0.0001, one full source sample at `(x - dx0*wg, y - dy0*wg)`.
6. **Per-channel taps:** red output = source R at `(x - dx0*wr, y - dy0*wr)` plus alpha `ar`; green = source G at warp `wg` plus alpha `ag`; blue = source B at warp `wb` plus alpha `ab`. Negative warps invert that channel's displacement.
7. **Wrap and Filter:** per-axis Wrap X/Y (No black outside `[0,W-1]x[0,H-1]`, Tile mod, Reflect pixel-centre mirror); Filter on = bilinear, off = nearest.
8. **Opacity handling:** output alpha follows the green (middle-warp) tap `ag` (or 1 for All Opaque). Normal = each channel unpremultiplied by its own tap alpha (0 when alpha = 0), premultiplied by output alpha; All Opaque = stored R/G/B taps directly; As Premult = stored taps clamped to output alpha.
9. **Matte blend:** `result = mix(untouched source, RGB-warped result, coverage)`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 1 | -10..10 (x) | Scales all channels' lens distortion; negative inverts direction. |
| blur_lens | float | 0.4 | 0..50 (px) | 5-tap cross Gaussian sigma on the lens height field. |
| rotate_warp_dir | float | 0 | -360..360 (deg) | Rotates the warp direction. |
| warp_red | float | 0.5 | -4..4 (x) | Red channel distortion multiplier. |
| warp_green | float | 0.75 | -4..4 (x) | Green channel distortion multiplier (also output alpha coordinate). |
| warp_blue | float | 1 | -4..4 (x) | Blue channel distortion multiplier. |
| amount_rel | vec2 | [1,1] | clamped 0..4 each | Relative horizontal/vertical distortion. |
| wrap_x / wrap_y | enum | "Reflect" | No, Tile, Reflect | Border handling per axis. |
| filter | bool | true | — | Bilinear (on) or nearest (off) sampling. |
| blur_matte | float | 0 | 0..50 (px) | 5-tap cross Gaussian sigma on the matte. |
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
| matte | matte | no | Optional matte used when Use Matte is on; missing matte leaves the source unchanged. |

## Presets

`default_rgb` (documented defaults), `strong_fringe`, `inverted_green`, `wide_rgb`, `fine_zoom`, `lens_map_rgb` (needs lens input), `tile_wrap_fringe`, `masked_rgb` (needs matte input).

## Clean-room approximations, caps and fuel

- **Channel taps:** each channel reads only its own source channel at its own warp (6 channel reads worst case: R+alpha, G+alpha, B+alpha), alpha comes from the green tap; Normal mode unpremultiplies each channel by its own tap alpha.
- **Lens = None fallback:** source luminance is used as the default lens height field; enable Use Lens Input for an external map.
- **Blur Lens / Blur Matte:** pixel sigma, 5-tap cross Gaussian, caps 50 px.
- **Caps:** Amount -10..10, Warp Red/Green/Blue -4..4, Rotate -360..360, Amount Rel 0..4, Crop 0..4096.
- **Performance/fuel:** 2 passes (1 + 5 taps) + shader: 4 gradient taps, 6 channel reads for the 3 channel taps (4 reads in single-sample early-out), optional 5-tap matte. No dynamic loops; early-outs for crop, masked-out pixels, zero displacement and equal warps. Well within SDK 1.8.0 fuel `min(2B, 200M + W*H*1024)`.
- **Not implemented:** Mocha/tracking, preset UI, OCIO.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distortrgb' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distortrgb' --out 'D:\fx\ninocut-fx-test\wave18\sapphire_distortrgb\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and DistortRGB are trademarks of Boris FX, used only to identify the documented effect.
