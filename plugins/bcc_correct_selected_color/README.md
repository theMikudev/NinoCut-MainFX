# BCC Correct Selected Color

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_correct_selected_color`, a reimplementation of **BCC Correct Selected Color** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and the public Boris FX BCC Correct Selected Color page `research/docs/bcc/bcc-correct-selected-color.md`). No vendor source, binaries or assets were used; not affiliated with or endorsed by Boris FX.

## Documented behavior
BCC Correct Selected Color adjusts a specified range of colors in the source image while leaving colors outside that range unaffected; apply it repeatedly to correct multiple separate colors. Documented controls are **View** (Output, Matte, Source), **Color Matching** (RGB, HSL, Chroma, Hue), **Color**, **Color Range** (0 = exact match only), **Blend**, **Blur Matte**, **Choke**, **Reverse Color Range**, **Brightness**, **Contrast**, **Hue**, **Hue Fine Control**, **Saturation**, **Output Black**, **Output White**, **Blur Amount**, **Blur** (Post Correct, Pre Correct, Off), **Blur Quality** (Box, Low, Medium, High, Highest) and **Mix with Original**.

## Clean-room model and approximations
Numeric defaults, ranges and internal math are not published. This plugin uses deterministic closed-form modeling:

1. **Matte pass** (`raw_matte_prep`): unpremultiply source RGB to straight 0..1 values. Convert both the pixel and **Color** to HSL hue (normalized 0..1), saturation `S` and lightness `L`. Compute normalized distance `d` in 0..1:
   - **RGB:** `sqrt(((R-Rt)^2 + (G-Gt)^2 + (B-Bt)^2) / 3)`.
   - **HSL:** with circular hue distance `dh = min(|h-ht|, 1-|h-ht|)` and `w = min(S, St)`, `d = sqrt((w*dh)^2 + (S-St)^2 + 0.25*(L-Lt)^2) / sqrt(1.5)`.
   - **Chroma:** hue and saturation only: `d = sqrt((w*dh)^2 + (S-St)^2) / sqrt(1.25)`.
   - **Hue:** `d = 2*dh` (circular hue only).
   The `min(S, St)` weight ignores hue where either color is near-neutral, preventing hue noise on greys. If **Color** is achromatic, its hue is treated as 0; use RGB/HSL/Chroma for neutral selections.
2. **Color Range / Blend / Reverse:** radius `r = color_range/100`. If `color_range == 0`, the matte is 1 only when `d <= 0.000001` (exact match; Blend ignored). Otherwise, with Blend > 0, feather width `b = blend/100` and `matte = 1 - smoothstep(max(r - b/2, 0), r + b/2, d)`; with Blend = 0, `matte = 1 if d <= r else 0`. Reverse Color Range sets `matte = 1 - matte`.
3. **Matte treatment** (pass 2): Blur Matte > 0 applies a normalized 5-point cross kernel at integer offset `max(1, round(blur_matte))`: centre 0.4, four neighbours 0.15 each. Choke: positive `c` tightens via `matte = clamp((matte - 0.5c) / max(1 - 0.5c, 0.5), 0, 1)`; negative `c` expands non-zero matte via `matte = clamp(matte * (1 + 0.75*(-c)), 0, 1)`. This is an analytic matte transfer, not spatial morphology.
4. **Color correction** (pass 2, inside the matte): starts from straight RGB (or blurred source for Post Correct). Order:
   - Brightness: `c += brightness/100 * 0.5` (range +/-0.5).
   - Contrast: `c = 0.5 + (c - 0.5) * (1 + contrast/100)`.
   - Hue + Hue Fine Control: total `hue + hue_fine` degrees, closed-form luma-preserving 3x3 rotation matrix; channels clamped 0..1.
   - Saturation: `c = Y + (c - Y) * (1 + saturation/100)`, `Y` = Rec.709 luma; -100 = grey, +100 = 2x chroma.
   - Output Black/White: `c = obl + (owh - obl) * c` with `obl = output_black/100`, `owh = output_white/100`; clamped 0..1.
5. **Blur Amount** (`blur` enum):
   - **Post Correct:** blurs source in premultiplied space using the 5-point cross kernel at `max(1, round(blur_amount))` pixels, unpremultiplies the blurred result, then applies color correction to it. The matte stays at the current pixel.
   - **Pre Correct:** pass 2 computes center-pixel corrected RGB; the final shader blurs the corrected pass with the same 5-point cross kernel, then blends by the current matte.
   - **Off:** no image blur. `blur_quality` is compatibility-only: every option uses the same deterministic low-tap kernel.
6. **Blend and Mix:** output = `mix(source_straight, corrected_straight, matte)`, then `mix(result, source_straight, mix_with_original/100)`, re-premultiplied by unchanged alpha.
7. **Diagnostics:** **Matte** outputs final matte (after range/blend/reverse, Blur Matte, Choke) as greyscale premultiplied by alpha; **Source** is an exact pass-through. Mix does not alter diagnostics.

Clean-room defaults are intentionally active: Chroma matching of sky blue `#3a7bd5` with Range 25, Blend 25, Brightness +8 and Saturation +25. Vendor defaults are undocumented.

