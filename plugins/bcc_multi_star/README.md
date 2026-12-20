# BCC Multi-Star

NinoCut MainFX effect `com.themikudev.mainfx.bcc_multi_star` - a clean-room remake of Boris FX Continuum 2027 **BCC+ Multi-Star** (BCC Lights / Multi-Star family), implemented only from the public control descriptions in `research/parts/third_continuum.md`. No third-party code, binaries or presets were used.

## Behavior

BCC+ Multi-Star produces multi-point star shapes within image highlights; the shared Multi-Star documentation notes that intensity animates automatically during the dissolve variant. This standalone effect implements the 25 documented controls across 4 groups (Multi-Star, Matte, Color Correct, plus the host animation notes): the renderable Multi-Star/Matte/Color Correct controls and the shared Mix with Original are included.

1. **Matte pass.** A `rgba32f` pass computes premultiplied luminance and a smoothstep matte centered on `matte_position/100` with half-width `matte_range/200`. Position 100 isolates highlights, Position 0 isolates shadows, and Range narrows or widens the selected tonal band. The matte is stored in R/G/B.
2. **Star gather.** In the main shader, `spokes` (2..8) full lines through each pixel are rotated by `angle`. Along both directions of every line the shader samples the matte with bilinear filtering at 2 radius fractions (dense 6-8 spokes) or 3 fractions (4-5 spokes), up to 32 taps. A highlight at point H therefore deposits light along every spoke through H, forming a real multi-point star. Taps decay with distance (`(1-f)^1.15`), the center matte adds a hot core, and the accumulated energy is soft-saturated with `1 - exp(-raw * 1.25)`.
3. **Blend.** Star light is tinted by `color`, scaled by `brightness`, and composited with Add or Screen over the source. With `star_under_source` enabled the stars are placed behind the source layer instead.
4. **Color Correct.** The composite is un-premultiplied, rotated in YIQ for Hue, mixed around luma for Saturation, scaled by Temperature/Cyan-Magenta/RGB gains, then Contrast, Brightness and Gamma are applied before re-premultiplying. All defaults are neutral.
5. **Mix and early-outs.** `mix_with_original <= 0` copies the source. Star generation is skipped when Brightness or Size is zero.

### Clean-room approximations and limitations

- Boris FX does not publish defaults, ranges, formulas or presets for these controls. The matte window, 2-3 tap-per-spoke radial gather, soft saturation curve, YIQ color-correction order and all defaults/ranges are original clean-room approximations.
- Because stars are computed by gathering the thresholded highlight matte along spoke lines, stars are strongest around actual highlights and fade naturally with distance; there is no separate random seed or per-star position control (none is documented).
- The dissolve transition controls (ease in/mid/out, OSC enable, view ease curve) belong to **BCC+ Multi-Star Dissolve** and are not part of this non-transition filter. GPU Rendering is a host preference and is omitted.
- Mocha/Pixel Chooser masking and Compare Mode are shared host controls not declared here.

## Parameters

| Name | Type | Default | Range | Group | Description |
| --- | --- | --- | --- | --- | --- |
| `blend` | enum | "Screen" |   | Multi-Star Group | How star light combines with the image. Screen retains highlights; Add produces a stronger, clipped additive glow. |
| `brightness` | float | 120 | 0..400 percent | Multi-Star Group | Brightness multiplier of the generated multi-point stars; higher values strengthen the glow across highlights, 0 disables star generation. |
| `spokes` | int | 6 | 2..8  | Multi-Star Group | Number of star spokes (2..8). Each spoke is a full line through a highlight, producing 2x spokes points; denser settings use fewer radial taps. |
| `size` | float | 35 | 0..100 percent | Multi-Star Group | Overall star radius as a percentage of the short image side (radius = 0.36 * size% * min(w,h)). |
| `angle` | float | 0 | -180..180 degrees | Multi-Star Group | Rotates the star spokes around every highlight. Most visible when Spokes is greater than 1. |
| `color` | color | "#ffffff" |   | Multi-Star Group | Tint color of the generated star shapes. |
| `matte_position` | float | 70 | 0..100 percent | Matte Group | Luminance matte center. 100 extracts the brightest highlights, 0 extracts shadows; values between target midtones. |
| `matte_range` | float | 35 | 0..100 percent | Matte Group | Width of the luminance matte window (softness). Low values give a narrow range of values, high values include more of the image in the matte. |
| `star_under_source` | bool | false |   | Matte Group | When enabled, stars are composited behind the source layer so opaque regions occlude them on alpha images; off overlays stars over the source. |
| `hue` | float | 0 | -180..180 degrees | Color Correct Group | Rotates overall hue of the final composite in degrees (0 = neutral). |
| `saturation` | float | 100 | 0..200 percent | Color Correct Group | Overall color saturation of the final composite (100 = neutral, 0 = grayscale). |
| `color_brightness` | float | 100 | 0..200 percent | Color Correct Group | Overall brightness multiplier of the final composite (100 = neutral). |
| `contrast` | float | 100 | 0..200 percent | Color Correct Group | Overall contrast of the final composite around mid-gray (100 = neutral). |
| `gamma` | float | 1 | 0.1..4  | Color Correct Group | Overall gamma of the final composite (1 = neutral; values above 1 brighten midtones, below 1 deepen them). |
| `temperature` | float | 0 | -100..100  | Color Correct Group | Color temperature: negative cools by shifting toward blue, positive warms by shifting toward orange. |
| `cyan_magenta` | float | 0 | -100..100  | Color Correct Group | Cyan/Magenta balance: negative adds cyan, positive adds magenta. |
| `red` | float | 100 | 0..200 percent | Color Correct Group | Overall gain of the red channel (100 = neutral). |
| `green` | float | 100 | 0..200 percent | Color Correct Group | Overall gain of the green channel (100 = neutral). |
| `blue` | float | 100 | 0..200 percent | Color Correct Group | Overall gain of the blue channel (100 = neutral). |
| `mix_with_original` | float | 100 | 0..100 percent | Multi-Star Group | Shared Continuum blend back toward the untouched source (0 = original, 100 = fully filtered). |

## Inputs and output

- Implicit `source` RGBA8 premultiplied input only; no extra inputs are declared.
- Internal pass `ms_hl` is `rgba32f` with output dimensions; final output is `rgba8`, dimensions `same` as source.

## Presets

- `six_point_screen`: Balanced six-spoke white stars screened over real highlights.
- `add_warm_glint`: Warm golden stars added strongly to blown highlights.
- `cool_cross`: Crisp cool four-point cross glints for night highlights.
- `under_source_title`: Eight-spoke stars placed underneath opaque foreground and titles.
- `eight_spoke_gold`: Dense eight-spoke gold stars with a punchy warm grade.
- `punchy_color_grade`: Five-spoke magenta stars with a vibrant cool-shadow grade.

## Fuel and performance

Two passes: a constant-cost matte pass, then a shader with at most 32 bilinear pass taps (6-8 spokes -> 2 distances per side; 2-5 spokes -> 3 distances per side) plus 3 input taps for the source/color-correct path. No FBM, noise, buffers, state or unbounded loops. Star generation and gathering are skipped when `brightness` or `size` is zero, and Mix=0 skips both composite and color correction.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_multi_star' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_multi_star' --out 'D:\fx\ninocut-fx-test\wave12\bcc_multi_star\plugin.wasm' --no-package --json
```

MIT License.
