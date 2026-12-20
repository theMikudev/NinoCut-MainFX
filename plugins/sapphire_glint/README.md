# Glint

Clean-room NinoCut MainFX v3 implementation of the Boris FX Sapphire 2027 **Glint** effect (plug-in identifier `S_Glint`, Sapphire Glints & Glares / Lighting). Built from the public controls and behavior in `research/parts/third_sapphire.md`. No Sapphire code or assets were copied; the star-gather kernel is an original clean-room approximation.

## Behavior

Generates star-shaped glints wherever the source is brighter than a threshold. Source highlights above the threshold are extracted, optionally matted, smoothed, then each pixel gathers star light from a soft center bloom and four ray axes (horizontal, vertical, two diagonals). Each axis has its own Size and Brightness, and Size Red/Green/Blue scale the ray length per RGB channel so colors fan out along rays. Glints are color graded and added onto the source-over-background base. Best on dark images with a few bright spots.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| brightness | float | 1 | 0..20 | Scales all glint brightness; 0 disables the gather. |
| hue_shift | float | 0 | -1..1 | Hue rotation in revolutions. |
| scale_colors | color | #ffffff | color | RGB multiplier on gathered glints. |
| brightness_x | float | 1 | 0..16 | Horizontal ray brightness. |
| brightness_y | float | 1 | 0..16 | Vertical ray brightness. |
| brightness_diag1 | float | 1 | 0..16 | Top-left to bottom-right ray brightness. |
| brightness_diag2 | float | 1 | 0..16 | Top-right to bottom-left ray brightness. |
| threshold | float | 0.7 | 0..4 | Highlight generation threshold. |
| threshold_add_color | color | #000000 | color | Extra per-color threshold (dot product). |
| threshold_blur | float | 0.0896 | 0..1 | Widens/smooths threshold ramp and cross-blur radius. |
| size | float | 2 | 0..8 | Scales all glint rays; 0 still keeps the center bloom. |
| size_x | float | 1 | 0..8 | Horizontal ray length scale. |
| size_y | float | 1 | 0..8 | Vertical ray length scale. |
| size_diag1 | float | 0.75 | 0..8 | Top-left to bottom-right ray length scale. |
| size_diag2 | float | 0.75 | 0..8 | Top-right to bottom-left ray length scale. |
| size_red | float | 0.5 | 0..8 | Red-component ray length. |
| size_green | float | 1 | 0..8 | Green-component ray length. |
| size_blue | float | 1.5 | 0..8 | Blue-component ray length. |
| blur_glint | float | 0 | 0..1 | Blurs glints before combining. |
| affect_alpha | float | 1 | 0..4 | Adds glint opacity to output alpha. |
| glint_from_alpha | float | 0 | 0..1 | Mix between RGB highlights and alpha-generated grayscale glint. |
| glint_under_source | float | 0 | 0..1 | Composite source over glints. |
| source_opacity | float | 1 | 0..1 | Source layer opacity when compositing. |
| bg_brightness | float | 1 | 0..4 | Scales supplied background brightness. |
| invert_matte | bool | false | bool | Invert supplied matte. |
| matte_type | enum | Luma | Luma, Color, Alpha | How the matte input scales source before glint generation. |
| expand_borders | bool | false | bool | Approximate transparent padding (same output size). |
| opacity | enum | Normal | All Opaque, Normal, As Premult | Opacity handling. |
| swap_diagonals | bool | false | bool | Swaps diagonal sizes/brightnesses relative to the axes. |

Optional inputs: **background** (role image; clip combined with glints; if absent, background is transparent and the source is combined with glints), **matte** (role matte; scales the source before glints are generated).

## Clean-room formulas and approximations

