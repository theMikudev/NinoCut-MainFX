# Blur

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_blur` (catalog `fx-sapphire-blur`). Clean-room 1:1 remake of the Boris FX Sapphire 2027 "Blur" effect (`S_Blur`, category Blur+Sharpen) built only from public documentation (official Blur page and Sapphire general user info); no vendor source code was copied. Output is `rgba8`, same dimensions, premultiplied RGBA; alpha is processed as another channel.

## Documented Sapphire behavior

- Blurs the source clip by an arbitrary amount using a gaussian, triangle, or box filter; rendering stays fast even for large widths. **Blur Amount** scales the width of the blur; **Blur Rel** X/Y make the blur more horizontal or vertical (X = 0 gives a vertical-only blur, Y = 0 a horizontal-only blur).
- Optional **Matte** input: the blur is only performed in the bright areas of the matte. Pixels outside the matte are not blurred and do not contribute to the resulting blurred pixels within it. **Invert Matte** inverts the matte; **Matte Use** picks Luma (luminance of the RGB channels) or Alpha.
- **Mode**: Blur Color blurs all channels of the source; Blur Mono makes the source monochrome and blurs the resulting single channel.
- **Brightness** scales result brightness; **Scale Opacity** scales result alpha; **Offset Darks** adds a gray value to darker regions (negative increases contrast); **Mix With Source** interpolates between blurred result (0) and original source (1) (0.1 gives a misty look).
- **Filter**: Box (rectangular), Triangle (pyramid), Gauss (smoothest). **Subpixel** enables blurring by subpixel amounts for smoother animation of Blur Amount / Blur Rel.
- **Soft Borders**: on adds transparent borders to the input before processing (soft edges beyond the frame); off keeps the effect inside the frame and retains an edge at the borders.
- **Opacity**: All Opaque (ignore input alpha, output alpha 1), Normal (process opacity normally), As Premult (treat input as already premultiplied; result stays premultiplied).
- Shared Sapphire framework controls (Load/Save Preset, Mocha mask/tracking suite) and the AE-only on-screen widget toggle "Show Blur Amount" are host UI features and are not exposed as parameters.

## NinoCut clean-room math (docs give controls/defaults, not formulas)

### 1. Blur width and bounded separable kernels

- `amt = clamp(blur_amount, 0, 4)`, `relx = clamp(blur_rel.x, 0, 4)`, `rely = clamp(blur_rel.y, 0, 4)`.
- Kernel half-widths: `Rx = 0.5 * min(amt * relx, 4) * width`, `Ry = 0.5 * min(amt * rely, 4) * height`. Blur Amount is interpreted as the blur width as a fraction of the frame dimension (horizontal uses width, vertical uses height); the documented default is 0.4.
- Each axis uses a bounded separable kernel with `k = -K..K` taps: `K = 4` (9 taps) for normal renders and `K = 3` (7 taps) when Use Matte is on, because the matte adds sampling work in both horizontal passes and the tap count steps down to stay inside the 200M fuel budget at 64x64. Tap offsets are `off_k = u_k * R` with `u_k = k / K` (taps span -R..+R at spacing R/K). With **Subpixel** on, offsets stay fractional and samples use bilinear filtering; with **Subpixel** off, each offset is rounded to the nearest whole pixel (bilinear at integer coordinates equals nearest sampling), so blur widths snap to pixel steps.
  - **Box**: weights `0.5` at `k = +/-K` and `1` at all interior taps (trapezoid quadrature of a box of full width 2R; norm `2K` = 8 for K=4, 6 for K=3; variance 0.344 R^2 (K=4) / 0.352 R^2 (K=3) vs ideal R^2/3).
  - **Triangle**: weights `max(1 - |u_k|, 0)` (pyramid peaking at the centre and reaching zero at +/-R; norm `K` = 4 for K=4, 3 for K=3; 7 non-zero taps at K=4, 5 at K=3; variance 0.156 R^2 (K=4) / 0.148 R^2 (K=3) vs ideal R^2/6).
  - **Gauss**: weights `exp(-4.5 u_k^2) = exp(-0.5 (3 u_k)^2)` (a Gaussian with sigma = R/3 = (full width)/6 sampled from -3 sigma to +3 sigma; norm 3.3403211492 for K=4, 2.5059498790 for K=3; effective variance 0.110 R^2 vs ideal R^2/9).
- A zero blur width, or any horizontal/vertical factor of 0 along an axis, makes that axis an identity copy (all taps land at offset 0 with weights summing to 1).

### 2. Separable passes, matte normalisation and soft borders

Four `rgba32f` passes plus the final shader (5 of the allowed 8 passes):

1. `blur_h`: horizontal convolution of the working RGBA channels W. Each tap gets matte weight `mu(q)` (1 when Use Matte is off; otherwise the sampled matte value, optionally inverted) and is skipped when Soft Borders is on and the tap lies outside `[0, width-1]`. Accumulates `sum_k w_k mu W_c`.
2. `matte_h`: R = `Hm = sum_k w_k mu`, G = `Cx = sum_k w_k [in-frame]`.
3. `blur_v`: vertical convolution of the `blur_h` channels (out-of-frame taps skipped when Soft Borders is on).
4. `matte_v`: R = `D = sum_i w_i Hm` (2D matte weight), G = `C = Cx * Cy` (2D in-frame coverage).
5. `shader`: normalised blurred working value `B_c = (sum w mu W_c) / max(D, 1e-6)` (0 when D <= 1e-6), coverage `C` from matte_v, then the post controls.

- Without Use Matte and Soft Borders off, mu = 1 and D = C = 1, so the result is a plain normalised separable convolution with the kernel above.
- With Soft Borders on, out-of-frame samples have mu = 0 and are skipped: they contribute neither colour nor weight, D counts only contributing in-frame pixels, and the coverage C < 1 near the frame border is what fades the output (alpha, or premultiplied RGB).
- Matte sampling: `Luma = clamp(0.2126 R + 0.7152 G + 0.0722 B, 0, 1)` of the stored (premultiplied) matte RGB; `Alpha = clamp(A, 0, 1)`; Invert Matte uses `1 - m`. Samples are bilinear at layer pixel coordinates with clamped edges.
- The matte is applied inside the blur, not after it: out-of-matte pixels never enter the blur accumulation of in-matte pixels. At the output pixel the processed result is blended with the source by the centre matte weight `mu0`: `out = mix(source, processed, mu0)` (mu0 = 1 without Use Matte).
- **Use Matte** (bool, default off) is the NinoCut switch for the optional `matte` input: a missing NinoCut input samples as 0, so with Use Matte off the matte input is ignored and the whole frame counts as white.

### 3. Mode and Opacity working space

- **Normal**: working channels are straight RGBA (`W_rgb = P_rgb / A`, 0 when A <= 1e-5; `W_a = A`). After blurring and post controls the straight RGB is re-premultiplied by the final processed alpha.
- **All Opaque**: input alpha is ignored; working alpha is 1 (blurred alpha = 1) and output alpha is 1 scaled by Scale Opacity (1 at default). With Soft Borders on, RGB fades at the frame border by C while alpha stays 1.
- **As Premult**: working channels are the stored premultiplied RGB and A; blur, brightness, offset darks and alpha stay premultiplied (no unpremultiply / re-premultiply).
- **Blur Mono**: before blurring, RGB is replaced by Rec.709 luma `0.2126 R + 0.7152 G + 0.0722 B` of the working channels; the single luma channel and alpha are then blurred.

### 4. Post controls (applied in this order)

1. **Brightness**: RGB `*= clamp(brightness, 0, 4)`.
2. **Offset Darks**: per RGB channel `c' = c + offset_darks * max(1 - c, 0)` (offset_darks clamped -1..1); positive lifts darker channels, negative darkens darker channels more (higher contrast). Applied to straight RGB in Normal/All Opaque and to premultiplied RGB in As Premult.
3. **Scale Opacity**: alpha `*= clamp(scale_opacity, 0, 4)`, clamped 0..1. Normal/All Opaque: straight RGB clamped 0..1 and premultiplied by the final alpha. As Premult: RGB clamped to `[0, alpha]`.
4. **Mix With Source**: `out = mix(processed, source, clamp(mix_with_source, 0, 1))` on all four premultiplied channels (0 = blurred result, 1 = original source).
5. **Matte blend** `out = mix(source, out, mu0)`, then final clamp `0 <= RGB <= A <= 1`.

