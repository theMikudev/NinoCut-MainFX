# BlurDirectional

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_blurdirectional` - a clean-room 1:1 remake of Boris FX Sapphire 2027 (Blur+Sharpen, `S_BlurDirectional`), built only from the public research notes in `research/parts/third_sapphire.md`.

## Documented Sapphire behavior
Blurs the source clip along a specified direction using a Gaussian, triangle, or box filter and can apply different blur amounts to individual channels. Source is the current layer; Matte defaults to None and, when provided, the blur is only performed in bright matte regions (pixels outside the matte are neither blurred nor used as contributors to blurred pixels inside it). Documented defaults implemented verbatim: Blur Amount 0.4, Angle 45, Shift 0, Bias 0.5, Blur Red/Green/Blue 1, Shift Red/Green/Blue 0, Brightness 1, Offset Darks 0, Mix With Source 0, Edge Mode Reflect, Filter Box, Invert Matte off, Matte Use Luma, Soft Borders off, Opacity Normal.

## Clean-room formulas (docs do not publish internal math)
- Direction: `d = (cos(angle), sin(angle))`; angle in degrees, 0 = horizontal, 90 = vertical, y axis down. Periodic; NinoCut bound -360..360.
- Channel kernel width: `W_c = min(blur_amount * rel_c, 64)` px for R/G/B (rel = blur_red/green/blue); alpha uses `W_a = min(blur_amount, 64)`. Clean-room unit: pixels (docs give default 0.4 and range 0+ without units).
- Channel shift: `s_c = shift + shift_c` px for R/G/B; alpha uses `shift`. Positive shift moves image content along +d.
- Tap count: `N = 11` midpoint taps `u_k = 2(k + 0.5)/N - 1` (k = 0..10), reduced to `N = 7` when the matte gate is active (`use_matte`) to stay within the NinoCut fuel budget.
- Filter shape: Box = 1; Triangle = 1 - |u|; Gauss = exp(-2u^2) (sigma = W_c/4, truncated at +/-2 sigma). Gauss is the default clean-room shape when Filter is neither Box nor Triangle.
- Bias: exponential tilt `w_bias(u) = exp(3 * (2*bias - 1) * u)`. bias 0.5 is uniform, 1 weights the forward end (trails toward +d), 0 the opposite end.
- Sample position for channel c at pixel p: `q_c = p - d * (s_c + u_k * W_c / 2)`. Bilinear samples; result = sum(w_k * m_k * sample(q_k)) / sum(w_k * m_k) with `w_k = shape(u_k) * w_bias(u_k)`.
- Edge handling: Reflect = mirror sampler; Repeat = clamp to the last border pixel; Transparent = out-of-frame taps contribute zero while retaining their kernel weight (alpha/color fade at borders). Soft Borders forces transparent out-of-frame treatment regardless of Edge Mode and overrides it.
- Matte (optional input `matte`): monochrome matte m = Rec.709 luma of RGB (0.2126 R + 0.7152 G + 0.0722 B) or Alpha; Invert Matte maps m -> 1 - m. Each tap's gate m_k is sampled bilinearly at the base (alpha) kernel path and multiplies the tap weight for all channels, so dark matte pixels neither blur nor contribute and the normalization divides by sum(w_k * m_k); pixels with output mask m(p) < 1 pass the original source through (mix by m(p)). The gate is exact when channel widths/shifts equal Blur Amount/Shift and a documented approximation for diverging per-channel kernels. Because a missing optional input samples as transparent black, the clean-room gate `use_matte` (default off) enables the matte.
- Opacity: All Opaque assumes alpha 1 (alpha channel not blurred, output alpha 1); Normal (default) blurs straight RGB (premultiplied sample divided by sampled alpha), blurs alpha with W_a and re-premultiplies RGB by blurred alpha; As Premult blurs premultiplied RGBA directly.
- Post pipeline (in order): matte blend -> Brightness (multiplies RGB) -> Offset Darks (adds `offset_darks * (1 - clamp(luma, 0, 1))` to R/G/B using Rec.709 luma) -> Mix With Source (mix(processed, original, mix_with_source), alpha included) -> clamp to 0..1 RGBA8.
- All arithmetic uses the normalized encoded RGBA8 value space delivered by the NinoCut host (premultiplied); no extra gamma or color-space conversion is applied.

## Alpha notes
NinoCut input/output is premultiplied RGBA8. Alpha is always blurred with the base Blur Amount and Shift (no separate alpha controls are documented for BlurDirectional). Outside an active matte the source alpha is preserved. Under All Opaque alpha is treated as 1; under Normal RGB is re-multiplied by blurred alpha; under As Premult the premultiplied values pass through the blur and post controls directly.

## Caps, approximations and omissions
- Blur kernel width is capped at 64 px per channel (blur_amount bound 0..64, channel relative factors 0..4, per-channel width clamped to 64 px); 11 bilinear taps (7 with matte gating) approximate the continuous box/triangle/Gaussian integrals, which is most visible for widths above ~20 px. Per-pixel bilinear reads stay around 77 (11 taps x 7 reads for Normal opacity) and 77 (7 taps x 10 reads for Normal + Luma matte) so every preset stays within the 200M/frame fuel budget.
- Shift parameters are bounded to -128..128 px; Brightness to 0..4; Bias, Mix With Source and relative blur widths keep their documented ranges (0..1, 0..1, 0+ bounded to 4).
- Show Blur Amount and Show Angle are AE/Premiere on-screen widget toggles with no pixel effect and are omitted; shared Sapphire Load/Save Preset and Mocha mask/tracking controls are host features not modeled.
- Internal Sapphire units, filter normalization, bias curve, offset-darks curve and opacity implementation are undocumented; the formulas above are clean-room choices.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_amount | float | 0.4 | 0..64 (px) | Width of the directional blur kernel in pixels along the blur axis. Clean-room unit: pixels; capped at 64 px per channel for bounded sampling. |
| angle | float | 45 | -360..360 (deg) | Blur direction in degrees (0 = horizontal, 90 = vertical, y down; periodic modulo 360). |
| shift | float | 0 | -128..128 (px) | Shifts the image along the blur direction; negative shifts opposite to it. |
| bias | float | 0.5 | 0..1 | Weights samples along the path: 0.5 is uniform, 1 increases weight toward the blur direction (forward trail), 0 toward the opposite side. |
| blur_red | float | 1 | 0..4 (x) | Red channel blur width relative to Blur Amount (0 disables red blur). |
| blur_green | float | 1 | 0..4 (x) | Green channel blur width relative to Blur Amount. |
| blur_blue | float | 1 | 0..4 (x) | Blue channel blur width relative to Blur Amount. |
| shift_red | float | 0 | -128..128 (px) | Additional shift of the red channel along the blur direction. |
| shift_green | float | 0 | -128..128 (px) | Additional shift of the green channel along the blur direction. |
| shift_blue | float | 0 | -128..128 (px) | Additional shift of the blue channel along the blur direction. |
| brightness | float | 1 | 0..4 (x) | Multiplies the RGB result after blur/matte blending (alpha unchanged). |
| offset_darks | float | 0 | -8..2 | Adds offset_darks * (1 - clamped Rec.709 luma) to RGB, affecting darker regions; negative increases contrast. |
| mix_with_source | float | 0 | 0..1 | Interpolates between the blurred/processed result (0) and the original source (1). |
| edge_mode | enum | "Reflect" | Transparent, Repeat, Reflect | Out-of-frame sampling: Transparent (zero color/alpha with weight retained), Repeat (clamp to last edge pixel), Reflect (mirror). |
| filter | enum | "Box" | Box, Triangle, Gauss | Kernel profile across the blur width: Box (uniform), Triangle (1-/u/), Gauss (exp(-2u^2), sigma = width/4 truncated at 2 sigma). |
| use_matte | bool | false | bool | NinoCut gate for the optional Matte input (a missing optional matte samples as transparent black, so keep off unless a matte is supplied). |
| invert_matte | bool | false | bool | Inverts the matte so the effect applies where the matte is dark. |
| matte_use | enum | "Luma" | Luma, Alpha | Matte channel used: Rec.709 luma of RGB (0.2126 R + 0.7152 G + 0.0722 B) or Alpha. |
| soft_borders | bool | false | bool | Treats the area outside the source as transparent before processing (fades edges to transparent); overrides Edge Mode with transparent sampling. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | All Opaque assumes alpha 1 and forces output alpha 1; Normal blurs straight RGB and re-premultiplies by blurred alpha; As Premult blurs premultiplied RGBA directly. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| matte | matte | no | Optional restriction matte; used only when `use_matte` is on. White = effect active, black = source passes through and is excluded from blur contributions. |

## Presets
- **streak_right**: Forward streak to the right: 24 px Box blur at 0 degrees with strong forward bias (0.9).
- **trail_left**: Leftward 20 px Triangle trail at 180 degrees with forward bias (0.85).
- **gauss_45_soft**: Smooth 14 px Gaussian diagonal blur at 45 degrees with Soft Borders for faded edges.
- **channel_shift**: Per-channel widths (0.2/1/2 x 12 px) and opposing red/blue shifts (-5/+5 px) at 0 degrees.
- **misty_mix**: Misty 10 px Gaussian 30-degree blur with Brightness 1.1 and 30% Mix With Source.
- **matte_region**: 20 px Triangle 60-degree blur restricted to bright Luma regions of the supplied Matte input.
- **opaque_edges**: Vertical 8 px Box blur with shift, All Opaque opacity, Repeat edges and -0.15 Offset Darks.
- **premult_alpha**: Soft-border 18 px diagonal premultiplied blur (As Premult) with 0.4 forward bias.

## Build and test
- `Build.exe --dir D:\fx\NinoCut-MainFX\plugins\sapphire_blurdirectional --check --json`
- `Build.exe --dir D:\fx\NinoCut-MainFX\plugins\sapphire_blurdirectional --json`
- Verified with NinoCut 1.5.1 CLI at 64x64: default and all 8 presets render ok:true within the 200M/frame fuel budget.
