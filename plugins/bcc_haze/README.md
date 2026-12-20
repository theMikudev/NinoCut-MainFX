# BCC+ Haze

NinoCut MainFX clean-room effect `com.themikudev.mainfx.bcc_haze`, a reimplementation of **BCC+ Haze** in Boris FX Continuum 2027, category **BCC Color and Tone**.

Independent clean-room remake based only on public research documentation (`research/parts/third_continuum.md` and `research/docs/bcc/bcc-plus-haze.md`). No vendor source, binaries, presets or assets are used; not affiliated with or endorsed by Boris FX. Product names describe compatibility intent only.

## Documented behavior
Public documentation describes BCC+ Haze as reducing excessive blue by absorbing UV light and eliminating haze, which tends to wash out color and image clarity. Controls: Haze (amount of haze removed), Temperature (right cooler/bluer, left warmer/redder), Mix with Original and GPU Rendering. Vendor formulas, defaults, ranges and presets are not published.

## Clean-room formula
1. **Unpremultiply** and clamp straight RGB 0..1.
2. **Haze removal** (when Haze > 0). Let `h = haze/100`, Rec.709 luma `L`, and `veil = min(0.6, 0.55 * h * (1 - 0.5L))`. Darker pixels are assumed to carry proportionally more atmospheric veil; the 0.6 cap keeps inversion stable. Airlight color is cool blue-white `A = (0.84, 0.92, 1.00)`. Recover `J = clamp((I - veil * A) / (1 - veil), 0, 1)`. This subtracts the blue-white veil and restores contrast (black stays black, white stays near white).
3. **UV-style blue absorption** (when Haze > 0). Blue dominance `bd = clamp((Jb - 0.5*(Jr + Jg)) / max(Jb, 1e-6), 0, 1)`. Absorption strength `uv = h * (0.25 + 0.50 * smoothstep(0.2, 0.9, Jb) * (0.5 + 0.5*bd))`; output blue `Jb' = Jb * (1 - 0.35 * uv)`. Every channel gets a mild blue trim, and bright blue-dominant pixels receive the strongest reduction.
4. **Temperature.** Let `t = temperature/100`. Gains: `R *= 1 - 0.25t`, `G *= 1 + 0.04t`, `B *= 1 + 0.25t`; positive (right) cools/blues, negative (left) warms/reddens.
5. **Mix with Original.** `final = mix(result, source, mix_with_original/100)`, then re-premultiply by untouched alpha.

Defaults: Haze 50, Temperature 0, Mix 0. Preset `neutral` (Haze 0, Temperature 0) is an exact identity; the pass early-outs when Haze and Temperature are 0 or Mix is 100. `gpu_rendering` is accepted for parity only.

## Parameters
| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| haze | float | 50 | 0..100 % | Amount of haze removed (veil, UV blue trim). |
| temperature | float | 0 | -100..100 % | Positive cooler/bluer, negative warmer/redder. |
| mix_with_original | float | 0 | 0..100 % | 0 = full effect, 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility only. |

All float controls are animatable; `gpu_rendering` is a static enum.

## Presets
`neutral`, `light_haze`, `mountain_clear`, `dense_haze`, `blue_sky_tamer`, `cool_clean`, `warm_valley`, `half_mix`. Presets are NinoCut clean-room choices, not vendor factory presets.

## Alpha and color handling
RGB is processed unpremultiplied and re-premultiplied by unchanged alpha; transparent pixels remain transparent. Output is clamped RGBA8 at source dimensions.

## Fuel, limits and approximations
- Single-pass direct per-pixel shader: zero texture taps, zero loops, zero buffers, zero extra inputs. Fuel cost is a tiny constant per pixel (a handful of arithmetic ops plus one smoothstep); deterministic, non-temporal. Early-outs avoid all work for neutral or Mix 100.
- The vendor's UV absorption and atmospheric scattering models are undocumented. The cool blue-white airlight, dark-weighted veil, 0.6 cap, blue-dominance absorption curve and 0.35 blue trim are clean-room approximations, not pixel-identical to Continuum. No depth estimation, spatial dark-channel pass or Mocha/Pixel Chooser masking is performed.
- `gpu_rendering` is parity-only; Mocha masks, FX Editor and Compare Mode are host features not implemented.

## Build
`Build.exe --dir plugins\bcc_haze --check --json`, then `Build.exe --dir plugins\bcc_haze --out <path>\plugin.wasm --no-package --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
