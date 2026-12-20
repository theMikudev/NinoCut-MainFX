# BlurChroma

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_blurchroma` (catalog `fx-sapphire-blurchroma`). Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **BlurChroma** (`S_BlurChroma`) from public documentation only (official BlurChroma page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Splits the source into luminance and chrominance, blurs chrominance, luminance or both separately, and recombines them; luma and chroma can be scaled independently.
- **Blur Chroma** (default 0.4), **Blur Luminance** (default 0), **Blur Rel** X/Y (default [1,1]; X = 0 vertical-only, Y = 0 horizontal-only), **Filter** Box/Triangle/Gauss (default Gauss), **Subpixel** on.
- **Scale Chroma** (1), **Scale Luminance** (1), **Offset Result** (0), **Mix With Source** (0..1).
- Optional **Matte** restricts the blur to bright matte areas; **Invert Matte**, **Matte Use** Luma/Alpha. **Opacity** All Opaque / Normal / As Premult. **Show Blur Chroma** and **Show Blur Luminance** are AE/Premiere on-screen widget toggles.

## NinoCut clean-room model (public docs give controls, not formulas)
- **Color split:** working RGB (see Opacity) is converted to `Y = 0.2126 R + 0.7152 G + 0.0722 B`, `Cb = B - Y`, `Cr = R - Y`; alpha is carried alongside. Reconstruction: `R = Y + Cr`, `B = Y + Cb`, `G = Y - (0.2126/0.7152) Cr - (0.0722/0.7152) Cb` with the scaled `Y = y * Scale Luminance`, `Cb/Cr *= Scale Chroma`.
- **Widths:** `hx = 0.5 * min(amount * clamp(Blur Rel.x, 0, 4), 4) * width`, `hy = 0.5 * min(amount * clamp(Blur Rel.y, 0, 4), 4) * height` (amount = Blur Chroma or Blur Luminance). Widths are frame fractions, modeled like Sapphire Blur's Blur Amount. An axis with half-width < 0.01 or amount < 0.0001 passes through unchanged.
- **Kernel (5 taps):** `k = -2..2` at offset `(k/2) * h`; weights and normalizers: **Box** `{0.5, 1, 1, 1, 0.5} / 8`, **Triangle** `{0, 0.5, 1, 0.5, 0} / 2` (3 non-zero taps), **Gauss** `exp(-0.5 k^2) / 2.4837018` = `{0.0545, 0.2442, 0.4026, 0.2442, 0.0545}`. Subpixel on: fractional offsets with bilinear taps. Subpixel off: offsets are rounded to whole pixels (`round`) and sampled nearest.
- **Matte-normalized weighted blur:** each tap weight is multiplied by the optional matte `m` at the tap position; the pass divides by the accumulated weight sum `Σ w m` (fallback: center value when the sum is < 1e-5). Luma and alpha are normalized by the luma-pass weights; Cb and Cr by the chroma-pass weights. Matte-black pixels therefore keep their source value and do not bleed into matted areas. With no matte input, `m = 1` everywhere and the reads are skipped.
- **Matte input:** `input_available("matte")` auto-detects a supplied matte (no adapter switch). `m = clamp(Rec.709 luma of stored matte RGB, 0, 1)` for Luma or `clamp(matte alpha, 0, 1)` for Alpha; Invert Matte replaces `m` by `1 - m`. Invert has no effect when no matte input is supplied.
- **Alpha / Opacity:** Normal un-premultiplies source RGB, blurs straight luma and alpha with the luminance kernel, reconstructs RGB and re-premultiplies by the blurred alpha. All Opaque ignores input alpha (work alpha 1, output alpha 1). As Premult processes stored premultiplied RGB + alpha directly and outputs premultiplied values without re-multiplication.
- **Finishing:** Offset Result is added to R, G and B. Mix With Source interpolates `mix(result, stored_source, mix_with_source)` (0 = blurred result, 1 = original). Final RGB is clamped to `[0, 1]` (and to alpha in Normal mode).

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| blur_chroma | float | 0.4 | 0..4 (x frame dimension) | Chrominance blur amount. |
| blur_luminance | float | 0 | 0..4 (x frame dimension) | Luminance (and alpha) blur amount. |
| blur_rel | vec2 | [1, 1] | 0..4 per component | Relative horizontal/vertical blur widths; 0 disables an axis. |
| scale_chroma | float | 1 | 0..4 (x) | Scales chrominance after blur (0 = monochrome). |
| scale_luminance | float | 1 | 0..4 (x) | Scales luminance after blur. |
| offset_result | float | 0 | -2..2 (gray) | Gray value added to RGB (0.5 middle gray, 1 white). |
| mix_with_source | float | 0 | 0..1 | 0 = blurred result, 1 = original source. |
| filter | enum | "Gauss" | Box, Triangle, Gauss | 5-tap kernel shape. |
| subpixel | bool | true | bool | On: bilinear fractional taps. Off: rounded whole-pixel nearest taps. |
| invert_matte | bool | false | bool | Inverts the optional matte. |
| matte_use | enum | "Luma" | Luma, Alpha | Matte channel reduction. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha/opacity model. |
| show_blur_chroma | bool | true | bool | UI widget toggle; no pixel effect. |
| show_blur_luminance | bool | true | bool | UI widget toggle; no pixel effect. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| matte | matte | no | Optional matte (`--effect-input matte=<image>`): bright areas are blurred and contribute; dark areas are untouched and excluded. |

## Presets
| Preset | Description |
| --- | --- |
| default_chroma_only | Documented defaults (Blur Chroma 0.4, Blur Luminance 0, Gauss, Subpixel on). |
| strong_chroma_spread | Wide chroma-only blur (0.8) with sharp luma. |
| luma_soften | Luma/alpha-only blur (0.25), chroma untouched. |
| horizontal_chroma_streak | Horizontal-only chroma smear (Blur Rel [1, 0]). |
| vertical_chroma_streak | Vertical-only chroma smear (Blur Rel [0, 1]). |
| box_soften_both | Box filter, balanced luma 0.2 / chroma 0.3. |
| triangle_vibrance | Triangle filter, light blur, Scale Chroma 1.5. |
| mono_dechroma | Scale Chroma 0, soft luma blur 0.1, chroma 0.5. |
| premult_fast_mist | As Premult, Subpixel off, luma 0.2 / chroma 0.45, offset 0.03, mix 0.15. |
| all_opaque_soft | All Opaque, chroma 0.35, luma 0.15, Scale Luminance 1.05. |

## Caps, approximations and fuel
- Documented "0 or greater" ranges are capped to finite bounds: Blur Chroma / Blur Luminance / Scale Chroma / Scale Luminance / Blur Rel 0..4; Offset Result -2..2; Mix With Source 0..1.
- Public docs do not document the split color space, kernel formulas, width units or matte normalization. NinoCut uses Y/Cb/Cr (Rec.709 luma, B-Y / R-Y), 5-tap Box/Triangle/Gauss kernels, frame-fraction widths, and matte-normalized weighted blur. Very large widths are sparsely sampled and can show discrete taps; not a multi-scale blur.
- Alpha is blurred with the luminance kernel (chroma blur leaves alpha untouched).
- **Fuel / passes:** 5 `rgba32f` passes + shader (6 of 8): `prep` (0 samples), `luma_h`/`luma_v` (up to 5 x 2 channels each; skipped with 0 taps at Blur Luminance 0 or an axis factor of 0), `chroma_h`/`chroma_v` (up to 5 x 2 channels each), shader (3 pass taps). With a matte input each active tap adds 1 nearest matte alpha read or 3 matte RGB reads. Per-pixel cost is independent of blur width.
