# Selective Color

NinoCut MainFX effect `com.themikudev.mainfx.selective_color` (After Effects 27.0.1 Color Correction, catalog `fx-native-selective-color`).

## After Effects reference
Selective Color performs the selective color correction technique used by scanners and separation programs: it changes the amount of process colors (cyan, magenta, yellow, black) in each primary color component of an image without affecting the other primary colors, for example reducing cyan in the green component while leaving cyan in the blue component unchanged. It works in CMYK process colors even on RGB images and exists mainly for fidelity with Photoshop Selective Color adjustment layers.

Adobe documents: **Method** = `Relative` (changes the existing amount by its percentage of the total: adding 10% to 50% magenta adds 5%, giving 55%; cannot adjust pure specular white because it contains no color components) or `Absolute` (adds in absolute values: adding 10% to 50% magenta gives 60%); **Colors** (selects the color range being affected; the consulted source does not enumerate the menu options); **Cyan, Magenta, Yellow, Black** adjustments in percentages; and **Details** as an alternate UI. Adobe notes that a pixel is adjusted according to how close its color lies to the Colors menu options — e.g. 50% magenta sits midway between white and pure magenta and receives a proportionate mix of the corrections defined for those two colors. Defaults, numeric bounds, alpha handling and exact formulas are undocumented.

## NinoCut approximation and formulas
All math is on straight RGB; alpha is preserved and RGB is re-premultiplied for RGBA8 output. NinoCut uses the nine standard Photoshop/AE color ranges (the consulted AE docs do not enumerate them): `Reds, Yellows, Greens, Cyans, Blues, Magentas, Whites, Neutrals, Blacks`, and one set of CMYK sliders applied to the chosen `colors` range. This is equivalent to a full nine-range Selective Color where only the selected range has non-zero corrections.

### Color-range weight (membership)
Convert the pixel to HSL (`h` hue 0..1 = degrees/360, `s` HSL saturation 0..1, `l` HSL lightness 0..1).
- Tone shares: `w_white = smoothstep(0.55, 1.0, l)`, `w_black = 1 - smoothstep(0.0, 0.5, l)`, `rem = max(0, 1 - w_white - w_black)`.
- Chromatic vs neutral: `chroma_share = rem * s`, `w_neutral = rem * (1 - s)`.
- Six chromatic bands (centers 0, 1/6, 2/6, 3/6, 4/6, 5/6 = 0, 60, 120, 180, 240, 300 degrees): triangular band weight `band(h, c) = max(0, 1 - hue_dist(h, c) * 6)` where `hue_dist` is circular in 0..0.5. Each band weight is `chroma_share * band(h, c)`; the six bands sum to `chroma_share`.
- `w_sel` is the weight of the chosen `colors` range; all other ranges have weight 0, so pixels outside the selected range are untouched.
- This reproduces Adobe's documented example qualitatively: pure magenta (L = 0.5) has weight 1 in Magentas, white has weight 1 in Whites, and 50% tinted magenta (#ff80ff, L = 0.75) gets about 0.58 Magentas + 0.42 Whites (a proportionate blend of the two ranges). The exact tone thresholds are NinoCut choices because Adobe does not document its membership curves.

### CMYK adjustment
1. RGB to CMYK ink amounts: `K = 1 - max(R,G,B)`; `C = (1 - R - K)/(1 - K)`, `M = (1 - G - K)/(1 - K)`, `Y = (1 - B - K)/(1 - K)` (denominator clamped to >= 0.00001 so black gives C = M = Y = 0), all clamped 0..1.
2. Sliders: `adj_c = cyan/100`, `adj_m = magenta/100`, `adj_y = yellow/100`, `adj_k = black/100`, each -100..100%. Let `w = w_sel`.
3. **Relative**: `ink' = clamp(ink * (1 + adj * w), 0, 1)` for C, M, Y and K. Adding 10% to 50% gives 55%; pure white (C=M=Y=K=0) stays unchanged in Relative mode.
4. **Absolute**: `ink' = clamp(ink + adj * w, 0, 1)`. Adding 10% to 50% gives 60%.
5. CMYK to RGB: `R = (1 - C')*(1 - K')`, `G = (1 - M')*(1 - K')`, `B = (1 - Y')*(1 - K')`.

Because the adjustment is scaled by `w_sel`, reducing cyan with `colors = Greens` leaves cyan in blues and all other ranges unchanged, matching the documented behavior.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| method | enum | "Relative" | Relative, Absolute | Relative scales existing ink amounts by the percentage (adding 10% to 50% magenta gives 55%); Absolute adds the percentage directly (adding 10% to 50% gives 60%). |
| colors | enum | "Reds" | Reds, Yellows, Greens, Cyans, Blues, Magentas, Whites, Neutrals, Blacks | Color range whose CMYK balance is adjusted: six chromatic hue ranges plus Whites, Neutrals and Blacks. |
| cyan | float | 0 | -100..100 (percent) | Cyan ink adjustment for the selected Colors range; positive adds cyan (reduces red), negative removes it. |
| magenta | float | 0 | -100..100 (percent) | Magenta ink adjustment for the selected Colors range; positive adds magenta (reduces green). |
| yellow | float | 0 | -100..100 (percent) | Yellow ink adjustment for the selected Colors range; positive adds yellow (reduces blue). |
| black | float | 0 | -100..100 (percent) | Black ink adjustment for the selected Colors range; positive adds black (darkens). |

## Presets
| Preset | Description |
| --- | --- |
| less_cyan_greens | Reduces cyan ink in Greens (Relative -30%) without touching cyan in blues. |
| warmer_reds | Warmer reds: less cyan and magenta, more yellow (Relative). |
| cooler_blues | Cooler blues: more cyan, slightly less magenta (Relative). |
| yellow_yellows | Stronger yellows: more yellow, slightly less magenta (Relative). |
| absolute_whites_black | Adds 15% black ink to Whites using Absolute (Relative cannot change pure white). |
| lift_blacks | Removes 25% black ink from Blacks using Absolute (lightens shadows). |
| neutral_warmth | Warms neutrals: more magenta, less yellow (Relative). |
| magenta_pop | Boosts Magentas with more magenta ink and less cyan (Relative). |

## Notes and limits
- NinoCut defaults (Adobe defaults undocumented): Method Relative, Colors Reds, all four sliders 0 (identity).
- Single selected color range per instance; use multiple instances for several ranges.
- Ranges are RGB/HSL approximations of Photoshop/AE separation ranges, not device CMYK profiles; no color management is applied.
- Single pass, no loops or inputs; negligible fuel cost per pixel.

## Build

~~~pwsh
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/selective_color' --check --json
& 'D:/fx/ninocut-sdk-v1.5.1/plugin-sdk/Build.exe' --dir 'D:/fx/NinoCut-MainFX/plugins/selective_color' --json
~~~

License MIT. Original NinoCut DSL v3 implementation.
