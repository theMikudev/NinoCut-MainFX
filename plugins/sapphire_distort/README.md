# Distort

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_distort` (Sapphire 2027 **Distort**, S_Distort, Distort Effects). Clean-room remake from public documentation and paraphrased research notes only.

Warps the Source using the gradient of a **Lens** height field, producing an optical glass-like refraction. Output is premultiplied RGBA8, same dimensions.

> **Clean-room note.** Internal formulas are undocumented. The height-gradient warp, wrap mapping, 5-tap cross blurs and matte handling below are exact for this plugin, not 1:1 with Sapphire.

## Pipeline and formulas

Coordinates are `x` right, `y` down; `W`, `H` are frame dimensions.

### Passes `dst_lens` and `dst_lens_blur`

- **Lens height:** Use Lens Input on => straight Rec.709 luminance of the optional `lens` input at `(x,y)` (unpremultiplied; missing lens = 0). Off (default, Lens = None fallback) => straight Rec.709 luminance of the centre source pixel. Clamped 0..1.
- **Mask Lens:** when Use Matte is on, a matte input is available and Mask Lens is on, the lens height is multiplied by matte coverage sampled 1:1 at `(x,y)` (Luma or Alpha per Matte Use, no blur).
- **Blur Lens:** `sigma = clamp(Blur Lens, 0, 50)` px. `sigma <= 0.0001` copies the height. Otherwise a 5-tap cross Gaussian: centre weight 1, four cardinal neighbours at `±sigma` weight `exp(-0.5) ≈ 0.6065`, total 3.4260, sampled bilinear from the height pass.

### Shader

1. **Crop early-out:** pixels outside `[crop_left, W-1-crop_right] x [crop_top, H-1-crop_bottom]` output transparent black.
2. **Lens gradient:** `hx = 0.5*(H(x+1,y)-H(x-1,y))`, `hy = 0.5*(H(x,y+1)-H(x,y-1))` from four nearest taps of the blurred height pass.
3. **Rotate Warp Dir:** `a = radians(clamp(Rotate Warp Dir,-360,360))`; `rx = hx*cos(a) - hy*sin(a)`, `ry = hx*sin(a) + hy*cos(a)`.
4. **Displacement:** `relX = clamp(Amount Rel X,0,4)`, `relY = clamp(Amount Rel Y,0,4)`, `fine = Fine ? 0.01 : 1`, `dx = rx*relX*Amount*32*fine`, `dy = ry*relY*Amount*32*fine` (32 px per unit height slope; 0.32 px with Fine on). The source is sampled at `(x - dx, y - dy)` (a bright lens bump magnifies like a lens; negative Amount inverts the direction). Amount is clamped to `-10..10`.
5. **Identity early-out:** if `|dx|+|dy| <= 0.000001`, the centre source pixel is reused.
6. **Wrap and Filter:** per-axis Wrap X/Wrap Y — No = black when `(px,py)` leaves `[0,W-1] x [0,H-1]`; Tile = `mod(q, size)`; Reflect = pixel-centre mirror with period `2*(size-1)`. Filter on = bilinear, off = nearest.
7. **Opacity handling on the warped sample:** Normal = unpremultiply by sample alpha, write premultiplied by sample alpha; All Opaque = stored RGB, alpha 1; As Premult = stored RGB clamped to sample alpha.
8. **Matte (optional, Use Matte on + matte supplied):** coverage at the output pixel is Luma or Alpha; Blur Matte > 0 applies a 5-tap cross Gaussian (centre 1, four cardinal neighbours at `±Blur Matte` px weight `exp(-0.5)`, bilinear); Invert flips it. Missing matte => coverage 0.
   - **Post-effect (default):** `result = mix(untouched centre source, warped result, coverage)`. Coverage 0 early-outs to the untouched source.
   - **Pre-effect:** coverage is folded into the inputs instead: the warped sample (RGB and alpha) is multiplied by coverage sampled at its warped coordinate `(x-dx, y-dy)` (nearest Luma/Alpha); with Mask Lens on the lens height is also multiplied by coverage. No post blend (mask = 1).
9. **Show/host widgets, Mocha, OCIO** are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| apply_mask | enum | "Post-effect" | Post-effect, Pre-effect | Where the matte is applied: post blend at the output pixel or pre-effect multiplication of inputs. |
| mask_lens | bool | false | — | When Use Matte is on, also multiplies the lens height by matte coverage. |
| amount | float | 1 | -10..10 (x) | Lens distortion severity; negative inverts direction. |
| fine | bool | false | — | Reduces the warp amount by a factor of 100. |
| blur_lens | float | 0.4 | 0..50 (px) | 5-tap cross Gaussian sigma on the lens height field. |
| rotate_warp_dir | float | 0 | -360..360 (deg) | Rotates the displacement vector. |
| amount_rel | vec2 | [1,1] | clamped 0..4 each | Relative horizontal and vertical distortion. |
| wrap_x | enum | "Reflect" | No, Tile, Reflect | Horizontal border handling. |
| wrap_y | enum | "Reflect" | No, Tile, Reflect | Vertical border handling. |
| filter | bool | true | — | Bilinear (on) or nearest (off) warped source sampling. |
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
| lens | map | no | Optional lens height image, used when Use Lens Input is on. Straight Rec.709 luminance only. |
| matte | matte | no | Optional matte, used when Use Matte is on. Luma/Alpha, Blur Matte, Invert Matte. Missing matte leaves the source unchanged (Post) / multiplies inputs to black (Pre). |

## Presets

`default_distort` (documented defaults), `strong_glass`, `fine_expand`, `twisted_warp`, `aniso_warp`, `lens_map` (needs `--effect-input lens=<image>`), `tile_wrap`, `pre_effect_matte` (needs `--effect-input matte=<image>`).

## Clean-room approximations, caps and fuel

- **Lens = None fallback:** Sapphire's lens image is optional; here the default uses the source's own straight luminance as the lens height field so the effect works without an extra input. Enable Use Lens Input for an external lens map.
- **Blur Lens / Blur Matte** are interpreted as pixel sigma with a 5-tap cross Gaussian (cap 50 px), not Sapphire's internal scale.
- **Displacement scale** 32 px per unit height slope, **Fine** exactly 1/100, **Mask Lens** samples matte without blur, **Pre-effect** multiplies the warped sample by nearest matte coverage at the warped coordinate (no resampling of a pre-masked source buffer).
- **Caps:** Amount -10..10, Blur Lens 0..50, Rotate -360..360, Amount Rel 0..4, Blur Matte 0..50, Crop 0..4096. Wrap No/Tile/Reflect, Opacity Normal/All Opaque/As Premult.
- **Performance/fuel:** two named rgba32f passes (1 raw read; 5 blurred-height taps) plus shader (4 gradient taps, 1 warped source sample = 4 channel reads, optional 5-tap matte). No dynamic loops; well within SDK 1.8.0 fuel `min(2B, 200M + W*H*1024)`. Early-outs: crop outside, masked-out Post-effect, zero displacement.
- **Not implemented:** Mocha/tracking, preset UI, OCIO, adaptive resampling heuristics.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distort' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_distort' --out 'D:\fx\ninocut-fx-test\wave18\sapphire_distort\plugin.wasm' --no-package --json
```

License MIT. Clean-room NinoCut DSL v3 implementation; Sapphire and Distort are trademarks of Boris FX, used only to identify the documented effect.
