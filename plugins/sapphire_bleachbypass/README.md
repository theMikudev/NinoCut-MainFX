# BleachBypass

NinoCut MainFX effect `com.themikudev.mainfx.sapphire_bleachbypass` (catalog `fx-sapphire-bleachbypass`). Clean-room remake of the publicly documented Boris FX Sapphire 2027 **BleachBypass** effect (Film Effects & Grain / Stylize, plug-in identifier S_BleachBypass). No vendor code was copied; formulas that Boris FX does not publish are documented clean-room choices.

## Documented Sapphire behavior

- Reproduces a film process in which silver is retained in the negative rather than removed: higher contrast and lower color saturation.
- **Amount** (default 1, 0 or greater): interpolates between original source (0) and the bleach-bypass result (1).
- **Soft Focus** (default 0, 0 or greater): if positive, a soft focus effect is also applied; increase for a broader look.
- **Sharpen** (default 0, any): amount of post-process sharpening.
- **Saturation** (default 1, 0..10): scales saturation (0 = monochrome).
- **Scale Lights** (default 1, 0 or greater): scales result brightness.
- **Offset Darks** (default 0, -8..2): adds a gray value to darker regions; negative increases contrast.
- **Grain**: Grain Amp (0), Grain Amp Red (0.9), Green (1), Blue (1.6), Grain Amp Darks (0.2, 0..2), Grain Amp Brights (0, 0..2), Grain Blur (0), Grain Blur Red (1), Green (0.9), Blue (1.2), Grain Mono (off), Grain Seed (0).
- **Scale Colors** (rgb [1,1,1]): scales result color per channel.
- **Opacity** (All Opaque / Normal / As Premult), **Mask Use** (Luma/Alpha), **Blur Mask** (0.05), **Invert Mask**.

## NinoCut clean-room math

### Working space and Opacity

- **Normal**: stored premultiplied RGBA8 is unpremultiplied to straight RGB (0 when alpha <= 0.00001); result is re-premultiplied by source alpha; output alpha = source alpha.
- **All Opaque**: input alpha is ignored: RGB is unpremultiplied from the stored input, processed as opaque straight RGB, output alpha = 1.
- **As Premult**: stored premultiplied RGB is processed directly (no unpremultiply); output RGB is clamped to `[0, alpha]`.

### Pipeline

1. **Bleach base** (`base` pass): Rec.709 luma `Y = clamp(0.2126*Wr + 0.7152*Wg + 0.0722*Wb, 0, 1)` of the working channels `W`; silver-retention overlay per channel: `B_c = W_c < 0.5 ? 2*W_c*Y : 1 - 2*(1-W_c)*(1-Y)`; `base = mix(W, B, clamp(Amount, 0, 4))`. Amount > 1 extrapolates past the overlay result and is clamped later.
2. **Soft Focus** (`soft_h`, `soft_v` passes): when Soft Focus > 0, normalized 5-tap separable Gaussian blur of the base RGB with weights `exp(-0.5 k^2) / 2.4837318858` (k = -2..2), tap offsets `k * sigma`, `sigma = min(SoftFocus * 0.05 * min(width, height), 32)` pixels, bilinear clamped sampling; blended with the base by `w = clamp(SoftFocus, 0, 1)`: `mix(base, blurred, w)`. When Soft Focus = 0 the passes just copy the base (single sample).
3. **Saturation**: `Yb = luma(current)`; `c' = Yb + (c - Yb) * clamp(Saturation, 0, 10)`.
4. **Sharpen**: when |Sharpen| > 0.0001, per RGB channel `c' += clamp(Sharpen, -4, 4) * (base_c - mean4(base_c neighbours))` using nearest taps of the `base` pass at ±1 px.
5. **Scale Lights**: RGB `*= clamp(ScaleLights, 0, 8)`.
6. **Offset Darks**: per RGB channel `c' = c + clamp(OffsetDarks, -8, 2) * max(1 - c, 0)`.
7. **Scale Colors**: RGB `*= clamp(ScaleColors_c, 0, 4)`; clamp working RGB to 0..1.
8. **Film grain** (only when Grain Amp > 0.0001; default 0 disables it):
   - Grain sample `g_c` in [-1, 1]: per-pixel deterministic hash `hash2(...) * 2 - 1` when the channel blur `b_c = clamp(GrainBlur * GrainBlur_c, 0, 4)` is 0; otherwise smooth value noise `noise2(...) * 2 - 1` at coordinates divided by `(1 + b_c)` (coarser features as Grain Blur grows). Coordinates are offset by channel index (0, 1, 2; all channels use 0 when Grain Mono is on), Grain Seed, and frame index (grain pattern varies per frame; same seed+frame repeats).
   - Tonal weight per channel with value `c` in 0..1: `wt = c < 0.5 ? mix(GrainAmpDarks, 1, 2c) : mix(1, GrainAmpBrights, 2c - 1)` (per-channel, so saturated colors can be affected by both dark and bright weights as documented).
   - `c' = clamp(c + GrainAmp * GrainAmp_c * wt * g_c, 0, 1)`.
