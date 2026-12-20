# ClampChroma

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_clampchroma` (catalog `fx-sapphire-clampchroma`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **ClampChroma** effect (Adjust category, plug-in identifier S_ClampChroma) built only from public documentation. No vendor code was copied; formulas that Boris FX does not publish are documented clean-room choices below.

## Documented Sapphire behavior

- Lowers the chrominance of the input clip when necessary so it stays at or below a specified maximum, helping to produce broadcast-safe colors. It can also scale chrominance, clamp luminance, or scale luminance.
- **Clamp Chroma** (default 0.5, 0..1): maximum chrominance; 1 is fully saturated, 0 is no color; values below are unaffected, values above are reduced to the limit.
- **Scale Chroma** (default 1, 0 or greater): scales chrominance of all pixels.
- **Clamp Luma** (default 1, 0..1): maximum luminance; brighter pixels are reduced to it; 1 has no effect.
- **Scale Luma** (default 1, 0 or greater): scales brightness of all pixels.
- Optional **Mask** input (Luma/Alpha, Blur Mask default 0.05, Invert Mask) with the standard Sapphire mask blend: white uses the effect result, black uses the source clip.
- Alpha is copied unchanged from the first input (ClampChroma is in Sapphire's alpha-copied-unchanged category).

## NinoCut clean-room math

Input is premultiplied RGBA8. The shader unpremultiplies RGB to straight `S` (0 when alpha <= 0.00001), applies the controls, blends with the source by the matte, and re-premultiplies by the unchanged source alpha `A`; output alpha is `A`.

1. **Luma/chroma split**: `Y = 0.2126*R + 0.7152*G + 0.0722*B` (Rec.709 luma). Chroma offset is `S - Y`.
2. **Scale Luma**: `Ys = Y * ScaleLuma`; **Scale Chroma**: `T = Ys + (S - Y) * ScaleChroma`. Chroma scaling preserves luma; luma scaling scales luma and chroma together.
3. **Clamp Chroma**: clean-room chrominance measure `C = max(T) - min(T)` (HSV-style chroma, matching "1 is fully saturated, 0 is no color"). When `C > ClampChroma` (and C > 0), chroma is scaled around the pixel luma: `T' = Ys + (T - Ys) * (ClampChroma / C)`. Luma is preserved; when Clamp Chroma is 0 the pixel becomes neutral gray at `Ys`.
4. **Clamp Luma**: `Yt = luma(T')`; when `Yt > ClampLuma`, all channels are scaled by `ClampLuma / Yt` so luma equals the limit while hue/saturation are preserved.
5. **Clamp** straight RGB to 0..1.
6. **Mask**: `M` = blurred matte (or 1 without mask); Invert Mask applies `M = 1 - M` after blur. Straight result = `mix(S, T', M)` (white = effect, black = source).
7. **Output**: `rgb = straight * A`, `a = A`.

### Neutral early-out

When Scale Luma = 1, Scale Chroma = 1, Clamp Chroma = 1 and Clamp Luma = 1, the shader copies the source pixel unchanged (exact identity; the mask blend would also be an identity). Mask passes do no sampling when Use Mask Input is off.

### Mask passes

The optional extra input is `mask` (role matte, not required). Because an omitted optional input samples as zero, the boolean `use_mask` (default off, matching Sapphire Mask: None) enables the mask path.

1. `mask_prep`: Luma = Rec.709 luminance of straight (unpremultiplied) mask RGB; Alpha = mask alpha.
2. `mask_blur_h` / `mask_blur_v`: when Blur Mask >= 0.0001, normalized 5-tap separable Gaussian at offsets `k * sigma` (`k = -2..2`, weights `exp(-0.5*k^2)`), sigma = Blur Mask in source pixels, bilinear clamped sampling; otherwise copy.
3. Invert Mask is applied in the shader after the blur.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| clamp_chroma | float | 0.5 | 0..1 | Maximum chrominance (1 saturated, 0 no color). |
| scale_chroma | float | 1 | 0..8 | Scales chrominance (docs 0 or greater, clean-room cap 8). |
| clamp_luma | float | 1 | 0..1 | Maximum Rec.709 luminance; 1 has no effect. |
| scale_luma | float | 1 | 0..8 | Scales luminance (docs 0 or greater, clean-room cap 8). |
| use_mask | bool | false | bool | NinoCut switch for the optional mask input. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte extraction from mask input. |
| blur_mask | float | 0.05 | 0..100 (px sigma) | Gaussian blur of the matte (clean-room 5-tap approximation). |
| invert_mask | bool | false | bool | Invert matte after blur. |

