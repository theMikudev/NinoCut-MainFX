# Finisher

NinoCut MainFX effect `com.themikudev.mainfx.universe_finisher` - clean-room remake of Maxon / Red Giant **Universe - Finisher** (Universe | Color, catalog `fx-rg-universe-finisher`). Output: source-sized premultiplied `rgba8`.

Written from the public research notes (`research/parts/redgiant_u02.md`); no Red Giant code, binaries or presets were used. Maxon documents only the seven controls qualitatively, three filter names (Broadway, Florence, Victoria) and 16 looks as a bank; every formula, look table, default and range here is an explicit clean-room choice.

## Behavior

Processing is applied to straight (un-premultiplied) RGB, then re-premultiplied by the original alpha. Transparent pixels pass through as transparent black.

1. **Filter look.** If Filter is not None and Filter Strength > 0, the pixel is transformed by the selected look: per-channel tint gains + lift, gamma, contrast around 0.5, then luminance-based saturation. The look result is mixed with the input by Filter Strength. Filter does not reset or modify any manual slider.
2. **Exposure.** Linear gain `2^exposure` (stops); clamps to [0,1]. Positive overexposes/bleaches, negative underexposes.
3. **Enhanced Contrast.** Per-channel S-curve active only outside the middle: for channel `v`, dark weight `d = clamp(1 - 2v, 0, 1)` and light weight `l = clamp(2v - 1, 0, 1)`; `v' = v - k*0.30*d^2*v + k*0.35*l^2*(1-v)` with `k = enhanced_contrast/100`. Exactly neutral at `v = 0.5`, deepens darker pixels and lifts lighter pixels while leaving midtones alone.
4. **Contrast.** `(v - 0.5) * (1 + contrast/100) + 0.5`: -100 gives flat mid-gray, 0 neutral, +100 doubles separation around 0.5.
5. **Saturation.** Luminance `Y = 0.2126R + 0.7152G + 0.0722B`; `v' = Y + (v - Y) * (1 + saturation/100)`. -100 grayscale, 0 neutral, +100 doubles saturation.
6. **Detail.** Two named `rgba32f` passes blur the image with a 5-tap Gaussian separable kernel ([1,4,6,4,1]/16 horizontal then vertical). Positive Detail adds `detail * 1.6 * (sharp - blurred)`; negative Detail moves fully toward the blurred image at -100. 0 bypasses blur sampling. Pixels with zero alpha skip detail.

Default values are neutral (all manual sliders 0, Filter None) so applying the effect with defaults is an identity. Use presets for one-click finishing.

## Filter bank (16 looks)

Only Broadway, Florence and Victoria are named in public documentation. The remaining 13 names and all look parameters are clean-room substitutes for the undocumented vendor bank:

| # | Filter | Character | Tint RGB | Lift | Gamma | Sat | Con |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | None | Bypass | 1.00, 1.00, 1.00 | 0.000 | 1.00 | 1.00 | 1.00 |
| 1 | Broadway | Warm, saturated, contrasty | 1.12, 0.96, 0.86 | 0.015 | 1.02 | 1.18 | 1.12 |
| 2 | Florence | Warm golden lift | 1.08, 1.00, 0.84 | 0.025 | 1.03 | 1.08 | 1.04 |
| 3 | Victoria | Cool, slightly muted | 0.92, 0.98, 1.06 | 0.020 | 0.98 | 0.86 | 1.08 |
| 4 | Cinema Teal | Teal-leaning film | 1.06, 0.98, 0.94 | 0.000 | 1.03 | 0.95 | 1.12 |
| 5 | Golden Hour | Warm sunset glow | 1.14, 1.02, 0.82 | 0.020 | 1.04 | 1.12 | 1.05 |
| 6 | Arctic | Cool crisp blue | 0.88, 0.98, 1.12 | 0.020 | 0.96 | 0.92 | 1.10 |
| 7 | Velvet | Magenta softness | 1.08, 0.92, 1.02 | 0.030 | 1.04 | 1.05 | 1.02 |
| 8 | Noir | High-contrast monochrome | 1.00, 1.00, 1.00 | 0.010 | 1.05 | 0.00 | 1.22 |
| 9 | Faded Film | Lifted, muted stock | 1.03, 1.02, 0.97 | 0.075 | 0.95 | 0.78 | 0.90 |
| 10 | Punch | Saturated vivid pop | 1.03, 1.01, 0.99 | 0.000 | 1.08 | 1.25 | 1.18 |
| 11 | Pastel | Soft lifted low-contrast | 1.04, 1.02, 1.03 | 0.080 | 0.95 | 0.82 | 0.94 |
| 12 | Autumn | Warm amber browns | 1.14, 0.98, 0.80 | 0.020 | 1.03 | 1.05 | 1.06 |
| 13 | Emerald | Green-tinted | 0.90, 1.08, 0.94 | 0.010 | 1.01 | 1.04 | 1.05 |
| 14 | Rose | Rosy warm | 1.10, 0.94, 1.01 | 0.025 | 1.00 | 1.06 | 1.03 |
| 15 | Cyber | Blue-violet vivid | 0.90, 0.96, 1.16 | 0.000 | 1.06 | 1.22 | 1.15 |
| 16 | Coastal | Cool airy lift | 0.94, 1.03, 1.05 | 0.030 | 0.99 | 0.92 | 1.02 |

