# BCC+ Develop

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_develop`, a reimplementation of **BCC+ Develop** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and `research/docs/bcc/bcc-develop.md`). No vendor source, binaries, presets or assets are used; not affiliated with or endorsed by Boris FX. Product names describe compatibility intent only.

## Documented behavior
Public documentation describes global developing controls for color and tonal scale: Temperature (right cooler/bluer, left warmer/redder), Tint (right magenta, left green), Exposure (overall brightness in f-stops, strongest in highlights), Recovery (reduces extreme highlights to recover detail), Fill Light (lightens shadows while maintaining blacks), Blacks (values mapped to black; moving right increases black areas, strongest in shadows), Brightness (mainly midtones), Contrast (mainly midtones, dark-mid darker and light-mid lighter), Vibrance (saturation weighted so low-saturation colors change more and skin tones are protected), Saturation (all colors equally), Mix with Original and GPU Rendering. Vendor formulas, defaults, ranges and presets are not published.

## Clean-room formula
1. **Unpremultiply** and clamp straight RGB 0..1; decode with 2.2 gamma to linear light.
2. **Temperature / Tint** (linear gains, then luma-normalized so white balance is color-only): `t = temperature/100`, `m = tint/100`; gains `R = 1 - 0.25t + 0.08m`, `G = 1 + 0.04t - 0.20m`, `B = 1 + 0.25t + 0.08m`. Positive temperature cools/blues; positive tint adds magenta, negative adds green. RGB is scaled by `Y_before / Y_after` using Rec.709 weights.
3. **Exposure:** multiply linear RGB by `2^exposure` (f-stops).
4. **Recovery:** for each linear channel above knee 0.5, `v = 0.5 + (v - 0.5) / (1 + 1.5 * recovery/100 * (v - 0.5))`. The curve is smooth at the knee and compresses extreme highlights toward a ceiling of `0.5 + 1/(1.5*rec)`.
5. **Fill Light:** per linear channel, `v *= 1 + 2.5 * fill_light/100 * (1 - smoothstep(0, 0.35, v))`. Pure black stays 0, dark values receive the strongest lift, and values at/above 0.35 are untouched.
6. **Display encoding:** clamp linear 0..1 and apply gamma `1/2.2`.
7. **Blacks:** `bp = 0.95 * blacks/100`; `v = clamp((v - bp) / (1 - bp), 0, 1)`. Clips shadows to black, rescales white to 1.
8. **Brightness:** `v = clamp(v + 0.5 * (brightness/100) * (0.25 + 3v(1-v)), 0, 1)`, so midtones move up to +/-0.5 while endpoints move only +/-0.125.
9. **Contrast:** `v = clamp(0.5 + (v - 0.5) * 2^(contrast/100), 0, 1)` (0.5x at -100, 2x at +100).
10. **Vibrance and Saturation:** Rec.709 luma `L`, HSV saturation `st`, and hue. Skin weight is a smooth window over orange hues (about 10..55 degrees) gated by moderate saturation. Vibrance factor `1 + 0.8 * (vibrance/100) * (1 - st) * (1 - 0.55*skin)`; saturation factor `max(0, 1 + saturation/100)`; chroma around `L` scales by the product. Lower-saturation colors respond more, and orange skin hues are partially protected.
11. **Mix with Original:** `final = mix(result, source, mix_with_original/100)`, then re-premultiply by untouched alpha.

Defaults are an exact identity; with all controls neutral or Mix 100 the early-out leaves the input untouched. `gpu_rendering` is accepted for parity only and never changes output.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| temperature | float | 0 | -100..100 % | Positive cools/blues, negative warms/reddens. |
| tint | float | 0 | -100..100 % | Positive adds magenta, negative adds green. |
| exposure | float | 0 | -5..5 stops | Linear gain 2^value. |
| recovery | float | 0 | 0..100 % | Highlight rolloff strength above linear 0.5. |
| fill_light | float | 0 | 0..100 % | Shadow lift below linear 0.35; black stays 0. |
| blacks | float | 0 | 0..100 % | Black point up to 0.95, white-preserving rescale. |
| brightness | float | 0 | -100..100 % | Midtone-weighted additive shift. |
| contrast | float | 0 | -100..100 % | Gain 2^(value/100) around 0.5. |
| vibrance | float | 0 | -100..100 % | Saturation-weighted chroma scale with skin protection. |
| saturation | float | 0 | -100..100 % | Uniform chroma scale around Rec.709 luma. |
| mix_with_original | float | 0 | 0..100 % | 0 = developed result, 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility only. |

All float controls, including `mix_with_original`, are animatable; the `gpu_rendering` enum is static.

## Presets
`neutral`, `natural_light`, `golden_hour`, `cool_cinema`, `lifted_shadows`, `punchy_portrait`, `faded_film`, `recover_highlights`, `vibrant_landscape`, `night_boost`. Preset values are NinoCut clean-room choices, not vendor factory presets.

## Alpha and color handling
RGB is processed unpremultiplied and re-premultiplied by unchanged alpha; transparent pixels stay transparent. Output is clamped RGBA8 at source dimensions.

## Fuel, limits and approximations
- Single-pass direct per-pixel shader: zero texture taps, zero loops, zero buffers, zero extra inputs. Per-pixel cost is a constant handful of pow/exp/smoothstep operations, independent of image size and deterministic. Stage branches skip inactive work.
- Vendor algorithms are undocumented. The 2.2 gamma linear stage, white-balance gains, highlight rolloff, shadow mask, black-point remap, midtone brightness bump, contrast gain, saturation-weighted vibrance and skin-hue window are clean-room approximations and not pixel-identical to Continuum. Working in 8-bit RGBA8 with exposure above 0 cannot recover clipped source highlights beyond what remains after the curve.
- `gpu_rendering`, Mocha/Pixel Chooser masks, FX Editor and Compare Mode are not implemented as visual paths; GPU Rendering is parity-only.

## Build
`Build.exe --dir plugins\bcc_develop --check --json`, then `Build.exe --dir plugins\bcc_develop --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
