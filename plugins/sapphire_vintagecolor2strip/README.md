# VintageColor2Strip

Clean-room NinoCut MainFX v3 implementation of the Boris FX Sapphire 2027 **VintageColor2Strip** effect (plug-in identifier `S_VintageColor2Strip`, Sapphire Film Effects & Grain / Stylize). Built from the public parameters and process description in `research/parts/third_sapphire.md`. No Sapphire code was copied; the two-strip model below is an original clean-room approximation.

## Behavior

Replicates the 1920s two-strip color film process. A scene was exposed twice, through a red filter and a blue-green filter, onto two monochrome film strips; each print was dyed (red dye on the red strip, cyan dye on the blue-green strip) and the dyed strips were recombined. The effect models both filter colours and both dye colours, offers intermediate Show views, film grain and colour correction, and blends through an optional mask.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 1 | 0..4 | Blend amount; 0 = source, above 1 extrapolates (oversaturates). |
| red_filter | color | #ff0000 | color | Red filter colour (0..1 per channel). |
| bluegreen_filter | color | rgb 0,1,0.5 | color | Blue-green (green) filter colour. |
| red_dye | color | #ff0000 | color | Red strip dye colour. |
| cyan_dye | color | rgb 0.02,1,0.91 | color | Cyan strip dye colour. |
| grain_amp | float | 0 | 0..4 | Film grain amplitude; 0 disables grain. |
| grain_blur | float | 0 | 0..1 | Mixes fine grain toward a coarser grain field. |
| brightness | float | 1 | 0..4 | Multiplies result brightness. |
| saturation | float | 1 | -2..10 | Saturation around Rec.709 luma. |
| offset_darks | float | 0 | -8..2 | Adds gray to darker regions, weighted by (1 - luma)^2. |
| show | enum | Result | Result, Red Strip, BlueGreen Strip, Red Dye, Cyan Dye | Final result or intermediate process views. |
| use_mask | bool | false | bool | Blend through the optional mask input (NinoCut integration). |
| mask_use | enum | Luma | Luma, Alpha | Monochrome matte extraction. |
| blur_mask | float | 0.05 | 0..100 | Mask blur sigma in pixels (5-tap separable approximation). |
| invert_mask | bool | false | bool | Invert the matte. |

## Clean-room formulas and approximations

- **Strip records (exposure through filters):** for straight source RGB `s`, `redRecord = clamp(dot(s, RedFilter), 0, 1)` and `blueGreenRecord = clamp(dot(s, BlueGreenFilter), 0, 1)`. With documented defaults the red strip sees only red, and the blue-green strip sees green plus half of blue. Each record is the monochrome image the real film strip would carry.
- **Dyes:** `redDyed = clamp(redRecord * RedDye, 0, 1)` and `cyanDyed = clamp(blueGreenRecord * CyanDye, 0, 1)`. Red Dye/Red Strip and Cyan Dye/BlueGreen Strip Show modes output these intermediate images opaque and before Amount/grading.
- **Recombine:** `processed = redDyed + cyanDyed` (so blue light contributes green + cyan dye even though there was no blue-sensitive strip, matching the documented "synthetic blue from the dyes"). `mixed = mix(sourceRGB, processed, Amount)` (Amount > 1 extrapolates past the processed result, oversaturating).
- **Colour correction order:** Brightness multiply -> Saturation around Rec.709 luma `0.2126 R + 0.7152 G + 0.0722 B` -> Offset Darks adds `Offset * (1 - clamp(luma, 0, 1))^2` equally to R, G and B (keeps black level stable at the top end, lifts/crushes darker regions) -> clamp 0..1.
- **Grain:** only evaluated when Grain Amp > 0. Three decorrelated value-noise fields (one per RGB channel) at base cell `max(0.35, 1.4 * min(w,h) / 540)` px; Grain Blur mixes the fine field with a coarse field at `cell * (1 + 4 * Grain Blur)`. Grain pattern changes every frame (`frame * 31.7`). Delta = `(2n - 1) * Grain Amp * 0.06`. There is no Grain Seed parameter in the documented controls, so the clean-room grain is frame-deterministic without a seed.
- **Alpha and mask:** straight RGB is processed and re-premultiplied by source alpha. Mask (optional input role `matte`) is active when Use Mask Input is on and the input is supplied; Luma = Rec.709 luminance of straight mask RGB, Alpha = mask alpha; 5-tap separable Gaussian blur with sigma = clamp(Blur Mask, 0, 100) px; Invert Mask flips the matte. An all-zero Luma mask falls back to matte 1 because input presence cannot be queried directly; supply a non-black mask.
- **Caps:** Amount 0..4, filter/dye channels 0..1 (filters) and 0..2 (dyes), Grain Amp 0..4, Grain Blur 0..1, Brightness 0..4, Saturation -2..10, Offset Darks -8..2, Blur Mask 0..100. Host UI-only controls (preset browser, Mocha/mask tracking, OCIO, on-screen widgets) are not part of this plugin.
- **Fuel:** 3 mask passes (early-out when the mask is inactive, no bilinear taps) + one final shader. Default path has no noise evaluations (Grain Amp 0); grain adds 6 value-noise fields (24 hash2 lookups) per pixel only when Grain Amp > 0. Work is bounded and fits the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Presets

- **documented_defaults** - Documented Sapphire defaults.
- **warm_two_strip** - Warmer cyan dye, brighter and richer.
- **high_contrast** - Crushed darks, stronger saturation.
- **soft_pastel** - Partially applied, lifted, less saturated print.
- **grainy_print** - Oversaturated two-strip with animated grain.
- **cyan_strip_view** - Diagnostic view of the cyan-dyed blue-green strip.
- **masked_two_strip** - Mask-blended two-strip color.

## CLI example

```pwsh
ninocut render start project.json --output out/vintage2.png --frame 0 ^
  --effect-plugin com.themikudev.mainfx.sapphire_vintagecolor2strip --effect-preset warm_two_strip ^
  --session-id <ID> --json
```

## Build

```pwsh
Build.exe --dir . --check --json
Build.exe --dir . --out ..\..\..\ninocut-fx-test\wave8\sapphire_vintagecolor2strip\plugin.wasm --no-package --json
```

SDK: NinoCut plugin SDK 1.8.0 (manifest `ninocut.plugin/v3`, ABI `ninocut.effect/v2`). License: MIT.
