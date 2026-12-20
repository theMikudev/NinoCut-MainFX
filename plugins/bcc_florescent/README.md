# BCC+ Florescent

NinoCut MainFX effect `com.themikudev.mainfx.bcc_florescent` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Florescent** (the official documentation page titles it **BCC+ Fluorescent**; BCC Color and Tone). Built only from public documentation and research notes; no Boris FX code, binaries or presets were used.

## Behavior

Removes the green cast produced by fluorescent light bulbs. As the documentation states, increasing Temperature increases the red and blue channels to compensate for the greenish tone. Every pixel is processed independently with closed-form math (zero taps, zero loops).

### Documented controls

Public Continuum docs list three controls under **Filter Parameters**: **Temperature** ("Removes the greenish tone caused by photographing under fluorescent lights. Increasing the value will increases the red and blue channels to compensate."), **Mix with Original** and **GPU Rendering** (Default, 16 Bit Float, 32 Bit Float, Disabled). Numeric defaults and ranges are not published; the values below are clean-room choices.

### Clean-room formulas and defaults

1. **Input**: straight RGB = premultiplied RGB / alpha (0 when alpha = 0), clamped 0..1.
2. **Temperature** (-100..100%, default 0): `t = clamp(Temperature, -100, 100) / 100`, `k = max(1 + 0.45t, 0)`. Red and blue are multiplied by `k`; green is unchanged: `R' = clamp(R * k, 0, 1)`, `G' = G`, `B' = clamp(B * k, 0, 1)`. At t = 0 no change; positive values raise red and blue relative to green (removing a green cast, up to 1.45x at +100); negative values lower red and blue (creative green cast, down to 0.55x at -100).
3. **Mix with Original** (0..100%, default 0): `final = clamp(mix(corrected, source, Mix/100), 0, 1)`; 0 = full correction, 100 = original.
4. **Neutral early-out**: if Temperature = 0 or Mix with Original = 100, the input is left untouched. Alpha is never modified and the result is re-premultiplied.

`gpu_rendering` is accepted for control parity only and never changes output. Mocha/Pixel Chooser masks, Compare Mode and host-level controls are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| temperature | float | 0 | -100..100 % | Green-cast compensation; positive raises red and blue gain (1 + 0.45t), negative lowers them. |
| mix_with_original | float | 0 | 0..100 % | 0 = full correction, 100 = original source. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility control, no visual effect. |

## Alpha

Straight RGB is recovered by unpremultiplying, processed, clamped and re-premultiplied by the untouched alpha. Fully transparent pixels remain transparent black.

## Performance and limits

Single shader pass, zero texture taps, zero loops; three multiplies and two mixes per pixel. Deterministic, non-temporal, RGBA8 output at source dimensions.

## Approximations

- The real BCC+ Florescent/ Fluorescent filter's exact channel gains, response curve and film-stock modeling are undocumented; the parallel red/blue gain of 1 + 0.45t, symmetric -100..100 range and 0 default are clean-room approximations and not pixel-identical to Continuum.
- Gains operate in sRGB-encoded values and clip at 1, so strong corrections on bright neutral highlights can tint toward magenta.
- The plugin/slug spelling `florescent` follows the NinoCut catalog request; the official documentation URL is `bcc-plus-fluorescent`.

## Presets

- `mild_correction` — Temperature 30, full effect.
- `office_fluorescent` — Temperature 60.
- `strong_green_cast` — Temperature 85.
- `max_correction` — Temperature 100.
- `half_mix` — Temperature 70, Mix with Original 50.
- `subtle_correction` — Temperature 20.
- `creative_green_cast` — Temperature -25 for an intentional green look.

## Build

`Build.exe --dir plugins\bcc_florescent --check --json` then `Build.exe --dir plugins\bcc_florescent --out <path>\plugin.wasm --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
