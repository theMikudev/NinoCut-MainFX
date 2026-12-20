# BCC+ Glow

NinoCut MainFX effect `com.themikudev.mainfx.bcc_glow` — a clean-room, single-effect remake of the documented Boris FX Continuum 2027 effect **BCC+ Glow** (category BCC Lights), implemented only from public research notes and published control descriptions. No Boris FX source code, binaries, LUTs or presets were used.

## Behavior

Adds glow and bloom around chosen bright regions of the image. Three passes: thresholded emission extraction (`bg_prep`), separable 5-tap Gaussian blur horizontal (`bg_blur_h`) and vertical (`bg_blur_v`), then a compositing shader applying the Color Correct group, glow Color/Brightness, Add/Screen blend, glow-under-source compositing and Mix with Original.

### Documented controls (research basis)

The official Continuum documentation page lists 26 controls/notes in 5 groups: **Effect controls** — View (Output, Matte); **The Glow Group** — Blend (Add, Screen), Brightness, Blur X, Blur Y, Blur Gang, Color; **Color Correct Group** — Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue; **Matte Group** — Position, Range, Blur; **Alpha Group** — Glow From Alpha, Glow Under Source, Mix with Original, GPU Rendering (Default, 16 Bit Float, 32 Bit Float, Disabled). Ranges, defaults and formulas are not published in the consulted docs, so the clean-room choices below are exact for this plugin.

### Clean-room formulas and defaults

1. **Input**: straight source RGB `(sr, sg, sb) = premultRGB / alpha` (0 when alpha = 0), clamped 0..1; `luma = 0.2126*sr + 0.7152*sg + 0.0722*sb`.
2. **Matte extraction**: `pos = Position/100`, `rng = Range/100`, `soft = Blur/200`; `matte = smoothstep(max(0, pos-rng-soft), min(1, pos+rng+soft), luma)` (degenerate edges are widened by 0.001 so the ramp stays a step). Matte Blur is a clean-room ramp softening, not a separate blur pass.
3. **Emission**: `color = mix(srcRGB, alpha, GlowFromAlpha)` (Glow From Alpha 0..1: 0 = RGB color, 1 = grayscale from source alpha); emission = `color * matte`, matte stored in alpha.
4. **Glow blur**: horizontal 5-tap Gaussian (tap weights `exp(-0.5*k^2)`, `k=-2..2`, tap offsets `k * BlurX/2`, bilinear sampling) then vertical with `BlurY/2`; when **Blur Gang** is on the vertical pass uses `BlurX/2`. A blur with sigma <= 0.25 px is a pass-through copy (early-out). Effective support is ±BlurX / ±BlurY pixels.
5. **Color Correct Group** (applied to the blurred glow RGB):
   - Hue (-180..180): Rodrigues rotation of RGB around the gray axis (1,1,1)/sqrt(3).
   - Saturation (-100..100): `scale = 1 + v/100`; `c = luma + (c - luma) * scale`.
   - Contrast (-100..100): `gain = 1 + v/100`; `c = (c - 0.5) * gain + 0.5`.
   - Brightness (-100..100): additive `v/200` (-0.5..+0.5).
   - Temperature (-100..100): negative warmer (R -0.15t, B +0.15t), positive cooler (R +0.15|t|, B -0.15|t|).
   - Cyan/Magenta (-100..100): negative cyan, positive magenta (R,B +0.12m; G -0.12m).
   - Red/Green/Blue (-100..100): per-channel additive offset `v/300`.
   - Gamma (-100..100): `c = clamp(c,0,1)^(2^(-v/50))`; positive lightens midtones, negative darkens.
6. **Glow Color + Brightness**: glow RGB `G = corrected * glowColor.rgb * (Brightness/100)` (Brightness 0..400%, default 100; glowColor default white).
7. **Glow Under Source** (0..1): `u = GlowUnderSource`; over-source part `Gt = G*(1-u)`, under-source part `Gu = G*u`.
8. **Blend**: Screen (default) `base + Gt - base*Gt`; Add `base + Gt`. Then under-source glow is added where the source is dark: `out = clamp(blend + Gu*(1-base), 0, 1)`.
9. **Alpha**: `outA = clamp(srcA + max(G) * u * (1 - srcA), 0, 1)`; premultiplied output `outRGB*srcA + Gu*(1-srcA)`, clamped to `outA`. With `u = 0` alpha equals the source alpha.
10. **Mix with Original** (0..100, default 0): `final = mix(result, original premultiplied source, Mix/100)` for RGB and alpha.
11. **View = Matte**: displays the blurred matte as grayscale premultiplied by source alpha; alpha = source alpha.
12. **Order**: unpremultiply → matte → emission → blur X → blur Y → color correct → glow color/brightness → blend/screen → under-source → mix → premultiply.

`gpu_rendering` is accepted for parity only; every option runs the same deterministic RGBA8 WASM path. Mocha/Pixel Chooser masking and Compare Mode are host-level Continuum features and are not implemented. Input alpha is preserved (except for under-source glow spilling into transparent areas as described above).

## Parameters

| Name | Type | Default | Range / Options | Group |
| --- | --- | --- | --- | --- |
| view | enum | "Output" | Output, Matte | Effect Controls |
| blend | enum | "Screen" | Add, Screen | The Glow Group |
| glow_brightness | float | 100 | 0..400 (%) | The Glow Group |
| blur_x | float | 24 | 0..400 (px) | The Glow Group |
| blur_y | float | 24 | 0..400 (px) | The Glow Group |
| blur_gang | bool | true | bool | The Glow Group |
| glow_color | color | "#ffffff" | color | The Glow Group |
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
| glow_from_alpha | float | 0 | 0..1 | Alpha Group |
| glow_under_source | float | 0 | 0..1 | Alpha Group |
| mix_with_original | float | 0 | 0..100 (%) | Alpha Group |
| gpu_rendering | enum | "Default" | Default, 16 Bit Float, 32 Bit Float, Disabled | Alpha Group |

All defaults and ranges are clean-room choices because the official documentation publishes no numeric defaults or ranges.

## Performance and limits

Three passes, output RGBA8, same dimensions. Emission prep is closed-form; the blur passes use at most 5 bilinear taps per pass (skipped when the effective sigma is <= 0.25 px); the final shader has zero texture taps. Fuel stays far below the per-frame budget (base 200M + 1024 per source pixel, capped at 2B) at HD/UHD. Fully deterministic per pixel and frame; parameters are animatable (except enums/bool), so Light Center/Brightness sweeps can be keyframed.

## Approximations

- The 5-tap spaced Gaussian approximates the Continuum glow blur; matte extraction, Color Correct formulas and under-source compositing are clean-room models and are not pixel-identical to Boris FX Continuum.
- Matte Blur widens the matte ramp instead of running a separate blur pass.
- Default Blend is Screen and default blur is 24 px; these are clean-room defaults.

## Presets

`soft_bloom`, `dream_glow`, `neon_cyan`, `hot_add`, `alpha_matte_glow`, `anamorphic_streak`, `matte_view`.

## Build

`Build.exe --dir plugins\bcc_glow --check --json` then `Build.exe --dir plugins\bcc_glow --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
