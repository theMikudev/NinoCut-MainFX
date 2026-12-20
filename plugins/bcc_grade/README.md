# BCC+ Grade

NinoCut MainFX effect `com.themikudev.mainfx.bcc_grade` - clean-room v3 implementation of **BCC+ Grade** (Boris FX Continuum 2027, category *BCC Color & Tone*; `https://borisfx.com/documentation/continuum/bcc-grade/`). No vendor code was used.

Independent fine tuning of color, saturation and the look of an image's shadows, midtones and highlights, with a Master group, three tonal groups, flash, diagnostic mask views, Mix with Original and optional matte.

## Documented controls mapped
| Documented control | Group | Implementation |
| --- | --- | --- |
| View (Output / Shadows / Midtones / Highlights) | Effect Controls | `view`: Output renders the graded image; Shadows/Midtones/Highlights render diagnostic grayscale tonal weight masks derived from source Rec.709 luma. |
| Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue | Master | `master_*` parameters applied to the full image in YIQ/RGB. |
| Flash Amount, Flash Color | Master | `flash_amount` blends the master result toward `flash_color` (lowers contrast with a color filter). |
| Position, Range + Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue | Shadows | `shadows_*` parameters applied inside the shadow weight mask. |
| same 12 controls | Midtones | `midtones_*` parameters applied inside a symmetric midtone weight mask. |
| same 12 controls | Highlights | `highlights_*` parameters applied inside the highlight weight mask. |
| Mix with Original | Effect Controls | `mix_with_original`: 0 = graded, 100 = original. |
| GPU Rendering | Effect Controls | `gpu_rendering` compatibility enum (Default, 16 Bit Float, 32 Bit Float, Disabled); NinoCut always computes f32 so it does not change output. |
| — (suite stand-in for Pixel Chooser) | Matte | `use_matte` + optional `matte` input; white = grade, black = original. |

Boris FX documents the control names, modes and wording but not numeric defaults, ranges or internal formulas. Defaults, ranges, presets and formulas below are clean-room choices. Mocha, Pixel Chooser, Compare Mode and Beat Reactor are host UI features and not part of this shader.

