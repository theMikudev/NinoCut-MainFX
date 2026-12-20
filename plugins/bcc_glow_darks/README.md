# BCC+ Glow Darks

NinoCut MainFX effect `com.themikudev.mainfx.bcc_glow_darks` — a clean-room, single-effect remake of the documented Boris FX Continuum 2027 effect **BCC+ Glow Darks** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Adds glow and bloom around **dark** regions of the image. Three passes: dark-region emission extraction (`gd_prep`), separable 5-tap Gaussian blur horizontal (`gd_blur_h`) and vertical (`gd_blur_v`), then a compositing shader applying the Color Correct group, Amount, Screen blend and Mix with Original.

### Documented controls (research basis)

The official Continuum documentation page lists 20 controls/notes in 4 groups: **Effect controls** — View (Output, Matte); **The Glow Group** — Amount, Blur X, Blur Y, Blur Gang; **Color Correct Group** — Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue; **Matte Group** — Position, Range, Blur, Mix with Original, GPU Rendering (Default, 16 Bit Float, 32 Bit Float, Disabled). Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin.

### Clean-room formulas and defaults

1. **Input**: straight source RGB `(sr, sg, sb) = premultRGB / alpha` (0 when alpha = 0), clamped 0..1; `luma = 0.2126*sr + 0.7152*sg + 0.0722*sb`.
2. **Dark matte**: `pos = Position/100`, `rng = Range/100`, `soft = Blur/200`; `dark = 1 - smoothstep(max(0, pos-rng-soft), min(1, pos+rng+soft), luma)`. Dark pixels below the ramp emit the full glow; pixels above it emit nothing. Matte Blur softly widens the ramp instead of running a separate blur pass.
3. **Emission**: `emission = (0.3 + 0.7 * srcRGB) * dark` — a lifted version of the source color so even pure black regions produce a visible soft dark glow; the darkness matte is stored in alpha.
4. **Glow blur**: horizontal 5-tap Gaussian (weights `exp(-0.5*k^2)`, `k=-2..2`, offsets `k * BlurX/2`, bilinear sampling) then vertical with `BlurY/2`; with **Blur Gang** on the vertical pass reuses `BlurX/2`. Effective sigma <= 0.25 px is a pass-through copy (early-out).
5. **Color Correct Group** (applied to the blurred glow RGB): Hue — Rodrigues rotation around the gray axis (1,1,1)/sqrt(3); Saturation `1 + v/100` around luma; Contrast `(c-0.5)*(1+v/100)+0.5`; Brightness additive `v/200`; Temperature shifts R/B by -/+0.15t (negative warm, positive cool); Cyan/Magenta shifts R,B by +0.12m and G by -0.12m; Red/Green/Blue additive `v/300`; Gamma `clamp(c,0,1)^(2^(-v/50))` (positive lightens midtones).
6. **Amount** (0..400%, default 100): `G = clamp(corrected * Amount/100, 0, 1)`.
7. **Composite**: Screen `out = clamp(src + G - src*G, 0, 1)` in straight RGB; alpha is the source alpha; result is re-premultiplied by alpha.
8. **Mix with Original** (0..100, default 0): `final = mix(out, src, Mix/100)`, alpha = source alpha.
9. **View = Matte**: displays the blurred darkness matte as grayscale premultiplied by source alpha; alpha = source alpha.
10. **Order**: unpremultiply → dark matte → lifted emission → blur X → blur Y → color correct → amount → Screen → mix → premultiply.

`gpu_rendering` is accepted for parity only; every option runs the same deterministic RGBA8 WASM path. Mocha/Pixel Chooser masking and Compare Mode are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Effect controls |
| amount | float | 100 | 0..400 (%) | The Glow Group |
| blur_x | float | 24 | 0..400 (px) | The Glow Group |
| blur_y | float | 24 | 0..400 (px) | The Glow Group |
| blur_gang | bool | true | bool | The Glow Group |
| hue | float | 0 | -180..180 (deg) | Color Correct Group |
| saturation | float | 0 | -100..100 (%) | Color Correct Group |
| brightness | float | 0 | -100..100 (%) | Color Correct Group |
| contrast | float | 0 | -100..100 (%) | Color Correct Group |
| gamma | float | 0 | -100..100 (%) | Color Correct Group |
| temperature | float | 0 | -100..100 (%) | Color Correct Group |
| cyan_magenta | float | 0 | -100..100 (%) | Color Correct Group |
| red | float | 0 | -100..100 (%) | Color Correct Group |
| green | float | 0 | -100..100 (%) | Color Correct Group |
| blue | float | 0 | -100..100 (%) | Color Correct Group |
| matte_position | float | 50 | 0..100 (%) | Matte Group |
| matte_range | float | 20 | 0..100 (%) | Matte Group |
| matte_blur | float | 0 | 0..100 (%) | Matte Group |
| mix_with_original | float | 0 | 0..100 (%) | Matte Group |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Matte Group |

All defaults and ranges are clean-room choices because the official documentation publishes no numeric defaults or ranges.

## Performance and limits

Three passes, output RGBA8, same dimensions. Emission prep is closed-form; each blur pass uses at most 5 bilinear taps (skipped when the effective sigma is <= 0.25 px); the final shader has zero texture taps. Fuel stays far below the per-frame budget at HD/UHD. Fully deterministic per pixel and frame.

## Approximations

- The 5-tap spaced Gaussian, the inverted-matte emission model (`0.3 + 0.7 * src`) and Screen compositing are clean-room approximations; the real BCC+ Glow Darks emission color and blur kernel are undocumented and results are not pixel-identical to Boris FX Continuum.
- Matte Blur widens the matte ramp instead of running a separate blur pass.
- Default blur is 24 px; this is a clean-room default.

## Presets

`dark_bloom`, `deep_shadow_halo`, `ember_darks`, `soft_fog`, `crushed_dark_glow`, `anamorphic_dark_streak`, `matte_view`.

## Build

`Build.exe --dir plugins\bcc_glow_darks --check --json` then `Build.exe --dir plugins\bcc_glow_darks --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
