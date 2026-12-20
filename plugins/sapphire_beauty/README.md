# Beauty

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_beauty` (catalog `fx-sapphire-beauty`). Clean-room implementation of the Boris FX Sapphire 2027 Blur+Sharpen effect **Beauty** (`S_Beauty`) from public documentation only (official Beauty page, summary index, general info). No Sapphire code, presets or binaries were used. Output is `rgba8`, same dimensions, premultiplied RGBA.

## Documented Sapphire behavior
- Applies smoothing, color correction, soft focus and glow to skin areas. With **Enable Skin Detection** on, an internal matte is built from **Skin Color**, **Luma Range**, **Chroma Range**, **Rel Orange** (skin-tone/I-line axis), **Rel Purple** (perpendicular axis), **Range Softness**, **Clip White**, **Clip Black** and **Post Blur**. The optional second input is a garbage **Matte** limited to its bright areas; when skin detection is also on the two mattes multiply. Matte controls: **Matte Use** Luma/Alpha, **Blur Matte**, **Invert Matte**.
- **Show**: Final, Skin Detect Matte, With Garbage Matte, Skin, Skin with Garbage Matte. **Show Color Helper** and **Show Face Widget** are interactive overlay helpers.
- **Suppress BG** limits Beauty to a face region (**Face Center**, **Face Softness**, **Face Radius**, **Face Rel Height**, **Face Rotate**).
- **Pore Size** preserves small features; **Blur Amount**, **Edge Threshold** (regions separated by a larger edge do not blur into each other); **Soften Shadows** (positive reduces, negative deepens; **Shadow Thresh**); **Reduce Shine** (0..1), **Shine Saturation**, **Shine Thresh**; **Hue Shift** (revolutions), **Saturation** (default 1.1, -2..8), **Brightness**, **Tint**; **Soft Focus**, **Glow Brightness** (0.1), **Glow Color**, **Glow Threshold** (0.2), **Glow Width** (0.1); **Mix With Source**; **Opacity** Normal / All Opaque / As Premult.

## NinoCut clean-room model (public docs give controls/defaults, not formulas)
- **Skin detector (pass `matte_p`):** source RGB is sampled nearest (stored values clamped 0..1). Luma `Y = 0.2126 R + 0.7152 G + 0.0722 B`; chroma `Cb = B - Y`, `Cr = R - Y`; Skin Color gives `(Y0, Cb0, Cr0)`. The chroma difference is decomposed along the orange skin-tone vector `(Cb0, Cr0)` (length `L`) and its perpendicular: `dO = ((Cb-Cb0)*Cb0 + (Cr-Cr0)*Cr0)/L * Rel Orange / max(Chroma Range, 1e-4)`, `dP = (-(Cb-Cb0)*Cr0 + (Cr-Cr0)*Cb0)/L * Rel Purple / max(Chroma Range, 1e-4)`, `dY = (Y-Y0)/max(Luma Range, 1e-4)`, distance `d = sqrt(dY^2 + dO^2 + dP^2)`. Raw matte = `clamp((1 - d) / Range Softness, 0, 1)` (Range Softness 1 gives `1 - d`, 0 gives a hard `d <= 1` step). Clip: `clamp((m - Clip Black) / (Clip White - Clip Black), 0, 1)` (hard step if Clip White <= Clip Black). Post Blur > 0.02 px averages a 5-tap cross at `max(1, round(Post Blur))` px (center weight 2, neighbours weight 1, nearest). Enable Skin Detection off sets the skin matte to 1.
- **Optional matte input `matte`:** auto-detected via `input_available("matte")`. `raw = clamp(Rec.709 luma of stored matte RGB, 0, 1)` for Luma or `clamp(matte alpha, 0, 1)` for Alpha; Blur Matte > 0.02 px applies the same 5-tap cross average; Invert Matte replaces by `1 - raw`. Without a matte input the garbage matte is 1. Combined matte = skin matte x garbage matte.
- **Suppress BG:** face center = frame center + (Face Center.x, Face Center.y) x frame height; horizontal radius `Face Radius x height`, vertical radius `Face Radius x Face Rel Height x height`; the offset is rotated by Face Rotate degrees; normalized elliptical distance `d`; face matte = `clamp((1 - d) / Face Softness, 0, 1)` (hard step at Face Softness <= 1e-4), multiplied into the skin matte.
- **Edge-aware skin blur (passes `bh`, `bv`):** working-domain source (Normal: straight RGB = rgb/a; All Opaque: stored RGB with work alpha 1; As Premult: stored RGB). Separable 5-tap Gaussian `w_k = exp(-0.5 k^2)` at rounded offsets `round(k/2 * 0.5 * clamp(Blur Amount,0,4) * frame dimension)` (nearest source/pass reads). Each tap weight is multiplied by the combined matte at the tap position; taps whose RGB differs from the center pixel (max channel difference on the horizontal pass, difference of the already horizontally blurred values on the vertical pass) by more than Edge Threshold are rejected. Each pass normalizes by its accepted weight sum; with no accepted weight (e.g. matte 0) the center value passes through. Half-width < 0.5 px passes through. Matte-black pixels are untouched and do not contribute.
- **Pore Size:** fine-detail retention mix `pw = clamp(Pore Size * 20, 0, 0.8)`; smoothed colour = `mix(blurred, source_work, pw)`; combined-matte gating `mix(source_work, smoothed, combined_matte)`. (Clean-room approximation: Sapphire's feature-size-dependent pore preservation is not documented.)
- **Soft Focus and Glow (passes `fx_h`, `fx_v`):** one shared separable 5-tap Gaussian blur (nearest rounded offsets) of the working-domain source with half-width `0.5 * max(Soft Focus, Glow Width) * frame dimension`, active only when Soft Focus > 0.0001 or Glow Brightness > 0.0001. Soft focus mixes the working RGB toward the blurred RGB by `clamp(Soft Focus * 4, 0, 0.85) * combined_matte`. Glow uses the blurred RGB luma: `h = max(luma(blurred) - Glow Threshold, 0) * Glow Brightness * combined_matte`; `Glow Color * h` is added to the graded RGB. Because both controls share one blur, width is max(Soft Focus, Glow Width).
- **Color correction (on combined-matte-smoothed RGB):** Soften Shadows adds `soften_shadows * max(Shadow Thresh - luma, 0)` to RGB (positive lifts shadows, negative deepens). Reduce Shine: if luma (clamped RGB) > Shine Thresh, `shine = Reduce Shine * clamp((luma - Shine Thresh)/(1 - Shine Thresh), 0, 1)`; RGB is darkened by `1 - 0.5*shine`; Shine Saturation then scales chroma around luma by `mix(1, Shine Saturation, shine)`. Hue Shift rotates (Cb, Cr) by `Hue Shift * 2*pi` radians; Saturation scales chroma around luma (negative inverts chroma); Brightness multiplies RGB; Tint multiplies per channel (clamped 0..4); glow is added. RGB is clamped to [0, 1] at the end of each conversion.
- **Opacity and Mix With Source:** Normal outputs `clamp(rgb, 0, 1) * source_alpha`; All Opaque outputs `clamp(rgb, 0, 1)` with alpha 1; As Premult outputs `clamp(rgb, 0, 1)` with source alpha. Mix With Source interpolates `mix(result, stored_source, mix_with_source)` for RGB and alpha (0 = beauty result, 1 = original). Alpha itself is not blurred; only RGB is smoothed.
- **Show modes:** Skin Detect Matte = internal skin matte (after Post Blur / face / matte clipping), With Garbage Matte = combined matte, Skin = stored source RGB and alpha multiplied by the skin matte, Skin with Garbage Matte = multiplied by the combined matte; all previews output opaque gray except the two Skin modes which keep multiplied alpha. Show Color Helper and Show Face Widget are stored parity toggles with no pixel effect.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| enable_skin_detection | bool | true | bool | Internal skin matte on/off; off = uniform effect within the optional matte. |
| skin_color | color | #bf7f58 (rgb 0.749, 0.498, 0.345) | color | Representative skin color. |
| luma_range | float | 0.4 | 0..2 | Allowed luma difference from Skin Color. |
| chroma_range | float | 0.2 | 0..2 | Allowed chroma distance along the orange/purple axes. |
| rel_orange | float | 1 | 0..1 | Orange (skin-tone line) axis sensitivity. |
| rel_purple | float | 0.3 | 0..1 | Perpendicular purple axis sensitivity. |
| range_softness | float | 0.75 | 0..1 | 1 = linear falloff with distance; 0 = hard matte. |
| clip_white | float | 1 | 0..1 | Matte values above become 1. |
| clip_black | float | 0 | 0..1 | Matte values below become 0. |
| post_blur | float | 0 | 0..8 px | 5-tap cross softening of the skin matte. |
| show | enum | "Final" | Final, Skin Detect Matte, With Garbage Matte, Skin, Skin with Garbage Matte | Output/preview selector. |
| show_color_helper | bool | false | bool | Stored overlay toggle; no pixel effect. |
| matte_use | enum | "Luma" | Luma, Alpha | Optional matte channel reduction. |
| blur_matte | float | 0 | 0..8 px | 5-tap cross softening of the optional matte. |
| invert_matte | bool | false | bool | Inverts the optional matte. |
| suppress_bg | bool | false | bool | Restricts Beauty to the face ellipse. |
| face_center | vec2 | [0, 0] | any | Face center offset from frame center in frame heights. |
| face_softness | float | 0.1 | 0..1 | Face ellipse edge softness. |
| face_radius | float | 0.4 | 0.01..2 (x frame height) | Horizontal face radius. |
| face_rel_height | float | 1.33 | 0.05..4 | Vertical face radius relative to Face Radius. |
| face_rotate | float | 0 | -180..180 deg | Face ellipse rotation. |
| show_face_widget | bool | false | bool | Stored overlay toggle; no pixel effect. |
| pore_size | float | 0.01 | 0..0.5 | Detail retention mix = clamp(Pore Size * 20, 0, 0.8). |
| blur_amount | float | 0.056 | 0..4 (x frame dimension) | Skin blur width. |
| edge_threshold | float | 0.1 | 0..2 | Max RGB difference for a blur tap to be accepted. |
| soften_shadows | float | 0.2 | -1..1 | Positive lifts shadows, negative deepens them. |
| shadow_thresh | float | 0.6 | 0..1 | Shadow luma threshold. |
| reduce_shine | float | 0 | 0..1 | Darkens bright shine regions by up to 50% x value. |
| shine_saturation | float | 1 | 0..4 | Saturation scale inside shine regions. |
| shine_thresh | float | 0.9 | 0..1 | Shine luma threshold. |
| hue_shift | float | 0 | -1..1 (revolutions) | Hue rotation. |
| saturation | float | 1.1 | -2..8 | Saturation scale. |
| brightness | float | 1 | 0..4 | Brightness scale. |
| tint | color | #ffffff | 0..4 per channel | Tint multiplier. |
| soft_focus | float | 0 | 0..4 (x frame dimension) | Soft-focus blur width; mix = clamp(soft_focus*4, 0, 0.85) inside matte. |
| glow_brightness | float | 0.1 | 0..4 | Skin glow strength. |
| glow_color | color | #ffffff | 0..4 per channel | Glow color multiplier. |
| glow_threshold | float | 0.2 | 0..4 | Blurred luma threshold for glow. |
| glow_width | float | 0.1 | 0..4 (x frame dimension) | Glow blur width. |
| mix_with_source | float | 0 | 0..1 | 0 = result, 1 = original source. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Alpha/opacity model. |

## Inputs
| Name | Role | Required | Description |
| --- | --- | --- | --- |
| source | source | implicit | Premultiplied RGBA8 layer to process. |
| matte | matte | no | Optional garbage matte (`--effect-input matte=<image>`), multiplied with the internal skin matte or used alone when skin detection is off. |

## Presets
| Preset | Description |
| --- | --- |
| documented_defaults | All documented Sapphire defaults. |
| gentle_skin | Smaller blur, more pore retention, lighter glow and softening. |
| glamour_smooth | Stronger smoothing, soft focus and glow. |
| younger_look | Lifts shadows, reduces shine, boosts shine saturation. |
| dramatic_contrast | Negative Soften Shadows deepens shadows; richer saturation and glow. |
| face_only | Suppress BG on with a centered face ellipse. |
| warm_glow | Warm glow color, hue shift 0.01, saturation 1.2, warm tint #ffeedd. |
| matte_only_skin | Show = Skin Detect Matte preview. |
| uniform_soft_beauty | Skin detection off, applies the pipeline uniformly. |
| premult_fast | As Premult opacity, moderate blur and glow. |
| all_opaque_clean | All Opaque fast path, neutral color. |

## Caps, approximations and fuel
- Documented "0 or greater"/"any" ranges are capped to finite manifest bounds: Luma/Chroma Range 0..2, Post Blur/Blur Matte 0..8 px, Face Radius 0.01..2, Face Rel Height 0.05..4, Face Rotate -180..180 deg, Pore Size 0..0.5, Blur/Soft Focus/Glow Width 0..4 (frame fractions, modeled like Sapphire Blur's Blur Amount), Edge Threshold 0..2, Shadow/Shine Threshold 0..1, Reduce Shine 0..1, Shine Saturation 0..4, Hue Shift -1..1 rev, Saturation -2..8, Brightness/Tint/Glow controls 0..4, Mix With Source 0..1.
- Public docs do not publish Beauty's internal formulas. The skin detector distance metric, clip remap, cross-shaped matte blurs, pore-size retention mix, shared soft-focus/glow blur, glow extraction from blurred highlights, shine darkening amount (50% x Reduce Shine), face-region geometry and opacity/alpha handling are clean-room definitions. Soft Focus and Glow Width share one blur (width = max of both). Blur/matte/glow taps are nearest whole-pixel rounded offsets, not bilinear. Show Color Helper and Show Face Widget are parity-only toggles.
- **Fuel / passes:** 5 `rgba32f` passes + shader (6 of 8). `matte_p`: 1 skin sample (3 nearest reads) or 5 with Post Blur > 0.02 px, plus 1 matte read (or 3 for Luma) or 5 with Blur Matte > 0.02 px only when a matte input exists. `bh`: 5 iterations x (1 matte + 4 source reads, skipped when kernel x matte weight is 0) = at most 25 reads. `bv`: 5 x 5 pass reads = at most 25. `fx_h`: 5 x 4 source reads when active and radius >= 0.5 px, else 4 reads; `fx_v`: 5 x 4 pass reads when active and radius >= 0.5 px, else 4 reads. Shader: 3 matte taps, 3 blur taps, 3 fx taps, 4 source channels. Cost is independent of Blur Amount / Glow Width.