9. **Output**: Normal/All Opaque: `rgb = straight * outputAlpha`, `alpha = sourceAlpha` (Normal) or `1` (All Opaque). As Premult: `rgb = clamp(working, 0, alpha)`, `alpha = sourceAlpha`.
10. **Mask**: optional `mask` input; `use_mask` enables it. `mask_prep` = straight mask RGB Rec.709 luma or mask alpha; `mask_blur_h/v` = normalized 5-tap separable Gaussian at offsets `k*sigma` (sigma = Blur Mask px, capped 100) when Blur Mask >= 0.0001; Invert Mask applies `M = 1 - M`; final `out = mix(source_premult, result_premult, M)` (white = effect, black = source); final clamp keeps `0 <= RGB <= A <= 1`.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 1 | 0..4 (docs 0+) | Source (0) to bleach result (1) blend; >1 extrapolates. |
| soft_focus | float | 0 | 0..8 (docs 0+) | Soft Focus blur amount: 5-tap Gaussian sigma 0.05*min(w,h)*soft_focus (cap 32 px), blend weight clamp(soft_focus, 0, 1). |
| sharpen | float | 0 | -4..4 (docs any) | Post sharpening against base 4-neighbour mean. |
| saturation | float | 1 | 0..10 | Chroma scale around Rec.709 luma. |
| scale_lights | float | 1 | 0..8 (docs 0+) | RGB brightness scale. |
| offset_darks | float | 0 | -8..2 | Dark-region offset c + off*(1-c). |
| scale_colors | color | [1,1,1] | color (RGB clamped 0..4) | Per-channel color scale. |
| grain_amp | float | 0 | 0..4 (docs 0+) | Grain amplitude; 0 disables grain. |
| grain_amp_red / green / blue | float | 0.9 / 1 / 1.6 | 0..4 | Per-channel grain amplitude. |
| grain_amp_darks / brights | float | 0.2 / 0 | 0..2 | Relative grain amount in dark/bright tonal regions. |
| grain_blur | float | 0 | 0..4 | Coarser grain via smooth noise feature size (1 + blur*channel blur) px. |
| grain_blur_red / green / blue | float | 1 / 0.9 / 1.2 | 0..4 | Per-channel relative grain blur. |
| grain_mono | bool | false | bool | Same grain pattern for R, G, B. |
| grain_seed | float | 0 | 0..1000000 | Deterministic grain seed. |
| opacity | enum | "Normal" | All Opaque, Normal, As Premult | Opacity/alpha handling. |
| use_mask | bool | false | bool | NinoCut switch for the optional mask input. |
| mask_use | enum | "Luma" | Luma, Alpha | Matte extraction. |
| blur_mask | float | 0.05 | 0..100 (px sigma) | Gaussian blur of the matte. |
| invert_mask | bool | false | bool | Invert matte after blur. |

## Presets

| Preset | Description |
| --- | --- |
| classic_silver | Amount 1, saturation 0.85, lights 1.05, darks -0.15, soft focus 0.15, sharpen 0.25. |
| clean_bypass | Amount 1, saturation 0.75, lights 1.1, darks -0.1 (no soft focus/grain). |
| heavy_silver | Amount 1.5, saturation 0.35, lights 1.15, darks -0.5, sharpen 0.6, warm scale_colors [1, 0.98, 0.94]. |
| soft_dream | Amount 0.8, soft focus 0.8, saturation 0.9, grain amp 0.15. |
| gritty_war_film | Amount 1.2, saturation 0.6, lights 0.95, darks -0.35, soft focus 0.3, grain amp 0.35, grain blur 1.2, seed 7. |
| grainy_mono | Saturation 0, amount 1.1, grain amp 0.5, grain mono on, grain blur 1.2, seed 3. |
| allop_bright | Opacity All Opaque, amount 1, lights 1.1, saturation 0.8. |
| masked_alpha_silver | Mask alpha inverted, 2 px mask blur, amount 1.2, saturation 0.7, darks -0.2 (supply `--effect-input mask=...`). |

