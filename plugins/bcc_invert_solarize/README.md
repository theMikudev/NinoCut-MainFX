# BCC Invert Solarize

NinoCut MainFX effect `com.themikudev.mainfx.bcc_invert_solarize` — clean-room NinoCut DSL v3 remake of Boris FX Continuum 2027 **BCC Invert Solarize** (catalog `fx-bcc-bcc-color-and-tone-bcc-invert-solarize`, category BCC Color and Tone). Written only from public documentation; no Boris FX source code, factory presets or assets were used or copied.

## Documented behavior

Official documentation consulted: <https://borisfx.com/documentation/continuum/bcc-invert-solarize/> (plus the Continuum 2027 effects list and shared-controls notes referenced from it). The page states: "The BCC Invert Solarize filter, part of the BCC Color & Tone category, inverts one or more channels in the source image." It lists two Effect controls:

- **Channels** — "specifies which channels to invert. You can choose RGB; RGBA (RGB and Alpha); Alpha; any combination of Red, Green, and Blue; Luminance; Hue; Saturation; or Lightness."
- **Mix with Original** — "Blends the source and filtered images. Use this parameter to animate the effect from the unfiltered to the filtered image without adjusting other settings, or to reduce the effect of the filter by mixing it with the source image."

The consulted docs do **not** state numeric defaults, ranges, or the internal math for Luminance/Hue/Saturation/Lightness, and they document no threshold/solarize control. Continuum's factory presets, Mocha masking, Pixel Chooser, Compare Mode, GPU Rendering selectors and host common controls are outside this single-shader plugin.

## NinoCut clean-room choices (not stated by the docs)

- `channels` default is **RGB** (classic negative). The 13 options are: `RGB`, `RGBA`, `Alpha`, `Red`, `Green`, `Blue`, `Red and Green`, `Red and Blue`, `Green and Blue`, `Luminance`, `Hue`, `Saturation`, `Lightness`.
- `mix_with_original` is **0..100** (percent), default **0**, where **0 = fully filtered** and **100 = original image** (the conventional BCC/Adobe meaning of this control).
- **Solarize extension (clean-room, implied by the effect name):** the documentation describes only channel inversion, so two optional controls were added to give the "Solarize" half of the name a meaning without changing documented defaults: `solarize_threshold` (0..1, default 0.5) and `solarize_amount` (0..100 %, default **0 = off**). With the default `solarize_amount = 0` the shader performs exactly the documented channel inversion plus Mix with Original. Both controls are explicitly NinoCut additions, not documented Continuum controls.

## Exact formulas

Input is premultiplied RGBA8 `(r, g, b, a)` in 0..1. Straight color is recovered first: `s = clamp(rgb / a, 0, 1)` for `a > 0`, and `s = (0, 0, 0)` for `a = 0`.

### Stage 1 — Channels (documented)

Let `s = (R, G, B)` and `a` be the unpremultiplied input.

| Channels option | Formula on straight RGB / alpha |
| --- | --- |
| `RGB` | `R' = 1 - R`, `G' = 1 - G`, `B' = 1 - B`; alpha unchanged |
| `RGBA` | RGB inverted as above and `a' = 1 - a` |
| `Alpha` | `a' = 1 - a`; straight RGB unchanged |
| `Red`, `Green`, `Blue` | only that channel becomes `1 - value` |
| `Red and Green`, `Red and Blue`, `Green and Blue` | the two named channels become `1 - value` |
| `Luminance` | `Y = 0.299 R + 0.587 G + 0.114 B`; `d = 1 - 2Y`; `(R', G', B') = clamp((R, G, B) + d, 0, 1)`. This maps luma to `1 - Y` and keeps the chroma offsets (gamut-clamped). |
| `Hue` | convert RGB to HSL; `H' = mod(1 - H, 1)`, `S' = S`, `L' = L`; convert back to RGB |
| `Saturation` | convert RGB to HSL; `S' = 1 - S`, `H' = H`, `L' = L`; convert back to RGB |
| `Lightness` | convert RGB to HSL; `L' = 1 - L`, `H' = H`, `S' = S`; convert back to RGB |

HSL conversion (standard colorsys-style RGB↔HSL in the RGB cube, not a color-managed transform):

- RGB→HSL: `M = max(R, G, B)`, `m = min(R, G, B)`, `L = (M + m) / 2`, `d = M - m`. If `d > 1e-5`: `S = d / (1 - |2L - 1|)` and `H = (mod((G - B)/d, 6))/6` when `M = R`, `H = ((B - R)/d + 2)/6` when `M = G`, `H = ((R - G)/d + 4)/6` when `M = B`; otherwise `H = S = 0`. `H` is normalized to 0..1.
- HSL→RGB: `C = (1 - |2L - 1|) S`, `Hp = 6H`, `X = C (1 - |mod(Hp, 2) - 1|)`, piecewise `(C, X, 0)`, `(X, C, 0)`, `(0, C, X)`, `(0, X, C)`, `(X, 0, C)`, `(C, 0, X)` for `Hp` in `[0,1) … [5,6)`, then `+ (L - C/2)` and clamp to 0..1.

### Stage 2 — Solarize (clean-room extension, off by default)

Let `amt = clamp(solarize_amount, 0, 100) / 100` and `T = clamp(solarize_threshold, 0, 1)`. Stage-1 RGB is `(er, eg, eb)`; alpha is untouched.