## Parameters (defaults as documented by Sapphire 2027)

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| mode | enum | "Blur Color" | Blur Color, Blur Mono | Blur Color blurs all channels; Blur Mono converts the source to monochrome (Rec.709 luma) and blurs the single luma channel. |
| blur_amount | float | 0.4 | 0..4 (x frame dimension) | Scales the width of the blur as a fraction of the frame dimension (horizontal uses width, vertical uses height). NinoCut caps it at 4 (docs: 0 or greater, default 0.4). |
| blur_rel | vec2 | [1,1] | normalized vec2 (0..1 = layer) | Relative horizontal and vertical blur widths (components clamped 0..4 in the shader; amount*rel capped at 4). Set X to 0 for a vertical-only blur or Y to 0 for a horizontal-only blur. |
| brightness | float | 1 | 0..4 (x) | Scales the brightness (RGB) of the result. NinoCut caps it at 4. |
| scale_opacity | float | 1 | 0..4 (x) | Scales the opacity (alpha channel) of the result. NinoCut caps it at 4. |
| offset_darks | float | 0 | -1..1 | Adds this gray value to darker regions of the result (c + offset*(1 - c) per channel). Negative values darken darker regions more and increase contrast. |
| mix_with_source | float | 0 | 0..1 | Interpolates between the blurred result (0) and the original source (1). 0.1 gives a nice misty effect. |
| filter | enum | "Gauss" | Box, Triangle, Gauss | Convolution filter shape: Box (rectangular), Triangle (pyramid), Gauss (Gaussian, smoothest). |
| subpixel | bool | true | bool | On: bilinear sampling at fractional tap offsets for smooth animation. Off: tap offsets snap to whole pixels (nearest sampling). |
| use_matte | bool | false | bool | NinoCut switch for the optional matte input (a missing input samples as 0, so keep this off unless a matte is supplied). On: only bright matte areas are blurred and only matted-in pixels contribute. |
| invert_matte | bool | false | bool | Inverts the matte so the effect applies where the matte is black instead of white. Only used when Use Matte is on. |
| matte_use | enum | "Luma" | Luma, Alpha | How the matte input becomes a monochrome matte: Luma (Rec.709 luminance of the RGB channels) or Alpha (alpha channel only). |
| soft_borders | bool | false | bool | On: transparent borders are added before processing, so the result fades softly at the frame edges. Off: blur occurs only within the frame and edges stay hard (clamped edge pixels). |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity handling: All Opaque ignores input alpha (output alpha 1 at Scale Opacity 1); Normal processes straight/unpremultiplied channels; As Premult processes the stored premultiplied RGB and keeps the result premultiplied. |

