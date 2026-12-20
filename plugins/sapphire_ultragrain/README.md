# UltraGrain

Clean-room NinoCut MainFX v3 implementation of the Boris FX Sapphire 2027 **UltraGrain** effect (plug-in identifier `S_UltraGrain`, Sapphire category Film Effects & Grain / Stylize). Built only from the public catalog description in `research/parts/third_sapphire.md`; no Sapphire code or assets were copied. The internal grain synthesis is an original clean-room approximation.

## Behavior

Adds simulated digital-camera grain to the source clip. Grain is generated per RGB channel from deterministic hash-based value noise, shaped by a per-channel tone curve (ambient grain amplitude depends on how dark/mid/bright the underlying pixel is), then scaled by Grain Amp and the channel amplitudes. Grain Size sets the grain cell size, Grain Blur (together with the per-channel relative blurs) smooths the grain by mixing the fine field toward a coarser field. Grain Mono makes R/G/B share one pattern. Grain Seed gives repeatable patterns and the pattern changes every frame. An optional mask input blends the result with the source.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| grain_amp | float | 1 | 0..2 | Scales the amplitude of all grain; 0 returns the source unchanged. |
| grain_size | float | 1 | 0.001..8 | Scales grain cell size. Base cell = max(0.2, 1.15 / Grain Size) pixels. |
| grain_blur | float | 0.00567 | 0..1 | Smooths grain by mixing the fine noise field toward a coarser field. |
| grain_amp_red | float | 3.29 | 0..20 | Red grain amplitude scale. |
| grain_amp_green | float | 3 | 0..20 | Green grain amplitude scale. |
| grain_amp_blue | float | 3.52 | 0..20 | Blue grain amplitude scale. |
| grain_blur_red | float | 0.572 | 0..4 | Relative red grain blur. |
| grain_blur_green | float | 0.561 | 0..4 | Relative green grain blur. |
| grain_blur_blue | float | 0.528 | 0..4 | Relative blue grain blur. |
| grain_amp_darks | float | 0.37 | 0..2 | Relative grain amplitude at source value 0. |
| grain_amp_mids | float | 1 | 0..2 | Relative grain amplitude at the channel's Midtone Pos. |
| grain_amp_brights | float | 0 | 0..2 | Relative grain amplitude at source value 1. |
| midtone_pos_red | float | 0.27 | 0..1 | Red tone-curve midtone position. |
| midtone_pos_green | float | 0.3 | 0..1 | Green tone-curve midtone position. |
| midtone_pos_blue | float | 0.31 | 0..1 | Blue tone-curve midtone position. |
| grain_mono | bool | false | bool | Use one shared grain pattern for R, G and B. |
| grain_seed | float | 0.123 | 0..10000 | Deterministic grain seed. |
| use_mask | bool | false | bool | Blend through the optional mask input (white = grain, black = source). |
| mask_use | enum | Luma | Luma, Alpha | How the mask becomes a monochrome matte. |
| blur_mask | float | 0.05 | 0..100 | Mask blur sigma in pixels (5-tap separable approximation). |
| invert_mask | bool | false | bool | Invert the matte after blurring. |

## Clean-room formulas and approximations

- **Noise fields:** `vn(ux, uy, ox, oy)` is a smooth value noise built from four `hash2` lattice values with smoothstep interpolation. Per channel: `fine = vn(x / cell + offx, y / cell + offy, seed + frameK, ...)`; `coarse = vn(x / (cell * (1 + 4 * smooth)) + offx, ...)`; `n = mix(fine, coarse, smooth * 0.85)`, where `smooth = clamp(12 * Grain Blur * (0.5 + Blur_c) + 0.08 * Blur_c, 0, 1)` (a clean-room reinterpretation of Grain Blur and the relative channel blurs). Cell = `max(0.2, 1.15 / Grain Size)` px.
- **Tone curve:** `tone(v) = v < pos ? mix(Darks, Mids, v / pos) : mix(Mids, Brights, (v - pos) / (1 - pos))`, with `pos = Midtone Pos_c`.
- **Grain delta:** `(2*n - 1) * Grain Amp * Amp_c * tone(s_c) * 0.0432` added to straight (un-premultiplied) channel value and clamped to 0..1. The 0.0432 constant is chosen so the documented default amplitudes (about 3..3.5) yield visible standard-definition-style grain while keeping Fuel modest; documented default amplitudes are kept verbatim.
- **Grain Mono:** shares one fine/coarse pattern across channels; each channel still applies its own smoothing factor, amplitude and tone curve, so set Amp RGB, Midtone Pos RGB and Blur RGB equal for true monochrome grain.
- **Seed and animation:** the pattern changes every frame (`frame * 23.17` mixed with the seed). There is no Jitter Frames control in UltraGrain; use keyframes or split renders if a held pattern is needed.
- **Alpha:** grain is added to straight RGB, clamped to [0, 1], re-premultiplied by source alpha, output alpha equals source alpha. Fully transparent pixels stay transparent black.
- **Matte:** optional input role `matte`, active only when Use Mask Input is on and the input is supplied. Luma mode uses Rec.709 luminance of straight RGB (un-premultiplied by mask alpha); Alpha mode uses mask alpha. Blur Mask applies a 5-tap Gaussian approximation with sigma = clamp(Blur Mask, 0, 100) px; Invert Mask flips the matte. Matte is sampled without a connected-input query, so an all-zero supplied mask falls back to matte 1 under Luma (luminance 0 would otherwise disable grain); all presets are unaffected.
- **Caps:** Grain Amp 0..2, Grain Size 0.001..8, Grain Blur 0..1, Amp RGB 0..20, Blur RGB 0..4, Darks/Mids/Brights 0..2, Midtone Pos 0..1, Seed 0..10000, Blur Mask 0..100. Host UI-only controls (preset browser, Mocha/mask tracking, OCIO) are outside this plugin.
- **Fuel:** 3 mask passes + final shader (4 of max 8 passes). Mask passes early-out when the mask is inactive (no bilinear taps). Default path evaluates 6 value-noise fields per pixel (24 hash2 lattice lookups); Grain Mono evaluates 2 shared fields. Grain Amp 0 is an identity early-out in the shader. Bounded work stays within the host budget (200M + 1024 per pixel, capped at 2B).

## Presets

- **documented_defaults** - Documented Sapphire defaults.
- **low_light_fine** - Finer, dark-weighted sensor grain.
- **heavy_8mm** - Large smoothed strong grain.
- **mono_clean** - Equal-channel monochrome grain.
- **soft_digital** - Gentle smoothed grain with lifted brights.
- **masked_grain** - Coarser grain blended through a blurred mask input.

## CLI example

```pwsh
ninocut render start project.json --output out/ultragrain.png --frame 0 ^
  --effect-plugin com.themikudev.mainfx.sapphire_ultragrain --effect-preset low_light_fine ^
  --session-id <ID> --json
```

## Build

```pwsh
Build.exe --dir . --check --json
Build.exe --dir . --out ..\..\..\ninocut-fx-test\wave8\sapphire_ultragrain\plugin.wasm --no-package --json
```

SDK: NinoCut plugin SDK 1.8.0 (manifest `ninocut.plugin/v3`, ABI `ninocut.effect/v2`). License: MIT.
