# BCC+ High Contrast

NinoCut MainFX effect `com.themikudev.mainfx.bcc_high_contrast` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ High Contrast** (BCC Color and Tone). Built only from public documentation and research notes; no Boris FX code, binaries or presets were used.

## Behavior

Lets you produce an extremely high-contrast image with a simple four-control set: Contrast, Amount, Mix with Original and GPU Rendering. Every pixel is processed independently with closed-form math (zero taps, zero loops).

### Documented controls

The public Continuum page lists **Contrast** ("Sets the amount of contrast to be applied to the scene"), **Amount** ("Sets the mix amount between the original and filtered version"), **Mix with Original** and **GPU Rendering** (Default, 16 Bit Float, 32 Bit Float, Disabled). No numeric defaults or formulas are published; the choices below are clean-room.

### Clean-room formulas and defaults

1. **Input**: straight RGB `rgb = premultiplied RGB / alpha` (0 when alpha = 0), clamped 0..1.
2. **Contrast** (0..100%, default 50): `c = Contrast/100`, `gain = 1 + 3c`. Linear step around mid-gray: `lin = clamp((rgb - 0.5) * gain + 0.5, 0, 1)`. Smoothstep S-curve: `s = smoothstep(0, 1, lin)` (3t² - 2t³). Filtered value: `y = mix(lin, s, 0.75c)`. At c = 0, y = rgb; at c = 0.5 (default), gain is 2.5x with a 37.5% S-curve blend; at c = 1, gain is 4x with a full S-curve blend.
3. **Amount** (0..100%, default 100): `a = mix(source, y, Amount/100)` — 0 = original, 100 = fully filtered.
4. **Mix with Original** (0..100%, default 0): `final = clamp(mix(a, source, Mix/100), 0, 1)` — 0 = full effect, 100 = original.
5. **Neutral early-out**: if Contrast = 0, Amount = 0 or Mix with Original = 100, the input is left untouched. Alpha is never modified and the result is re-premultiplied.

`gpu_rendering` is accepted for parity only and does not change output. Mocha/Pixel Chooser masks, Compare Mode and other host-level controls are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| contrast | float | 50 | 0..100 % | Contrast strength; 0 neutral, 100 extreme. |
| amount | float | 100 | 0..100 % | Blend original (0) to filtered (100). |
| mix_with_original | float | 0 | 0..100 % | Blend result back toward original; 100 = original. |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility control, no visual effect. |

## Alpha

Straight RGB is recovered by unpremultiplying, processed, clamped and re-premultiplied by the untouched alpha. Fully transparent pixels remain transparent black.

## Performance and limits

Single shader pass, zero texture taps, zero loops; a few closed-form arithmetic operations and two smoothsteps per channel. Deterministic, non-temporal, RGBA8 output at source dimensions.

## Approximations

- The true BCC+ High Contrast transfer curve is undocumented; the 1 + 3c linear gain, smoothstep S-curve blend (0.75c) and 50 default are clean-room approximations and not pixel-identical to Continuum.
- Amount and Mix with Original are implemented as two sequential blends as described, so using both compounds their fade-back.

## Presets

- `punchy` — default Contrast 50, Amount 100, Mix 0.
- `extreme` — Contrast 85, Amount 100.
- `maximum` — Contrast 100, Amount 100.
- `subtle_pop` — Contrast 25, Amount 75.
- `half_amount` — Contrast 70, Amount 50.
- `half_mix` — Contrast 60, Amount 100, Mix 50.
- `faded_back` — Contrast 75, Amount 100, Mix 70.

## Build

`Build.exe --dir plugins\bcc_high_contrast --check --json` then `Build.exe --dir plugins\bcc_high_contrast --out <path>\plugin.wasm --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
