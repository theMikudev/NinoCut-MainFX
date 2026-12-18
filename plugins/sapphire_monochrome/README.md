# Monochrome

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_monochrome` — clean-room 1:1 remake inspired by **Boris FX Sapphire 2027 Monochrome** (Adjust submenu, `S_Monochrome`).

## Behavior
Monochrome generates a grayscale version of the source clip using adjustable red, green and blue channel weights, simulating a color filter placed in front of a black-and-white camera. For example, raising **Weight Red** (with Green/Blue lowered) darkens blue sky regions of the input. The weights are normalized so they sum to 1 before use, reducing overall brightness changes when they are adjusted.

For each pixel the effect computes straight (unpremultiplied, clamped 0..1) source RGB `(sr, sg, sb)` and:

1. **Weight normalization:** `wsum = wr + wg + wb`; `norm = 1 / wsum` when `|wsum| > 1e-6`, otherwise `norm = 0` (zero-sum falls back to black).
2. **Monochrome value:** `gray = (wr*sr + wg*sg + wb*sb) * norm`.
3. **Brightness:** `mono = clamp(gray * brightness, 0, 1)`.
4. **Mix With Source:** `res = mix(mono, source_color, mix_with_source)` per RGB channel (0 = full monochrome result, 1 = original color).
5. **Mask (optional):** when `use_mask` is on, the mask input is filtered by a separable 3-tap Gaussian with tap spacing 1.5 x `blur_mask` pixels and normalized weights 0.196842 / 0.606316 / 0.196842 (effective sigma about 0.94 x `blur_mask`; skipped when `blur_mask <= 0.05`). The mask scalar is either Rec.709 luma of the straight filtered mask RGB (`Luma`) or the filtered mask alpha (`Alpha`), optionally inverted (`invert_mask`), then clamped 0..1. Final color = `mix(source, res, mask)`: white mask areas use the effect result, black areas keep the source.
6. **Alpha:** the source alpha is preserved unchanged; output RGB is re-premultiplied by that alpha. Fully transparent pixels stay transparent black.

Defaults (0.3, 0.5, 0.2 weights; Brightness 1; Mix With Source 0; no mask) normalize to the classic Rec.601-style 30/50/20 luminance mix.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| weight_red | float | 0.3 | -1..1 | Relative contribution of the source's red channel. Set 1 with Green 0 and Blue 0 to simulate a red lens filter on black-and-white film (darkens blue sky). |
| weight_green | float | 0.5 | -1..1 | Relative contribution of the source's green channel. |
| weight_blue | float | 0.2 | -1..1 | Relative contribution of the source's blue channel. |
| brightness | float | 1 | 0..10 (x) | Scales the brightness of the monochrome result after weight normalization. Documented range is 0 or greater; NinoCut caps it at 10. |
| mix_with_source | float | 0 | 0..1 | Interpolates between the monochrome result (0) and the original source color (1). |
| use_mask | bool | false | bool | NinoCut adaptation: enables the optional mask input. Sapphire applies the Mask automatically when connected; NinoCut has no input-presence query, so enable this when passing --effect-input mask=PATH. |
| mask_use | enum | "Luma" | Luma, Alpha | How the Mask input is converted to a single mask value: Luma = Rec.709 luminance of the (unpremultiplied) filtered RGB channels; Alpha = only the alpha channel. |
| blur_mask | float | 0.05 | 0..100 (pixels (Gaussian sigma)) | Blurs the Mask input by this pixel radius before use (3-tap separable Gaussian at -1.5, 0, +1.5 sigma; effective sigma about 0.94 x blur_mask). Values <= 0.05 skip the blur. Has no effect unless use_mask is on and the mask input is provided. |
| invert_mask | bool | false | bool | Inverts the mask so the effect is applied to areas where the mask is black instead of white. Only active when use_mask is on. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| mask | matte | no | Optional mask image. White areas use the monochrome result, black areas keep the source. Enable `use_mask` when supplying it. |

## Presets
| Preset | Description |
| --- | --- |
| `classic` | Documented defaults: red 0.3, green 0.5, blue 0.2, brightness 1, no mix. |
| `red_filter` | Red lens filter: 100% red weight (darkens blue skies). |
| `green_filter` | Green lens filter: 100% green weight. |
| `blue_filter` | Blue lens filter: 100% blue weight. |
| `bright_clean` | Slightly brighter green-weighted monochrome (brightness 1.2). |
| `soft_mix` | Warm-weighted monochrome mixed 30% back toward the original color. |
| `masked_luma` | Enables the mask input in Luma mode with an 8 px Gaussian mask blur. |
| `inverted_alpha_mask` | Enables the mask input in Alpha mode, inverted, unblurred. |

## Clean-room notes, caps and approximations
- **Clean-room source:** only the public Sapphire Monochrome documentation page was consulted (inputs, parameter names/defaults/ranges and prose behavior). No vendor source code was copied. The documentation does not give an exact shader formula, so the closed-form steps above are NinoCut own clean-room choices.
- **Weight normalization edge case:** the docs state the weights are scaled to sum to 1 but not what happens when the sum is zero (for example wr=1, wg=1, wb=-2 or all zero). NinoCut falls back to black (gray = 0) in that case.
- **Clamping:** negative weights or Brightness > 1 can push values outside 0..1; NinoCut clamps the monochrome value to 0..1 (RGBA8 output clamps anyway) before mixing and masking, and clamps the final straight RGB to 0..1.
- **Mask activation:** Sapphire applies its Mask input automatically whenever a clip is connected. The NinoCut DSL has no input-presence query, so the optional `mask` input is gated by the boolean `use_mask` parameter (default off). When `use_mask` is on, supply `--effect-input mask=PATH`.
- **Blur Mask units, kernel and cap:** Sapphire lists Default 0.05, range 0 or greater, without units. NinoCut treats it as a Gaussian sigma in pixels, capped at 0..100 px, and approximates it with a closed-form separable 3-tap Gaussian: taps at -1.5, 0, +1.5 sigma with normalized weights 0.196842, 0.606316, 0.196842 (variance 0.8858 sigma^2, so the effective sigma is about 0.94 x blur_mask and the kernel carries about 87% of the Gaussian mass). Values <= 0.05 skip the blur. Edge pixels use clamp sampling. This keeps the mask prefilter at 12 bilinear + 6 nearest taps per pixel in Luma mode and 4 bilinear + 2 nearest in Alpha mode.
- **Mask Use and Invert Mask** apply to the Mask input; they are inactive unless `use_mask` is enabled. Luma mode uses straight (unpremultiplied) filtered mask RGB luminance so transparent mask pixels do not darken a soft matte.
- **Mocha parameters omitted:** Mocha Project, Blur Mocha, Mocha Opacity, Invert Mocha, Resize Mocha, Resize Rel X/Y, Shift Mocha, Dilate Mocha, Dilation Quality, Bypass Mocha, Show Mocha Only and Combine Masks belong to the host Mocha mask integration (tracked spline masks shared across the Sapphire suite). NinoCut has no Mocha tracker/mask host integration, so these are not exposed; the plain `mask` input covers masked application.
- **Brightness cap:** documented range is "0 or greater"; NinoCut caps it at 10 because RGBA8 output saturates at 1.0 anyway.
- **Performance:** without `use_mask` both mask passes skip all sampling and the final shader is closed-form (3 passes total, no loops). With `use_mask` on, the copy path uses 4 nearest samples per pass; with blur enabled the Luma path uses 6 bilinear + 3 nearest samples per pass (Alpha path 2 bilinear + 1 nearest), well within the 8-pass limit and the 200M-fuel budget at the tested 64x64 resolution.
