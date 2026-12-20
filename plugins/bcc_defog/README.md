# BCC+ DeFog

NinoCut MainFX effect `com.themikudev.mainfx.bcc_defog` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ DeFog** (BCC Color and Tone). Implemented only from public documentation and research notes; no Boris FX code, binaries or presets were used.

## Behavior

Removes fog, mist and optical diffusion while recovering daytime contrast and color, then applies a full Color Correct Group and Mix with Original. Every pixel is processed independently with closed-form math (zero texture taps, zero loops).

### Documented controls

Public Continuum docs list: **Defog Group** — Color (default white); **Vanishing Point** — Defog, Min Depth, Max Depth, plus a 2D vanishing-point position (default screen center, radial falloff); **Color Correct Group** — Hue, Saturation, Brightness, Contrast, Gamma, Temperature, Cyan/Magenta, Red, Green, Blue, Mix with Original, GPU Rendering. Numeric ranges/defaults are not published; the values below are clean-room choices.

### Clean-room formulas and defaults

1. **Input**: straight RGB = premultiplied RGB / alpha (0 when alpha is 0), clamped 0..1.
2. **Defog** (0..100%, default 50): with normalized pixel `(u,v)`, vanishing point `(vx,vy)` (default 0.5,0.5) and `r = clamp(hypot(u-vx, v-vy) / 0.7071, 0, 1)`, the radial weight is `1 - smoothstep(0, 1, r)` — strongest at the vanishing point, fading to 0 at the farthest corner. Rec.709 luminance `L` drives a depth ramp `depth = mix(MinDepth/100, MaxDepth/100, L)` (defaults 25% and 100%). The fog fraction is `f = clamp(Defog/100 * radial * depth, 0, 1) * 0.85`, where 0.85 is a safety cap. Fog color `A = (Color.rgb)` is inverted per channel: `out = clamp((rgb - f*A) / (1 - f), 0, 1)`.
3. **Hue** (-180..180°, default 0): closed-form hue rotation around luma using the standard `0.213/0.715/0.072` rotation matrix with cos/sin of the angle.
4. **Saturation** (-100..100, default 0): `rgb = L + (rgb - L) * (1 + Saturation/100)` with Rec.709 `L`; -100 is grayscale.
5. **Brightness** (-100..100, default 0): additive offset `rgb += Brightness/100`.
6. **Contrast** (-100..100, default 0): gain `1 + Contrast/100` around 0.5.
7. **Gamma** (-100..100, default 0): `pow(clamp(rgb,0,1), 2^(-Gamma/100))`; positive lightens midtones.
8. **Temperature** (-100..100, default 0): gains `R *= 1 - 0.25t`, `G *= 1 + 0.04t`, `B *= 1 + 0.25t` with `t = Temperature/100`; positive (right) is cooler/bluer, negative warmer/redder.
9. **Cyan/Magenta** (-100..100, default 0): `R += 0.18m`, `G -= 0.18m`, `B += 0.18m`; positive (right) adds magenta, negative adds cyan.
10. **Red / Green / Blue** (-100..100, default 0): per-channel offsets of `±0.25` at ±100.
11. **Mix with Original** (0..100%, default 0): `final = mix(clamped_result, source, Mix/100)`; 100 = original.
12. **Neutral early-out**: if Defog = 0 and every color-correct control is 0, the input is left untouched. Alpha is never modified; the result is re-premultiplied by alpha.

`gpu_rendering` is accepted for control parity only and never changes output. Mocha/Pixel Chooser masks and Compare Mode are host-level Continuum features and are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| color | color | #ffffff | color | Fog color to remove. |
| min_depth | float | 25 | 0..100 % | Fog-removal weight for darker areas (luma 0). |
| max_depth | float | 100 | 0..100 % | Fog-removal weight for brighter areas (luma 1). |
| vanishing_point | vec2 | [0.5, 0.5] | normalized | X/Y vanishing point; strongest removal here, radial falloff to edges. |
| defog | float | 50 | 0..100 % | Amount of fog removed. |
| hue | float | 0 | -180..180 deg | Hue rotation around luma. |
| saturation | float | 0 | -100..100 % | Saturation around Rec.709 luma. |
| brightness | float | 0 | -100..100 % | Additive brightness (÷100). |
| contrast | float | 0 | -100..100 % | Contrast gain 1 + value/100 around 0.5. |
| gamma | float | 0 | -100..100 % | Midtone gamma, exponent 2^(-value/100). |
| temperature | float | 0 | -100..100 % | Positive cools/bluer, negative warms/redder. |
| cyan_magenta | float | 0 | -100..100 % | Positive magenta, negative cyan. |
| red | float | 0 | -100..100 % | Red offset ±0.25. |
| green | float | 0 | -100..100 % | Green offset ±0.25. |
| blue | float | 0 | -100..100 % | Blue offset ±0.25. |
| mix_with_original | float | 0 | 0..100 % | 0 = full effect, 100 = original source. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility only. |

## Alpha

Input is premultiplied RGBA8. Straight RGB is recovered by dividing by alpha (0 when alpha = 0), processed, clamped and re-premultiplied; alpha is untouched and transparent pixels stay transparent black.

## Performance and limits

One shader pass, zero texture taps, zero sampling loops; at most a few branches and closed-form arithmetic per pixel. Deterministic, non-temporal, output RGBA8 at source dimensions.

## Approximations

- The real BCC+ DeFog depth estimator and fog-inversion math are undocumented; the radial vanishing-point weight, luminance depth ramp, 0.85 fog cap and exact color-correct transfer functions are clean-room approximations and not pixel-identical to Continuum.
- Color controls operate in sRGB-encoded values (not scene-linear); Temperature, Cyan/Magenta and RGB offsets use the fixed gains documented above.
- `gpu_rendering` has no visual effect in NinoCut.

## Presets

- `neutral` — Defog 0, no color correction (pass-through).
- `light_haze` — Defog 35, saturation 8, contrast 8.
- `clean_daylight` — Defog 50, saturation 6, contrast 6.
- `dense_fog` — Defog 80, min/max depth 50/100, saturation 12, contrast 12, gamma -5.
- `off_center_mist` — vanishing point (0.78, 0.22), Defog 65, temperature -8.
- `colored_fog` — fog color #b9cfe2, Defog 60, temperature -12, saturation 10.
- `warm_clear` — Defog 55, temperature -22, saturation 14, contrast 8.
- `cool_clean` — Defog 55, temperature 22, cyan_magenta 10, contrast 6.
- `rgb_grade` — Defog 45, hue 8, gamma 5, red 5, blue 10.
- `half_mix` — Defog 70, min depth 40, saturation 15, contrast 15, mix_with_original 50.

## Build

`Build.exe --dir plugins\bcc_defog --check --json` then `Build.exe --dir plugins\bcc_defog --out <path>\plugin.wasm --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