`masked_alpha_silver` sets `use_mask=true` and requires `--effect-input mask=<image>`.

## Caps, approximations and omitted shared controls

- **Bleach formula**: clean-room Rec.709 luma + overlay(source, luma), a standard silver-retention bleach-bypass model; Boris FX does not publish its internal formula.
- **Soft Focus**: documented as "0 or greater"; clean-room cap 8. Interpreted as a 5-tap separable Gaussian of sigma `min(SoftFocus*0.05*min(w,h), 32)` px blended by `clamp(SoftFocus,0,1)` (so 0.1 is subtle, 1 is full blur at 5% of the short edge, higher values only widen the blur up to 32 px sigma). Fixed 5 taps undersample very wide sigmas.
- **Amount** capped at 4 (docs 0 or greater), **Scale Lights** capped at 8, **Sharpen** capped at ±4, **Grain Amp*** capped at 4, **Grain Blur*** capped at 4, **Grain Seed** capped at 1,000,000, **Offset Darks** uses documented -8..2.
- **Grain**: Boris FX does not publish its noise generator. Clean-room deterministic hash/value-noise per pixel with per-channel offset, seed and frame; grain pattern changes every frame index. Grain Blur is modeled as coarser smooth value noise rather than a convolution of white noise. Grain Mono reuses the red-channel pattern with each channel's own amplitude/blur.
- **Offset Darks** uses the per-channel `c + off*(1-c)` formula (same as the suite's sapphire_blur).
- **Sharpen** is a 4-neighbour unsharp mask of the bleach base (applied after soft focus/saturation, before scales and grain).
- **As Premult** applies the controls to stored premultiplied channels (luma/overlay/saturation operate on premultiplied values), as documented for premultiplied processing; output RGB is clamped to alpha.
- **Blur Mask** capped at 100 px, fixed 5-tap separable Gaussian approximation.
- **Sapphire shared controls** omitted: Load/Save Preset, Mocha mask/tracking suite, host OCIO, motion blur, pixel-aspect and GPU controls. `use_mask` is a NinoCut integration control (Sapphire Mask defaults to None).
- Deterministic f32 per pixel; passes are rgba32f, final output RGBA8.

## Fuel and performance

- Passes: 6 rgba32f passes + shader (7 of 8 total). `base` is pure arithmetic. `soft_h`/`soft_v` copy the base (3 pass samples each) when Soft Focus = 0, otherwise 5 bilinear RGB taps each. Mask passes do no sampling when `use_mask` is off.
- Grain is skipped entirely (no hash/noise calls) when Grain Amp = 0 (the default). Sharpen neighbour taps are skipped when Sharpen = 0.
- Verified 64x64 renders pass inside the SDK 1.8.0 budget (200M + 1024/pixel) for default, every preset, and matte variants, on both the flat test project and a patterned 64x64 image source. Measured limits: the default, clean_bypass, soft_dream and masked presets exhaust the budget at 512x512 (468M) and 256x256 respectively, because the multi-pass pipeline plus pass sampling costs several thousand fuel per pixel. Prefer 64-256 px frames, or lower resolution, for the full pass pipeline; the Soft Focus and grain code paths add further cost when enabled.

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_bleachbypass' --check --json
& 'D:\fx\ninocut-sdk-v1.8.0\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\sapphire_bleachbypass' --out 'D:\fx\ninocut-fx-test\wave180\sapphire_bleachbypass\plugin.wasm' --json
```

## Sources (public documentation)

- https://borisfx.com/documentation/sapphire/ae/bleachbypass/
- https://borisfx.com/documentation/sapphire/ae/general-info/
- https://borisfx.com/documentation/sapphire/ae/summary-index/

License MIT. Clean-room NinoCut DSL v3 implementation; Boris FX and Sapphire are trademarks of Boris FX, Inc.; this plugin is not affiliated with or endorsed by Boris FX.