NinoCut bounds chosen where the docs only say "0 or greater" / "any": blur_amount 0..4 (default 0.4 per docs), blur_rel components clamped 0..4 with amount*rel capped at 4 (half-width <= 2 frame dimensions), brightness 0..4 (default 1), scale_opacity 0..4 (default 1), offset_darks -1..1 (default 0), mix_with_source 0..1 (default 0).

## Inputs

| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional matte (`--effect-input matte=<image>`), used when `use_matte` is on. Luma (default) = Rec.709 luminance of the stored matte RGB; Alpha = matte alpha channel. Sampled bilinearly with clamped edges. A missing input samples as 0, so keep `use_matte` off unless a matte is supplied. |

## Presets

| Preset | Description | Parameters |
| --- | --- | --- |
| soft_mist | Light Gaussian blur mixed slightly with the source for a misty look. | blur_amount=0.08, filter="Gauss", mix_with_source=0.2 |
| box_soften | Rectangular (box) filter softening. | blur_amount=0.15, filter="Box" |
| triangle_smooth | Pyramid (triangle) filter blur. | blur_amount=0.18, filter="Triangle" |
| horizontal_streak | Horizontal-only Gaussian streak (Blur Rel Y = 0). | blur_amount=0.35, blur_rel=[1,0], filter="Gauss" |
| vertical_streak | Vertical-only Gaussian streak (Blur Rel X = 0). | blur_amount=0.35, blur_rel=[0,1], filter="Gauss" |
| mono_gauss | Monochrome (Blur Mono) Gaussian blur. | mode="Blur Mono", blur_amount=0.25, filter="Gauss" |
| premult_fast | Whole-pixel As Premult blur with a slight brightness lift. | opacity="As Premult", subpixel=false, blur_amount=0.2, brightness=1.1 |
| matte_alpha_darks | Matte-gated blur using matte Alpha inverted, soft borders, lifted darks and scaled opacity. | use_matte=true, matte_use="Alpha", invert_matte=true, soft_borders=true, blur_amount=0.3, offset_darks=0.05, scale_opacity=0.9 |
| all_opaque | All Opaque fast path with scaled opacity. | opacity="All Opaque", blur_amount=0.25, scale_opacity=0.85 |

