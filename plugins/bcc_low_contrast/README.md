# BCC+ Low Contrast

NinoCut MainFX effect `com.themikudev.mainfx.bcc_low_contrast` — a clean-room, single-pass remake of the documented Boris FX Continuum 2027 effect **BCC+ Low Contrast** (BCC Color and Tone). Built only from public documentation and research notes; no Boris FX code, binaries or presets were used.

## Behavior

Spreads highlights into darker areas, lowers contrast and keeps bright areas bright. A luma-keyed matte controls where the effect acts; Light Brightness, Light Spread and Shadow Brightness shape the lifted, low-contrast look. Every pixel is processed independently with closed-form math (zero texture taps, zero loops).

### Documented controls

Public Continuum docs list **View** (Output, Matte, Spread), **Light Brightness**, **Light Spread**, **Shadow Brightness**, **Matte Group** — Position, Range, Blur — **Mix with Original** and **GPU Rendering** (Default, 16 Bit Float, 32 Bit Float, Disabled). The docs describe Matte as: "Wherever there is white in the matte is where the contrast adjustment will occur. Position pinpoints the color values used in the matte. Range increases or decreases the range of values in the matte. Blur blurs the matte." Numeric defaults/ranges are not published; the values below are clean-room choices.

### Clean-room formulas and defaults

1. **Input**: straight RGB = premultiplied RGB / alpha (0 when alpha = 0), clamped 0..1; `L = 0.2126R + 0.7152G + 0.0722B`.
2. **Matte** (Position 0..100% default 55, Range 0..100% default 30, Blur 0..100% default 20): `p = Position/100`, `half = max(Range/100 * 0.5 + Blur/100 * 0.25, 0.001)`, `matte = smoothstep(p - half, p + half, L)`. White marks highlight tones; Range widens the luma transition; Blur further softens/widens it. This single-pass version models Blur as edge softness in tone space instead of a spatial blur (no taps).
3. **Light Spread** (0..100%, default 50): `s = Light Spread/100`, exponent `e = 1 + (1 - s) * 2` (3 at 0, 1 at 100), `reach = (1 - L)^e`. Higher values let light reach deeper into dark tones.
4. **Gate**: `gate = max(matte, (1 - matte) * reach)`. Bright areas act through the white matte; darker areas away from the matte receive light in proportion to reach.
5. **Light Brightness** (0..100%, default 40): `lift = (Light Brightness/100) * gate * (1 - L) * 0.6`.
6. **Shadow Brightness** (-100..100%, default 0): `soff = (Shadow Brightness/100) * 0.35 * (1 - matte) * (1 - L)`. Positive lifts shadows, negative deepens them; highlights (matte = 1) are not affected.
7. **Output view**: screen the lift onto each channel and add the shadow offset: `out = clamp(1 - (1 - rgb) * (1 - lift) + soff, 0, 1)`. Screening never darkens highlights, so bright areas stay bright.
8. **Matte view**: grayscale diagnostic `matte` written to RGB. **Spread view**: grayscale diagnostic `clamp(gate * (1 - L), 0, 1)`, showing the light-spread contrast gradient.
9. **Mix with Original** (0..100%, default 0): `final = clamp(mix(source, result, 1 - Mix/100), 0, 1)`; 100 = original. Applies to all views.
10. **Neutral early-out**: in Output view with Light Brightness = 0 and Shadow Brightness = 0, the input is untouched. Alpha is never modified; the result is re-premultiplied.

`gpu_rendering` is accepted for parity only and never changes output. Mocha/Pixel Chooser masks, Compare Mode and host-level controls are not implemented.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| view | enum | Output | Output, Matte, Spread | Normal result or diagnostic grayscale views. |
| light_brightness | float | 40 | 0..100 % | Intensity of light spread into darker areas. |
| light_spread | float | 50 | 0..100 % | Reach of the light into darker tones. |
| shadow_brightness | float | 0 | -100..100 % | Shadow lift (positive) or darkening (negative). |
| mix_with_original | float | 0 | 0..100 % | 0 = full result, 100 = original. |
| matte_position | float | 55 | 0..100 % | Center luma of the highlight matte. |
| matte_range | float | 30 | 0..100 % | Luma range/transition width of the matte. |
| matte_blur | float | 20 | 0..100 % | Extra matte edge softness (tone-space approximation). |
| gpu_rendering | enum | Default | Default, 16 Bit Float, 32 Bit Float, Disabled | Compatibility only. |

## Alpha

Straight RGB is recovered by unpremultiplying, processed, clamped and re-premultiplied by the untouched alpha. Transparent pixels stay transparent black.

## Performance and limits

Single shader pass, zero texture taps, zero loops; closed-form arithmetic, one smoothstep and one pow per pixel. Deterministic, non-temporal, RGBA8 output at source dimensions.

## Approximations

- The real BCC+ Low Contrast spatial highlight-spread convolution and quality matte blur are undocumented and would require multi-pass sampling. This plugin uses a closed-form tone-domain spread/tone-screen model with a luma-keyed matte, so there is no true spatial bleed or halation between neighboring pixels.
- Blur widens the matte transition rather than blurring spatially; defaults, ranges and formulas are clean-room choices and not pixel-identical to Continuum.
- `gpu_rendering` has no visual effect in NinoCut.

## Presets

- `soft_diffusion` — default balanced lift (Light Brightness 40, Spread 50).
- `haze_lift` — strong milky spread with lifted shadows and a broad soft matte.
- `gentle_milk` — subtle wash with a higher matte position and slight shadow lift.
- `deep_shadows` — moderate spread with darker shadows (Shadow Brightness -20).
- `wide_spread` — spread 90 over a wide, soft matte.
- `tight_highlights` — short spread, high/narrow matte.
- `half_mix` — strong spread mixed 50% with the original.
- `matte_view` — diagnostic Matte grayscale.
- `spread_view` — diagnostic Spread contrast gradient.

## Build

`Build.exe --dir plugins\bcc_low_contrast --check --json` then `Build.exe --dir plugins\bcc_low_contrast --out <path>\plugin.wasm --json`.

License MIT. Original NinoCut DSL v3 shader; clean-room from public documentation only.