## Parameters
| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte, Source | Effect Controls |
| color_matching | enum | Chroma | RGB, HSL, Chroma, Hue | Color Selection |
| selected_color | color | #3a7bd5 | color | Color Selection |
| color_range | float | 25 | 0..100 % | Color Selection |
| blend | float | 25 | 0..100 % | Color Selection |
| blur_matte | float | 0 | 0..100 pixels | Color Selection |
| choke | float | 0 | -100..100 % | Color Selection |
| reverse_color_range | bool | false | true / false | Color Selection |
| brightness | float | 8 | -100..100 % | Color Correction |
| contrast | float | 0 | -100..100 % | Color Correction |
| hue | float | 0 | -180..180 deg | Color Correction |
| hue_fine | int | 0 | -180..180 deg | Color Correction |
| saturation | float | 25 | -100..100 % | Color Correction |
| output_black | float | 0 | 0..100 % | Color Correction |
| output_white | float | 100 | 0..100 % | Color Correction |
| blur_amount | float | 0 | 0..100 pixels | Blur |
| blur | enum | Off | Post Correct, Pre Correct, Off | Blur |
| blur_quality | enum | Medium | Box, Low, Medium, High, Highest | Blur |
| mix_with_original | float | 0 | 0..100 % | Effect Controls |

## Presets
| Preset | Description |
| --- | --- |
| `blue_sky_boost` | Chroma match #3a7bd5, Range 28, Blend 25, +8 brightness, +4 contrast, +35 saturation. |
| `skin_tone_warm` | HSL match #d99a7c, Range 18, Blend 35, +6 brightness, +3 hue, +8 saturation. |
| `lush_foliage` | Hue match #5a9a4a, Range 22, -5 hue, +30 saturation, +8 contrast. |
| `red_rescue` | RGB match #d93a3a, Range 28, +22 saturation, +6 brightness, +6 contrast. |
| `teal_uniform` | HSL match #2aa6a6, Range 35, Blend 40, -12 hue, +15 saturation, +5 contrast. |
| `desaturate_yellows` | Hue match #e7d34a, Range 24, -65 saturation. |
| `matte_preview` | Matte view of blue Chroma selection with 2 px matte blur and +10 choke. |
| `reverse_protect_skin` | Reverse matte around #d99a7c (Chroma Range 20); desaturates everything else by -45. |
| `soft_blue_matte` | #4a8fd8 Chroma Range 32, Blend 35, 3 px matte blur, +25 choke, +5 brightness, +8 contrast, +28 saturation. |
| `post_blur_selected` | Selected blue source blurred 6 px (Post Correct) before mild correction; Blur Quality High. |

Preset names and values are NinoCut clean-room choices, not vendor factory presets.

## Alpha, color and fuel
- RGB is unpremultiplied to display-referred straight 0..1, corrected, blended and re-premultiplied by unchanged alpha. Transparent pixels stay transparent.
- Two rgba32f prep passes + one final shader; no extra inputs, no buffers, no sampling loops. Pass 1 computes pure math (0 taps). Pass 2 takes 5 pass taps for Blur Matte or 20 source taps for Post Correct blur only when enabled. The final shader takes 15 pass taps for Pre Correct blur only when enabled. Fuel cost is low, constant and independent of image size.
- Approximations/omissions: Mocha/Pixel Chooser masks, Compare Mode split-screen UI, host GPU modes, true Gaussian quality levels for Blur Quality (all options share the 5-point cross kernel), spatial morphology for Choke (analytic matte transfer), and repeated applications for multiple colors (apply the effect again as documented).