## Parameters
| Name | Type | Default | Range / Options | Group | Description |
| --- | --- | --- | --- | --- | --- |
| view | enum | Output | Output, Shadows, Midtones, Highlights | Effect Controls | Output shows the graded image; Shadows, Midtones and Highlights show grayscale tonal weight masks computed from source Rec.709 luma. |
| master_hue | float | 0 | -180..180 (degrees) | Master | Rotates the hue of the whole image (YIQ rotation; 0 = unchanged). |
| master_saturation | float | 0 | -100..100 (percent) | Master | Adjusts master saturation: positive saturates, negative desaturates. |
| master_brightness | float | 0 | -100..100 (percent) | Master | Brightens (positive) or darkens (negative) the image by up to +/-0.5. |
| master_contrast | float | 0 | -100..100 (percent) | Master | Increases (positive) or decreases (negative) contrast around 0.5. |
| master_gamma | float | 0 | -100..100 (percent) | Master | Lightens (positive) or darkens (negative) midtones while pinning black and white. |
| master_temperature | float | 0 | -100..100 (percent) | Master | Warms (negative = redder) or cools (positive = bluer) the image. |
| master_cyan_magenta | float | 0 | -100..100 (percent) | Master | Shifts the image toward cyan (negative) or magenta (positive). |
| master_red | float | 0 | -100..100 (percent) | Master | Adds (positive) or subtracts (negative) red. |
| master_green | float | 0 | -100..100 (percent) | Master | Adds (positive) or subtracts (negative) green. |
| master_blue | float | 0 | -100..100 (percent) | Master | Adds (positive) or subtracts (negative) blue. |
| flash_amount | float | 0 | 0..100 (percent) | Master | Blends the graded result toward Flash Color to lower contrast with a color filter; 0 = none, 100 = solid Flash Color. |
| flash_color | color | #ffffff | color | Master | Color used by Flash Amount to lower image contrast (documented as a standard color picker). |
| shadows_position | float | 25 | 0..100 (percent) | Shadows | Selects the shadow values to be adjusted: shadow weight is 1 at or below this luma (0..100%) and fades to 0 over Range above it. |
| shadows_range | float | 50 | 0..100 (percent) | Shadows | Controls how wide the fade is beyond Position; higher Range considers more values as shadows. |
| shadows_hue | float | 0 | -180..180 (degrees) | Shadows | Rotates the hue of the shadows (YIQ rotation; 0 = unchanged). |
| shadows_saturation | float | 0 | -100..100 (percent) | Shadows | Adjusts saturation of the shadows: positive saturates, negative desaturates. |
| shadows_brightness | float | 0 | -100..100 (percent) | Shadows | Brightens (positive) or darkens (negative) the shadows by up to +/-0.5. |
| shadows_contrast | float | 0 | -100..100 (percent) | Shadows | Increases (positive) or decreases (negative) contrast of the shadows around 0.5. |
| shadows_gamma | float | 0 | -100..100 (percent) | Shadows | Lightens (positive) or darkens (negative) the shadows midtones while pinning black and white. |
| shadows_temperature | float | 0 | -100..100 (percent) | Shadows | Warms (negative = redder) or cools (positive = bluer) the shadows. |
| shadows_cyan_magenta | float | 0 | -100..100 (percent) | Shadows | Shifts the shadows toward cyan (negative) or magenta (positive). |
| shadows_red | float | 0 | -100..100 (percent) | Shadows | Adds (positive) or subtracts (negative) red from the shadows. |
| shadows_green | float | 0 | -100..100 (percent) | Shadows | Adds (positive) or subtracts (negative) green from the shadows. |
| shadows_blue | float | 0 | -100..100 (percent) | Shadows | Adds (positive) or subtracts (negative) blue from the shadows. |
| midtones_position | float | 50 | 0..100 (percent) | Midtones | Selects the center midtone luma (0..100%) of the symmetric midtone weight window. |
| midtones_range | float | 50 | 0..100 (percent) | Midtones | Half-width of the midtone weight window around Position; higher Range considers more values as midtones. |
| midtones_hue | float | 0 | -180..180 (degrees) | Midtones | Rotates the hue of the midtones (YIQ rotation; 0 = unchanged). |
| midtones_saturation | float | 0 | -100..100 (percent) | Midtones | Adjusts saturation of the midtones: positive saturates, negative desaturates. |
| midtones_brightness | float | 0 | -100..100 (percent) | Midtones | Brightens (positive) or darkens (negative) the midtones by up to +/-0.5. |
| midtones_contrast | float | 0 | -100..100 (percent) | Midtones | Increases (positive) or decreases (negative) contrast of the midtones around 0.5. |
| midtones_gamma | float | 0 | -100..100 (percent) | Midtones | Lightens (positive) or darkens (negative) the midtones midtones while pinning black and white. |
| midtones_temperature | float | 0 | -100..100 (percent) | Midtones | Warms (negative = redder) or cools (positive = bluer) the midtones. |
| midtones_cyan_magenta | float | 0 | -100..100 (percent) | Midtones | Shifts the midtones toward cyan (negative) or magenta (positive). |
| midtones_red | float | 0 | -100..100 (percent) | Midtones | Adds (positive) or subtracts (negative) red from the midtones. |
| midtones_green | float | 0 | -100..100 (percent) | Midtones | Adds (positive) or subtracts (negative) green from the midtones. |
| midtones_blue | float | 0 | -100..100 (percent) | Midtones | Adds (positive) or subtracts (negative) blue from the midtones. |
| highlights_position | float | 75 | 0..100 (percent) | Highlights | Selects the highlight values to be adjusted: highlight weight is 1 at or above this luma (0..100%) and fades to 0 over Range below it. |
| highlights_range | float | 50 | 0..100 (percent) | Highlights | Controls how wide the fade is beyond Position; higher Range considers more values as highlights. |
| highlights_hue | float | 0 | -180..180 (degrees) | Highlights | Rotates the hue of the highlights (YIQ rotation; 0 = unchanged). |
| highlights_saturation | float | 0 | -100..100 (percent) | Highlights | Adjusts saturation of the highlights: positive saturates, negative desaturates. |
| highlights_brightness | float | 0 | -100..100 (percent) | Highlights | Brightens (positive) or darkens (negative) the highlights by up to +/-0.5. |
| highlights_contrast | float | 0 | -100..100 (percent) | Highlights | Increases (positive) or decreases (negative) contrast of the highlights around 0.5. |
| highlights_gamma | float | 0 | -100..100 (percent) | Highlights | Lightens (positive) or darkens (negative) the highlights midtones while pinning black and white. |
| highlights_temperature | float | 0 | -100..100 (percent) | Highlights | Warms (negative = redder) or cools (positive = bluer) the highlights. |
| highlights_cyan_magenta | float | 0 | -100..100 (percent) | Highlights | Shifts the highlights toward cyan (negative) or magenta (positive). |
| highlights_red | float | 0 | -100..100 (percent) | Highlights | Adds (positive) or subtracts (negative) red from the highlights. |
| highlights_green | float | 0 | -100..100 (percent) | Highlights | Adds (positive) or subtracts (negative) green from the highlights. |
| highlights_blue | float | 0 | -100..100 (percent) | Highlights | Adds (positive) or subtracts (negative) blue from the highlights. |
| mix_with_original | float | 0 | 0..100 (percent) | Effect Controls | Blends the graded result back toward the original source; 0 = graded, 100 = original (diagnostic mask views are not mixed). |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Effect Controls | Compatibility control matching the Continuum GPU Rendering menu; NinoCut always computes in f32, so it does not change output. |
| use_matte | bool | false | true / false | Matte | When enabled, restricts the Output view with the optional matte input (white = full grade, black = original) as a simplified stand-in for Pixel Chooser masking. |

