# BCC+ Detail

NinoCut MainFX clean-room remake of Boris FX Continuum 2027 **BCC+ Detail** (catalog BCC Blur), built only from public control descriptions in `research/parts/third_continuum.md`. No Boris FX source, presets or internal formulas were used. Boris FX and Continuum are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.

The documented filter is a selective sharpening, detail-enhancement and edge-aware smoothing tool that decomposes an image into coarse, medium and fine detail layers, manipulates each separately, and optionally restricts application with a component matte. This clean-room version implements that intent with a compact 9-sample nearest-neighbour filterbank in one shader.

## Behavior and formulas (clean-room)

- **Stencil (9 samples per pixel).** The center tap C is the current premultiplied source pixel (no extra fetch). Eight neighbour taps are read nearest (`filter = 0`, clamped): 4 axial taps at `(x +/- R, y)`, `(x, y +/- R)` and 4 diagonal taps at `(x +/- 1.5R, y +/- 1.5R)`, where `R = clamp(radius, 0, 40)` and the diagonal offsets are `D = 1.5R`. Let `avgA = sum(axial)/4` and `avgD = sum(diagonal)/4`.
- **Low-pass anchors:**
  - `B1 = 0.60*C + 0.30*avgA + 0.10*avgD` (narrow, approximate Gaussian sigma 0.87R)
  - `B2 = 0.25*C + 0.45*avgA + 0.30*avgD` (medium, sigma ~1.34R)
  - `B3 = 0.05*C + 0.20*avgA + 0.75*avgD` (wide, sigma ~1.89R; diagonal taps sit at radius 2.12R)
  All weight sets are positive and sum to 1, so every anchor preserves flat areas.
- **Detail layers and recombination:** `F = C - B1` (fine), `M = B1 - B2` (medium), `K = B2 - B3` (coarse). Since `C = B3 + K + M + F`, the adjusted output is `out = C + (coarse/100)*K + (medium/100)*M + (fine/100)*F`, applied to premultiplied R, G and B. Positive values sharpen a layer (+100 doubles it); negative values smooth (-100 removes it). With all three values 0 the identity is exact.
- **Alpha.** Source alpha is preserved; adjusted premultiplied RGB is clamped to `[0, alpha]`.
- **Matte (optional, `enable = true`).** Computed from straight (un-premultiplied) center RGB using Extract On:
  - **Luminance:** Rec.709 luma; **Average:** (R+G+B)/3; **Red/Green/Blue:** that channel; **Saturation:** HSV `(max-min)/max`; **Hue:** 0..1 HSV hue; **Cyan / Magenta / Yellow:** dominance `clamp((min(two channels) - third)/max(min, 0.0001), 0, 1)` for (G,B)-R / (R,B)-G / (R,G)-B.
  Let `v` be the extracted value, `pos = position/100`, `w = range/100`, `d = |v - pos|`, `soft = max(0.25*blur/100, 0.0001)`. If `w >= 0.999` the matte is 1 everywhere; otherwise `matte = 1 - smoothstep(max(w - soft, 0), w + soft, d)`. The detail-adjusted RGB is blended with source RGB by the matte before Mix with Original. Pixels with matte 0 take the zero-tap passthrough.
- **Mix with Original:** `out = mix(result, source, mix_with_original/100)` on RGB; alpha is source alpha.
- **Early-outs:** all three amounts zero, `radius < 0.25`, `mix_with_original >= 99.999%`, source alpha 0, or matte weight 0 skip all 8 neighbour taps.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| coarse | float | 0 | -100..100 | Detail Group |
| medium | float | 15 | -100..100 | Detail Group |
| fine | float | 25 | -100..100 | Detail Group |
| gang | bool | false | host-only UI preference | Detail Group |
| radius | float | 2 px | 0..40 | Detail Group |
| enable | bool | false | bool (enables matte) | Matte Group |
| extract_on | enum | Luminance | Luminance, Hue, Saturation, Average, Red, Green, Blue, Cyan, Magenta, Yellow | Matte Group |
| position | float | 50 | 0..100 | Matte Group |
| range | float | 50 | 0..100 | Matte Group |
| blur | float | 10 | 0..100 | Matte Group |
| mix_with_original | float | 0 | 0..100 | Matte Group |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Matte Group |

## Presets

`fine_crisp`, `texture_pop`, `clarity_boost`, `overall_sharpen`, `soften_skin`, `highlights_only`, `chroma_select`, `noir_smooth`.

## Defaults, approximations and limits

- The vendor documents the 21 controls but publishes no numeric defaults, ranges, matte formulas or filterbank internals. All numeric defaults/ranges and formulas above are clean-room choices. Defaults `medium = 15`, `fine = 25`, `radius = 2` give a subtle immediate sharpen; `coarse = 0`.
- **Compact multi-scale approximation:** a full three-scale Gaussian pyramid is replaced by one 9-sample stencil re-used with three positive weight sets B1/B2/B3. The bands are not orthogonal wavelet bands and overlap in frequency, especially medium vs coarse, but they are exact telescoping details (sum of all bands + B3 equals C) and each responds to a distinct spatial scale. Axial taps use nearest sampling, so sub-pixel radii quantize tap positions; Radius >= 1 px is recommended for stable results.
- **Coarse support is bounded** by the diagonal taps at 1.5R: the widest anchor spans roughly 2.1R. For very large-scale clarity use Radius 4-10 px; beyond that the filter samples single coarse points rather than a smooth wide blur.
- **Matte:** the vendor's matte spatial Blur is approximated by softening the window transition in component space instead of adding blur taps. Hue is circular but the matte window is linear from 0..1, so Position near 0 or 100 does not wrap. Cyan/Magenta/Yellow dominance formulas are clean-room definitions. The matte is evaluated from the straight center pixel only.
- **Gang** is a host UI slider-ganging preference; it cannot move other manifest parameter values at runtime in NinoCut and is a no-op. Set Coarse/Medium/Fine explicitly (presets do this). GPU Rendering is a host-only no-op.
- **Fuel:** active path = 8 nearest neighbour taps x 4 channels = 32 channel reads (center is the shader pixel, no fetch) plus arithmetic. Early-outs return the source with zero neighbour taps. Matte evaluation costs only arithmetic on the center pixel; no extra spatial taps. No bilinear/bicubic taps.
