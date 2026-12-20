# BCC+ Shadows/Highlights

NinoCut MainFX effect `com.themikudev.mainfx.bcc_shadows_highlights` - clean-room v3 implementation of **BCC+ Shadows/Highlights** (Boris FX Continuum 2027, category *BCC Color & Tone*; `https://borisfx.com/documentation/continuum/bcc-shadows-highlights/`). No vendor code was used.

Lowers contrast by brightening shadow areas and darkening highlights - useful for backlit dark foreground subjects and slightly washed-out highlights.

## Documented controls mapped
| Documented control | Parameter | Implementation |
| --- | --- | --- |
| View (Output / Shadows / Highlights) | `view` | Output = filtered image; Shadows / Highlights = diagnostic grayscale tonal weight masks. |
| Shadows (Shadow Group) | `shadows` | 0..100%, amount of shadow lift. |
| Position (Shadow Group) | `shadows_position` | 0..100% luma; shadow weight is full at or below this value. |
| Range (Shadow Group) | `shadows_range` | 0..100% luma fade width above Position. |
| Highlights (Highlights Group) | `highlights` | 0..100%, amount of highlight darkening. |
| Position (Highlights Group) | `highlights_position` | 0..100% luma; highlight weight is full at or above this value. |
| Range (Highlights Group) | `highlights_range` | 0..100% luma fade width below Position. |
| Mix with Original | `mix_with_original` | 0 = filtered, 100 = original. |
| GPU Rendering | `gpu_rendering` | Compatibility enum; f32 only, no effect on output. |
| — (suite stand-in for Pixel Chooser) | `use_matte` + optional `matte` input | White matte = full effect, black = original. |

Boris FX documents control names and modes but not numeric defaults, ranges or internal formulas. Defaults, ranges, presets and formulas below are clean-room choices. Mocha, Pixel Chooser, Compare Mode and Beat Reactor are host UI features and are not part of this shader.

## Parameters
| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Shadows, Highlights | Effect Controls |
| shadows | float | 35 | 0..100 percent | Shadows |
| shadows_position | float | 25 | 0..100 percent | Shadows |
| shadows_range | float | 50 | 0..100 percent | Shadows |
| highlights | float | 20 | 0..100 percent | Highlights |
| highlights_position | float | 75 | 0..100 percent | Highlights |
| highlights_range | float | 50 | 0..100 percent | Highlights |
| mix_with_original | float | 0 | 0..100 percent | Effect Controls |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls |
| use_matte | bool | false | true / false | Matte |

Optional input: `matte` (role matte, not required), sampled nearest at (x, y); mask = Rec.709 luma of straight matte RGB multiplied by matte alpha.

## Clean-room formulas
Let `L = 0.2126 R + 0.7152 G + 0.0722 B` (Rec.709 luma of straight source RGB), and normalize amounts, positions and ranges by `/100` to `0..1`.

1. **Shadow weight `w_s`**
   - If `shadows_position >= 0.9999`: `w_s = 1`.
   - Else if `shadows_range <= 0.0001`: `w_s = (L <= shadows_position) ? 1 : 0`.
   - Else: `w_s = 1 - smoothstep(shadows_position, min(shadows_position + shadows_range, 1), L)`.
2. **Highlight weight `w_h`**
   - If `highlights_position <= 0.0001`: `w_h = 1`.
   - Else if `highlights_range <= 0.0001`: `w_h = (L >= highlights_position) ? 1 : 0`.
   - Else: `w_h = smoothstep(max(highlights_position - highlights_range, 0), highlights_position, L)`.
3. **Tonal gamma curve.** `exponent = (1 + 1.5*highlights*w_h) / (1 + 1.5*shadows*w_s)`; per straight RGB channel `c' = pow(c, exponent)`. The curve is skipped when `|exponent - 1| <= 1e-6`. Shadows therefore lighten via exponent < 1 and highlights darken via exponent > 1, pinning 0 and 1. The 1.5 constant is a clean-room strength choice.
4. **Mix / matte.** `out = mix(c', c, mix_with_original/100)`; if use_matte, `out = mix(c, out, matte_luma * matte_alpha)`.
5. **Views.** Shadows and Highlights replace RGB with the corresponding weight as grayscale, premultiplied by source alpha; mix/matte do not alter diagnostic masks.

## Alpha, limits, performance and fuel
- Premultiplied RGBA8 in/out. Source is unpremultiplied for straight-RGB math and clamped; alpha is preserved unchanged. Transparent pixels stay transparent.
- Single `shader` pass, constant work per pixel, no loops/taps/buffers/passes/state. Two `smoothstep` masks (or step via early branches) plus up to three `pow` calls, skipped entirely when both amounts are 0 or the exponent is 1. Deterministic fuel is far below the host budget (base 200M + 1024 per source pixel, capped at 2B; 960x540 ~731M).
- Clean-room approximations: gamma-based lift/darken instead of vendor's undocumented curve; Shadow/Highlight Position and Range use simple smoothstep weight windows; views show tonal masks rather than any internal exposure channel. GPU Rendering is a declared compatibility enum and does not affect the f32 WASM result.
- Presets: `neutral`, `backlight_rescue`, `tame_highlights`, `soft_contrast`, `gentle_lift`, `high_key_glow`, `protect_ends`, `shadow_mask_view`, `highlight_mask_view`.