Optional input: `matte` (role matte, not required), sampled nearest at (x, y); mask = Rec.709 luma of straight matte RGB multiplied by matte alpha. Applies to the Output view only.

## Clean-room formulas
Source straight RGB is `(R,G,B)`, source Rec.709 luma `L = 0.2126R + 0.7152G + 0.0722B`. All amounts, positions and ranges are normalized by `/100`.

### Tonal weights (from source luma L)
- **Shadows**: if `position >= 0.9999` then `w=1`; else if `range <= 0.0001` then `w = (L <= position) ? 1 : 0`; else `w = 1 - smoothstep(position, min(position+range,1), L)`.
- **Midtones**: if `range <= 0.0001` then `w = (|L-position| <= 0.0001) ? 1 : 0`; else `w = 1 - smoothstep(0, range, |L-position|)` (Range is the half-width of a symmetric window).
- **Highlights**: if `position <= 0.0001` then `w=1`; else if `range <= 0.0001` then `w = (L >= position) ? 1 : 0`; else `w = smoothstep(max(position-range,0), position, L)`.
- Defaults: Shadows Position 25%, Midtones 50%, Highlights 75%; Range 50% each.

### Group adjustment (applied per group; Master weight is always 1)
Each group has normalized inputs: `hue` in degrees `[-180,180]`, `sat,bri,con,gam,temp,cm,red,grn,blu` in `[-1,1]`.
1. **Hue** (skipped when |hue| <= 0.00001): YIQ rotation `Y=0.299R+0.587G+0.114B`, `I=0.596R-0.274G-0.322B`, `Q=0.211R-0.523G+0.312B`; `I'=I cos a - Q sin a`, `Q'=I sin a + Q cos a`; `R0=Y+0.956I'+0.621Q'`, `G0=Y-0.272I'-0.647Q'`, `B0=Y-1.106I'+1.703Q'`.
2. **Saturation**: `luma' = 0.2126R0+0.7152G0+0.0722B0`; `sf = max(1+sat, 0)`; each channel `c1 = luma' + (c0-luma')*sf`.
3. **Temperature**: `R *= 1-0.15*temp`, `G *= 1-0.02*temp`, `B *= 1+0.15*temp` (positive = cooler/bluer, negative = warmer/redder, matching the documentation).
4. **Cyan/Magenta**: `R += 0.15*cm`, `G -= 0.15*cm`, `B += 0.15*cm` (positive = magenta, negative = cyan).
5. **RGB + Brightness**: `R += 0.5*red + 0.5*bri`, `G += 0.5*grn + 0.5*bri`, `B += 0.5*blu + 0.5*bri`.
6. **Contrast**: `cf = max(1+con, 0)`; `c = (c - 0.5)*cf + 0.5`.
7. **Gamma**: `ge = 2^(-gam)`; `c = pow(clamp(c,0,1), ge)` (positive lightens midtones, black/white pinned).
8. **Tonal blending**: after computing the group candidate `c'`, each channel `out = mix(current, c', w_group)`. Order: Master, Shadows, Midtones, Highlights.
9. **Flash** (inside Master, after gamma): `c = mix(c, flash_color, flash_amount)` per channel.
10. **Mix with Original**: `out = mix(graded, source, mix_with_original)`.
11. **Matte** (Output view): `out = mix(source, out, matte_luma * matte_alpha)`.
12. **Diagnostic views**: Shadows/Midtones/Highlights output the corresponding weight as grayscale, premultiplied by source alpha; Mix, Flash and matte do not alter masks.