## Presets

| Preset | Description |
| --- | --- |
| broadcast_safe | Chroma cap 0.4, chroma 0.9x, luma clamp 0.95. |
| soft_desat | Chroma cap 0.25, chroma 0.8x. |
| vivid_limited | Chroma 1.45x capped at 0.85, luma 1.05x capped at 0.92. |
| luma_only | Clamp Chroma 0: removes all chroma, leaving Rec.709 luma. |
| dim_bright | Luma 0.85x capped at 0.6, chroma cap 0.6. |
| masked_alpha_limit | Chroma cap 0.3 / 0.9x gated by blurred mask alpha (supply `--effect-input mask=...`). |
| masked_luma_inverted | Monochrome where inverted blurred mask luma is white (supply `--effect-input mask=...`). |

`masked_alpha_limit` and `masked_luma_inverted` set `use_mask=true` and require `--effect-input mask=<image>`.

## Caps, approximations and omitted shared controls

- **Chroma measure**: Boris FX does not publish the internal luminance/chroma space. NinoCut uses Rec.709 luma and HSV-style chroma `max - min` so that 1 is fully saturated and 0 is neutral, matching the documented control semantics.
- **Scale Chroma / Scale Luma** documented range is "0 or greater"; NinoCut caps both at 8 for finite sliders.
- **Blur Mask** is capped at 100 px and implemented as a fixed 5-tap separable Gaussian approximation of sigma = Blur Mask pixels.
- **Clamp Luma** scales RGB uniformly when exceeded (preserves hue and saturation ratios as closely as possible after the chroma clamp).
- **Neutral bypass**: with Scale Luma = 1, Scale Chroma = 1, Clamp Chroma = 1 and Clamp Luma = 1, the pixel is copied unchanged.
- **Sapphire shared controls** not implemented: Load/Save Preset buttons, the 15 Mocha mask/tracking controls, host OCIO/color management, motion blur, pixel-aspect and GPU toggles. The NinoCut `mask` input plus `use_mask`/`mask_use`/`blur_mask`/`invert_mask` cover the documented effect-level matte behavior.
- `use_mask` is a NinoCut integration control, not a Sapphire parameter (Sapphire Mask defaults to None; DSL v3 cannot detect a missing optional input).
- All arithmetic is deterministic f32 per pixel; intermediate passes are rgba32f, final output RGBA8.

## Fuel and performance

- Without `use_mask`: the three mask passes perform no sampling (zeros) and the shader is pure arithmetic with no extra texture samples beyond the source pixel. Verified: default and non-mask presets pass at 64x64, 512x512 and 1024x1024; the default (Clamp Chroma 0.5) also passes at 1080x1080 (budget 1.395B) and exhausts the 2B cap at 1920x1920. The neutral setting (Clamp Chroma 1, Clamp Luma 1) passes at 1024x1024.
- With `use_mask`: mask extraction (4 reads Luma / 1 read Alpha) plus two 5-tap bilinear matte blur passes (single channel). Verified: all presets pass at 64x64. Blurred-matte presets exhaust the fuel budget at 512x512 (468M) and above; the non-blurred masked path (Blur Mask = 0) passes at 512x512, and the masked no-blur single-pass case was verified at 256x256. For large frames with an active matte, reduce frame size or avoid Blur Mask > 0.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_clampchroma' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_clampchroma' --out 'D:\fx\ninocut-fx-test\wave180\sapphire_clampchroma\plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/sapphire/ae/clampchroma/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/documentation/sapphire/ae/summary-index/

License MIT. Clean-room NinoCut DSL v3 implementation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