## Alpha notes

- Input and output RGBA8 are premultiplied; the output always satisfies `0 <= RGB <= A <= 1`.
- Alpha is blurred as another channel (Sapphire lists Blur in the alpha-processed-as-a-channel category).
- With Scale Opacity 0, or a matte that excludes every contributing tap, alpha becomes 0; Mix With Source blends alpha back toward the source alpha.

## Caps, approximations and fuel bounds

- Bounded fixed tap count: 9 taps per axis (K = 4) for normal renders and 7 taps per axis (K = 3) when Use Matte is on; loops depend only on Use Matte and never on blur_amount.
- 4 rgba32f passes + shader = 5 passes (limit 8); 1 optional matte input; 4 small expression helper functions.
- Per pixel without matte: 2 x 9 four-channel bilinear source/pass taps (plus cheap non-sampling matte passes). With Use Matte: 2 x 7 four-channel taps, matte lookups in `matte_h` (7 taps x 3 channels for Luma, 7 x 1 for Alpha), additional matte lookups per tap in `blur_h`, and 3 matte lookups at the centre. Fuel stays inside the 200M/frame budget at 64x64 for the default, every preset, and Luma-matte worst cases (verified by rendering).
- Very wide kernels are sampled with only 9 (or 7 with matte) fixed taps, so near the width cap (amount x rel close to 4 frame dimensions) the box/triangle/Gauss kernel is undersampled and discrete taps can appear; at the default 0.4 on a 64x64 frame the taps are 3.2 px apart (4.3 px with matte). Widths up to roughly 0.4-0.5 x frame dimension stay reasonably smooth.
- Subpixel off rounds tap offsets to whole pixels (step-wise width changes, no fractional coverage); bilinear sampling at whole-pixel offsets is exact nearest sampling.
- Sapphire's shared motion blur (temporal supersampling), Mocha mask, OCIO color management, Load/Save Preset and the "Show Blur Amount" widget toggle are not implemented.
- All arithmetic is deterministic f32 per pixel; intermediate passes are rgba32f, final output RGBA8.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_blur' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_blur' --json
```

## Sources

- https://borisfx.com/documentation/sapphire/ae/blur/
- https://borisfx.com/documentation/sapphire/ae/general-info/ (About Matte Inputs, About Alpha Channel Processing)
- https://borisfx.com/documentation/sapphire/ae/summary-index/

License MIT. Clean-room NinoCut DSL v3 implementation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