## Alpha, limits, performance and fuel
- Premultiplied RGBA8 input/output. Source is unpremultiplied for straight-RGB math, every stage clamps to 0..1 where needed, and the original alpha is re-applied unchanged.
- Single `shader` pass, no loops, no texture taps, no buffers/passes/state. The Master block is skipped entirely when neutral (`gm_idle`), each tonal group is skipped when its 10 adjustments are neutral or its weight is 0, hue trig is skipped at 0 degrees, and the optional matte costs 4 nearest taps only when enabled. Deterministic fuel stays well inside the host budget (base 200M + 1024 per source pixel, capped at 2B; 960x540 ~731M).
- Clean-room approximations: YIQ hue rotation, linear saturation/temperature/cyan-magenta/RGB/brightness model, contrast around 0.5, gamma exponent `2^(-gamma)`, smoothstep tonal windows, flash as a blend toward Flash Color, and grayscale weight-mask views. Vendor curve/projection details are undocumented. GPU Rendering has no effect on f32 WASM output.
- Presets:
- `neutral`: All controls neutral: identity pass-through (early-outs).
- `teal_orange`: Cinematic split: cooler cyan-leaning shadows, warmer highlights and slightly richer master contrast.
- `warm_film`: Warm vintage film grade with lifted, warm shadows and gently rolled highlights.
- `cool_cinema`: Cool blue cinematic cast with lower saturation and brighter shadows.
- `bleach_highlights`: High-contrast, desaturated highlights pushed brighter for a bleached-bypass feel.
- `flash_fade`: Warm cream flash fade with lowered contrast and saturation.
- `blue_shadows`: Deep cool shadows with added blue and contrast, slightly lifted highlights.
- `warm_skin`: Gentle skin-friendly warmth: warmer midtones, soft shadow gamma and mild saturation.
- `shadows_mask_view`: Diagnostic grayscale view of the Shadows tonal mask at default positions/ranges.
- `midtones_mask_view`: Diagnostic grayscale view of the Midtones tonal mask at default positions/ranges.
- `highlights_mask_view`: Diagnostic grayscale view of the Highlights tonal mask at default positions/ranges.