Look pipeline: `pow(clamp(c*gain + lift, 0, 1), 1/gamma)`, then contrast `(c-0.5)*con+0.5`, then saturation around Rec.709 luma, then mix by Filter Strength.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| filter | enum | None | None + 16 looks | Quick Look | Preset look applied independently of manual sliders. |
| filter_strength | float | 100 | 0..100 % | Quick Look | Blend amount of the selected look; 0 = no filter. |
| enhanced_contrast | float | 0 | 0..100 % | Tone | Deepens darks/lifts lights only; leaves midtones untouched. |
| contrast | float | 0 | -100..100 | Tone | Overall contrast around 0.5. |
| exposure | float | 0 | -3..3 stops | Tone | Scene brightness. |
| saturation | float | 0 | -100..100 | Color | -100 grayscale, +100 double saturation. |
| detail | float | 0 | -100..100 | Detail | Positive sharpens, negative softens, 0 bypasses. |

No extra inputs; the effect processes the source only.

## Presets

| Preset | Look |
| --- | --- |
| `neutral_identity` | All manual controls neutral, Filter None, strength 0. |
| `dslr_clean` | Enhanced Contrast 35, Contrast 12, Exposure +0.15, Saturation 8, Detail 35. |
| `broadway` | Broadway 100%, Detail 12. |
| `florence` | Florence 100%, Enhanced Contrast 15, Detail 8. |
| `victoria` | Victoria 100%, Enhanced Contrast 18, Detail 8. |
| `faded_film` | Faded Film 85%, Detail -10, Saturation -10. |
| `noir_punch` | Noir 100%, Enhanced Contrast 35, Contrast 10, Detail 30. |
| `cinematic_teal` | Cinema Teal 90%, Enhanced Contrast 30, Contrast 5, Exposure -0.1, Detail 25. |
| `portrait_pastel` | Pastel 75%, Enhanced Contrast 12, Exposure +0.15, Detail -20. |

## Clean-room approximations and fuel

- Documented by Maxon: Enhanced Contrast (lights/darks only), Contrast, Exposure, Saturation, Detail (-100..100), Filter (16 looks, examples Broadway/Florence/Victoria) and Filter Strength (0 = no filter), plus that selecting a filter does not alter other controls. No formulas, ranges, defaults, look list beyond three names, or color-space/bit-depth details are published.
- Clean-room choices: the 13 additional look names and all 16 look tables, neutral defaults, -3..3 stop exposure, -100..100 contrast/saturation/detail ranges, Rec.709 luma, two-pass 5-tap Gaussian blur, 1.6x sharpening gain and the enhanced-contrast S-curve.
- Fuel: two fixed 5-tap separable blur passes (10 taps per pixel each pass) + one final shader. Filter stage runs only when a look is selected and strength > 0; exposure/enhanced contrast/contrast/saturation/detail blocks early-out at neutral. Detail samples the blur pass only when nonzero; blur passes always run for simplicity.
