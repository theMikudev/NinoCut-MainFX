# Compound Blur

NinoCut MainFX effect `com.themikudev.mainfx.universe_compound_blur` - a clean-room remake of Maxon/Red Giant **Universe - Compound Blur** (catalog `fx-rg-universe-compound-blur`, category Blurs and Glows), implemented only from public documentation notes in `research/parts/redgiant_u01.md` / `research/docs/maxon/Blurs-and-Glows-compound-blur.md`. No third-party source code, binaries or presets were used.

## Behavior

Blurs the image according to the luminance of another layer. The guiding layer is passed as the optional `map` input `blur_map` (`--effect-input blur_map=map.png`). When the input is missing, the effect falls back to the source's own premultiplied luminance, so it still works standalone (e.g. blurring bright areas more than dark ones).

1. **`cb_prep` (rgba32f)** - Copies premultiplied source RGBA. With `apply_linear` the straight RGB is converted from Rec.709 video gamma to linear (0.081 / 4.5 toe, 2.2222222 power) and re-premultiplied; output stays linear.
2. **`cb_blur_h` / `cb_blur_v` (rgba32f)** - Separable 5-tap Gaussian. Per pixel the driver `d` is the guiding layer's Rec.709 luminance (map stretched to frame size, bilinear; source premultiplied luminance when no map). Quality shapes the gradient `1 - (1 - d)^(1 + 0.15*(quality-1))`, blur step `step = MaximumBlurSize * shaped * 0.25` px, and taps are taken at `k * step`, `k = -2..2`, weights `0.06, 0.24, 0.40, 0.24, 0.06`. Step < 0.01 px copies the pixel (early-out).
3. **`shader`** - Selects the blurred channels with `blur_channels`:
   - **RGB** replaces R,G,B; **Red/Green/Blue** replace one color channel; **Alpha** replaces alpha only.
   - **HSL / Hue / Saturation / Lightness** convert original and blurred straight RGB to HSL; HSL takes all three components from the blur, Hue/Saturation/Lightness take only that component. Conversions are standard HSL formulas; un-premultiplied straight values are used.
   - **Mask Controls** sample `mask_channel` (Luma/Red/Green/Blue/Alpha) from the guiding layer at normalized coordinates `((u - pos) / scale) + 0.5`, `mask_position` default [0.5, 0.5], `mask_scale` 0..800% (100 = 1:1). `soften_mask` > 0 adds a 5-tap cross (center 0.36, axial 0.16) at +/- soften px (converted to map pixels); 0 is a single sample. `invert_mask` flips the matte. `show_mask` outputs the opaque grayscale matte.
   - **Blend Mode / Opacity**: straight RGB/alpha are blended with original -> blurred (Normal, Add, Screen, Multiply, Overlay, Soft Light, Lighten, Darken), mixed by `opacity/100 * mask`, then multiplied by the output alpha and clamped. Output is premultiplied RGBA8 at source dimensions.

### Clean-room approximations and limitations

- Docs list the controls (Blur Layer, Maximum Blur Size examples 15/50/500, Blur Channel(s), Mask Controls, Quality examples 2 and 10, Apply Linear, Blend Mode, Opacity) but publish no formulas, kernel, default values, blend-mode list or mask-channel default. The 5-tap separable Gaussian kernel, step formula, Quality shaping function, HSL implementation, blend-mode list/formulas, all defaults and the fallback-to-source-luminance behavior are original clean-room choices.
- The documented "four additional presets in the Blur Channel(s) menu" are not named in the docs; the six shipped presets are clean-room.
- Quality does not resample more taps; it raises mid-tone blur via the driver curve (cheap and fuel-safe).
- Apply Linear leaves the output in linear light (same convention as the sibling `universe_blur`).
- The blur map is stretched to fit the frame when sampled for the driver; Mask Controls sample it by normalized coordinates and clamp at the edges.
- Mask softening is a 5-tap cross rather than a true Gaussian mask blur.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| blur_channels | enum | RGB | RGB, Red, Green, Blue, Alpha, HSL, Hue, Saturation, Lightness | Modify the Effect |
| maximum_blur_size | float | 50 | 0..500 px | Modify the Effect |
| quality | int | 2 | 1..10 | Modify the Effect |
| apply_linear | bool | false | bool | Modify the Effect |
| soften_mask | float | 0 | 0..100 px | Mask Controls |
| mask_channel | enum | Luma | Luma, Red, Green, Blue, Alpha | Mask Controls |
| show_mask | bool | false | bool | Mask Controls |
| invert_mask | bool | false | bool | Mask Controls |
| mask_scale | float | 100 | 0..800 % | Mask Controls |
| mask_position | vec2 | [0.5, 0.5] | normalized | Mask Controls |
| blend_mode | enum | Normal | Normal, Add, Screen, Multiply, Overlay, Soft Light, Lighten, Darken | Modify the Effect |
| opacity | float | 100 | 0..100 % | Modify the Effect |

## Inputs and output

- Implicit `source` RGBA8 premultiplied.
- Optional `blur_map` input (role `map`, not required): guiding blur/luminance layer; falls back to source luminance.
- Output: `rgba8`, same dimensions as the source.

## Presets

`lightness` (Lightness channel, size 50, quality 4), `soft_15` (size 15), `medium_50` (size 50, quality 4), `strong_500` (size 500, quality 6), `hue_linear` (Hue channel, linear light), `masked_center` (central soft mask, 90% opacity).

## Fuel and performance

Per pixel: `cb_prep` 1 copy, each blur pass 1 bilinear map sample + 5 bilinear taps x 4 channels when active (early-out copy when step < 0.01 px), shader 1 blur-pass read + 1-5 mask samples (only when soften_mask > 0; show_mask still computes the matte). Kernel is 5 taps per axis; worst case at Maximum Blur Size 500 all taps are sampled bilinearly from pass buffers. No loops beyond the 5 taps.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_compound_blur' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\universe_compound_blur' --out 'D:\fx\ninocut-fx-test\wave8\universe_compound_blur\plugin.wasm' --no-package --json
```

License MIT.
