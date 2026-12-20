# DistortChroma

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_distortchroma` (Sapphire 2027 **DistortChroma**, S_DistortChroma, Distort Effects). Clean-room remake from public documentation and paraphrased research notes only.

Warps the Source's chrominance through the gradient of the **Lens** height field like a view through an arbitrary prism, with spectral **Steps** between **Warp Red** and **Warp Blue** weighted by **Color1/2/3**. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** Internal formulas are undocumented. The spectral triangular weighting, normalization, wrap and matte handling below are exact for this plugin, not 1:1 with Sapphire.

## Pipeline and formulas

### Passes `dc_lens` and `dc_lens_blur`

- **Lens height:** Use Lens Input on => straight Rec.709 luminance of optional `lens` (missing = 0); off (default) => straight source luminance. Clamped 0..1.
- **Blur Lens:** pixel sigma clamped 0..50; `<= 0.0001` copies height, else 5-tap cross Gaussian (centre 1, four cardinal neighbours at `±sigma` weight `exp(-0.5)`, bilinear).

### Shader

1. **Crop early-out:** outside crop rectangle => transparent black.
2. **Matte coverage:** optional 5-tap cross Gaussian at `Blur Matte` px, Luma/Alpha, invert; missing matte => 0. Coverage < 0.00001 early-outs to untouched source.
3. **Warp vector:** gradient `hx, hy` from four nearest blurred-height taps; rotated by `Rotate Warp Dir`; scaled by `Amount Rel` (clamp 0..4) and `Amount` (clamp -10..10); `(dx0, dy0) = (rx*relX, ry*relY) * Amount * 32` px.
4. **Warps:** `wr = clamp(Warp Red,-4,4)`, `wb = clamp(Warp Blue,-4,4)`.
5. **Single-sample early-out:** if `|dx0|+|dy0| <= 1e-6` or `|wb-wr| <= 0.0001`, one sample at `(x - dx0*wr, y - dy0*wr)`.
6. **Spectral loop:** `N = clamp(round(Steps), 3, 12)` (manifest 3..100; 13..100 behave as 12 for fuel), `last = N-1`. For `i = 0..N-1`: `t = i/last`, warp factor `wf = mix(wr, wb, t)`, sample coordinate `(x - dx0*wf, y - dy0*wf)` (negative warps invert that end); trapezoid weight `tw = 0.5` at both ends, else 1.
7. **Spectral weights:** triangular basis `bR = max(1-2t,0)`, `bM = max(1-|2t-1|,0)`, `bB = max(2t-1,0)`. With **White Balance** on, each channel's Color1+Color2+Color3 is normalized to sum to 1. Per output channel c (R/G/B): `Wc(i) = (bR*Color1_c + bM*Color2_c + bB*Color3_c) * tw`; `out_c = sum(Wc(i)*sample_c(i)) / sum(Wc(i))` (0 when the weight sum is <= 1e-6). Alpha is the plain trapezoid average of sampled alpha.
   - Defaults Color1=red, Color2=green, Color3=blue => red output comes from the Warp Red end, green from the middle, blue from the Warp Blue end. With equal warps every sample is identical, so out = sample.
8. **Wrap and Filter:** per-axis Wrap X/Y (No black outside `[0,W-1]x[0,H-1]`, Tile mod, Reflect pixel-centre mirror); Filter on = bilinear, off = nearest.
9. **Opacity handling:** Normal = unpremultiply by averaged alpha, output premultiplied; All Opaque = stored RGB, alpha 1; As Premult = stored RGB clamped to alpha.
10. **Matte blend:** `result = mix(untouched source, spectral result, coverage)`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 1 | -10..10 (x) | Lens distortion severity; negative inverts direction. |
| blur_lens | float | 0.4 | 0..50 (px) | 5-tap cross Gaussian sigma on the lens height field. |
| rotate_warp_dir | float | 0 | -360..360 (deg) | Rotates the warp direction. |
| warp_red | float | 0.5 | -4..4 (x) | Distortion multiplier at the red end of the spectrum. |
| warp_blue | float | 1 | -4..4 (x) | Distortion multiplier at the blue end of the spectrum. |
| steps | int | 8 | 3..100 (effective 3..12) | Number of spectral color samples. |
| color1 | color | [1,0,0] | — | Color at the red end of the spectrum. |
| color2 | color | [0,1,0] | — | Color in the middle of the spectrum. |
| color3 | color | [0,0,1] | — | Color at the blue end of the spectrum. |
| white_balance | bool | false | — | Normalizes each channel's three colors to sum to 1. |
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

`default_prism` (documented defaults), `rgb_split`, `inverted_red`, `warm_cool_balance`, `rainbow_prism`, `fine_chroma`, `lens_map_prism` (needs lens input), `masked_prism` (needs matte input).

## Clean-room approximations, caps and fuel

- **Chroma interpretation:** instead of a physical prism/wavelength model, each spectral sample is a full displaced source tap weighted per output channel by triangular basis functions through Color1/Color2/Color3, normalized per channel so flat lens regions reproduce the source unchanged. White Balance divides each channel's three colors by their sum.
- **Steps cap:** manifest 3..100; effective samples clamped 3..12 for the SDK 1.8.0 per-pixel fuel budget (13..100 render like 12).
- **Lens = None fallback:** source luminance is used as the default lens height field; enable Use Lens Input for an external map.
- **Caps:** Amount -10..10, Warp Red/Blue -4..4, Blur Lens 0..50 px, Rotate -360..360, Amount Rel 0..4, Blur Matte 0..50 px, Crop 0..4096.
- **Performance/fuel:** 2 passes (1 + 5 taps) + shader: 4 gradient taps, 5-tap matte if used, single sample (4 channel reads) on early-out or up to 12 spectral samples × 4 channel reads. Bounded loop of 12 and early-outs keep worst case well inside SDK 1.8.0 fuel `min(2B, 200M + W*H*1024)`.
- **Not implemented:** Mocha/tracking, preset UI, OCIO.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distortchroma' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distortchroma' --out 'D:\fx\ninocut-fx-test\wave18\sapphire_distortchroma\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and DistortChroma are trademarks of Boris FX, used only to identify the documented effect.