- If `amt > 0`, compute the stage-1 Rec.601 luma `L = 0.299 er + 0.587 eg + 0.114 eb`.
- If `L > T`: `er' = mix(er, 1 - er, amt)`, `eg' = mix(eg, 1 - eg, amt)`, `eb' = mix(eb, 1 - eb, amt)`; else unchanged. The threshold is a hard step (classic darkroom/Photoshop-style solarize), with no smoothing.

Because the stage runs on the inverted result, `channels = RGB`, `solarize_amount = 100`, `solarize_threshold = 0.5` (the `solarize` preset) equals canonical 50% solarize of the source: a source pixel with luma `L0 >= 0.5` ends up inverted (`1 - s`), while a pixel with `L0 < 0.5` is inverted and solarized back to the source `s`.

### Stage 3 — Mix with Original (documented)

`k = clamp(mix_with_original, 0, 100) / 100`. With stage-1/2 straight RGB `(er, eg, eb)` and alpha `ea`:

- `out.rgb = mix((er, eg, eb) * ea, in.rgb, k) = (1 - k) * (er, eg, eb) * ea + k * in.rgb`
- `out.a = mix(ea, in.a, k)`

The plugin writes premultiplied RGBA, so the filtered straight color is multiplied by the filtered alpha `ea` before mixing with the premultiplied source.

### Worked examples

- `RGB` negative, opaque pixel `(0.2, 0.4, 0.6, 1.0)` → straight `(0.8, 0.6, 0.4)` → output `(0.8, 0.6, 0.4, 1.0)`.
- `RGBA` on premultiplied `(0.1, 0.2, 0.3, 0.5)` (straight `(0.2, 0.4, 0.6)`) → filtered straight `(0.8, 0.6, 0.4)`, alpha `0.5` → premultiplied output `(0.4, 0.3, 0.2, 0.5)`.
- `Alpha` on premultiplied `(0.5, 0.5, 0.5, 0.5)` (straight `(1, 1, 1)`) → alpha `1 - 0.5 = 0.5`, straight RGB kept `(1, 1, 1)`, output `(0.5, 0.5, 0.5, 0.5)`; an opaque pixel becomes fully transparent (output RGB 0).
- `Hue` on pure green `(0, 1, 0)` → HSL `H = 1/3` → `H' = 2/3` → pure blue `(0, 0, 1)`; pure red (`H = 0`) maps to `H' = 0` (red itself) under `mod(1 - H, 1)`.

## Alpha, color and limits

- Color operations run on unpremultiplied RGB; results are re-premultiplied by the resulting alpha. Fully transparent inputs contribute no RGB.
- Output format is RGBA8, dimensions same as source. Values are clamped/quantized by the RGBA8 output.
- One source tap per pixel, closed-form, no loops, no extra passes or buffers, no extra inputs, deterministic. Fuel use is far below the 200M/frame budget.
- **Approximations / caps:** HSL is computed directly on encoded RGB (no linear-light or wide-gamut color management); Luminance uses Rec.601 coefficients; solarize uses a hard luminance threshold; Mix with Original and solarize work in the straight RGBA8 domain before quantized output. No HDR (16/32-bit float) output pipeline, Mocha/Pixel Chooser masks, Compare Mode, GPU rendering selector, or Continuum factory presets.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| channels | enum | "RGB" | RGB, RGBA, Alpha, Red, Green, Blue, Red and Green, Red and Blue, Green and Blue, Luminance, Hue, Saturation, Lightness | Which channels to invert: RGB; RGBA (RGB and Alpha); Alpha; any combination of Red, Green and Blue (Red, Green, Blue, Red and Green, Red and Blue, Green and Blue); Luminance; Hue; Saturation; or Lightness. |
| mix_with_original | float | 0 | 0..100 (percent) | Blends the filtered image with the source: 0 = fully filtered, 100 = original. |
| solarize_threshold | float | 0.5 | 0..1 | Clean-room solarize extension: luminance (Rec.601) above which the inverted RGB is solarized (per-channel inverted again). Only active when solarize_amount > 0; default 0.5. |
| solarize_amount | float | 0 | 0..100 (percent) | Clean-room solarize extension implied by the effect name (not in the consulted docs): 0 = off (documented pure channel inversion), 100 = full solarize of pixels above solarize_threshold. |

## Presets

| Preset | Description |
| --- | --- |
| `negative` | Classic RGB negative (channels RGB, mix 0, solarize off). |
| `solarize` | Canonical 50% solarize of the source: RGB invert + solarize amount 100 at threshold 0.5. |
| `soft_negative` | RGB negative blended 50% with the original. |
| `luminance_invert` | Invert Rec.601 luminance while keeping chroma offsets. |
| `hue_complement` | Rotate HSL hue to its complement, keeping saturation and lightness. |
| `alpha_only` | Invert alpha only; straight RGB kept and re-premultiplied. |

## Build

```pwsh
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_invert_solarize' --check --json
& 'D:\fx\ninocut-sdk-v1.5.1\plugin-sdk\Build.exe' --dir 'D:\fx\NinoCut-MainFX\plugins\bcc_invert_solarize' --json
```

License MIT. Original clean-room NinoCut DSL v3 implementation.