- **Pass 1 `gt_prep` (highlight extraction):** same threshold model as the suite's clean-room Glow/Glare: brightness = max source channel (straight in Normal, premultiplied/clamped in As Premult/All Opaque), effective threshold = `Threshold + max(0, dot(evalRGB, ThresholdAddColor))`, weight `w = clamp((brightness - te + 0.15*TB) / max(1 - te + 0.3*TB, 0.001), 0, 1)` softened by smoothstep mixed with Threshold Blur `TB`. RGB glint source = `clamp(RGB) * matteFactor * w`. Alpha source thresholds source alpha the same way (Threshold Add Color contributes its channel average) and multiplies by matte brightness; RGB and alpha sources are mixed by Glint From Alpha. Output clamped 0..2.
- **Matte:** active only when matte input is available and not all-zero. Invert Matte maps RGB to `clamp(matteAlpha - matteRGB)`, alpha to `1 - matteAlpha`. Luma factor = Rec.709 luminance of matte RGB; Alpha factor = matte alpha; Color factor = matte RGB per channel. Applied to the source before glints are generated; never clips the resulting glints.
- **Pass 2 `gt_soft`:** 5-tap cross smoothing `0.36*center + 0.16*(4 neighbours)` at radius `clamp(0.5 + 9*Threshold Blur + 14*Blur Glint, 0.5, 32)` px.
- **Pass 3 `gt_gather` (29 sample points):** core = 1 center tap (weight 0.6) + 4 taps at radius `max(1.5, min(w,h)*0.004)` px (weight 0.1 each), independent of Size. Rays: 4 axes (horizontal 0°, diag1 45° top-left to bottom-right, vertical 90°, diag2 135° top-right to bottom-left). Axis base length `L_axis = min(w,h) * 0.045 * Size * axisSize` px; per channel c the distance is scaled by Size Red/Green/Blue (`L = L_axis * Size_c`). For each axis and each of the two directions, two radial taps are sampled at `0.45*L` (weight 0.9) and `1.0*L` (weight 0.55); total axis weight = `0.5 * axisBrightness`. Sum across all axes and signs gives gathered RGB. Size 0 removes the rays but keeps the center bloom, matching the documented "zero glint size still enhances bright areas".
- **Swap Diagonals:** clean-room swaps size_diag1 <-> size_diag2 and brightness_diag1 <-> brightness_diag2 on the diagonal axes. The official control flips glints vertically for consistency; swapping the diagonal parameters is the closest behavior with fixed axis geometry.
- **Grade:** gathered light -> Scale Colors -> Hue Shift via YIQ rotation by `2*pi*Hue Shift` -> Brightness -> clamp negative to 0. (Glint has no Saturation control.)
- **Composite:** source layer RGB = clamp(premult RGB)*Source Opacity, layer alpha = source alpha*Source Opacity (All Opaque uses alpha 1). Background sampled from optional input, multiplied by Bg Brightness (absent or all-zero falls back to transparent). Base = source layer over background; glints are added: `base + glint`. Glint Under Source mixes toward `sourceLayer + (background + glint)*(1 - sourceAlphaLayer)`. Glint alpha = clamp(max(glint RGB)*Affect Alpha, 0, 1); output alpha = baseAlpha + glintAlpha*(1 - baseAlpha), forced to 1 for All Opaque; final RGB clamped to `[0, outputAlpha]`.
- **Caps and approximations:** Brightness 0..20, ray brightness 0..16, Size 0..8 (axis and channel sizes 0..8), Threshold 0..4, Threshold Blur 0..1, Blur Glint 0..1, Affect Alpha 0..4, Source Opacity 0..1, Bg Brightness 0..4. Rays are two radial taps per side and axis (not a continuous full-length profile), so a point highlight produces elongated four-axis glint lobes with near/far weighting; real Sapphire glints have smooth long ray profiles from its style definitions, which are not public. Expand Borders approximates transparent padding via zero outside-frame pass reads and keeps output dimensions. Host UI controls (preset browser, Mocha, OCIO, Show Size widget) are outside this plugin.
- **Fuel:** 3 passes + final shader (4 of max 8 passes). `gt_prep` uses 4 matte nearest taps; `gt_soft` uses 15 bilinear highlight samples (5 taps x RGB); `gt_gather` uses 4 core x 3 + 4 axes x 2 directions x 2 radial taps x 3 channels = 60 bilinear highlight samples and early-outs when Brightness is 0. This matches the suite's existing light-ray/glow class of kernels; work is bounded and fits the host budget (200M + 1024 per pixel, capped at 2B).

## Presets

- **documented_defaults** - Documented Sapphire defaults.
- **classic_star** - Brighter classic four-axis star.
- **anamorphic_streak** - Horizontal cool-blue streak glint.
- **cool_diamond** - Blue-white diamond glint with longer diagonals.
- **warm_star** - Warm star with long red and short blue rays.
- **soft_bloom_glint** - Smaller softened glints.
- **subtle_sparkle** - Restrained sparkle with swapped diagonals.
- **alpha_glints** - Grayscale glints from source alpha.

## CLI example

```pwsh
ninocut render start project.json --output out/glint.png --frame 0 ^
  --effect-plugin com.themikudev.mainfx.sapphire_glint --effect-preset classic_star ^
  --effect-input background=back.png --effect-input matte=matte.png ^
  --session-id <ID> --json
```

## Build

```pwsh
Build.exe --dir . --check --json
Build.exe --dir . --out ..\..\..\ninocut-fx-test\wave8\sapphire_glint\plugin.wasm --no-package --json
```

SDK: NinoCut plugin SDK 1.8.0 (manifest `ninocut.plugin/v3`, ABI `ninocut.effect/v2`). License: MIT.
