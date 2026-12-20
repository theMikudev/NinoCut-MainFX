# VintageColor3Strip

Clean-room NinoCut MainFX v3 implementation of the Boris FX Sapphire 2027 **VintageColor3Strip** effect (plug-in identifier `S_VintageColor3Strip`, Sapphire Film Effects & Grain / Stylize). Built only from the public catalog description in `research/parts/third_sapphire.md`. No Sapphire code was copied; the three-strip model is an original clean-room approximation.

## Behavior

Replicates the three-strip color film process used roughly 1935-1955: three separate strips were exposed through narrow color filters and complementary dyes were applied to the print, with an optional black-and-white key layer made from the green record (historically about 0.5 before 1945, 0.1 by default here). Grain and colour correction are available, plus diagnostic Show views and an optional mask blend.

## Parameters

| Name | Type | Default | Range / Options | Description |
| --- | --- | --- | --- | --- |
| amount | float | 1 | 0..4 | Blend amount; 0 = source, above 1 extrapolates (oversaturates). |
| key_layer_density | float | 0.1 | 0..2 | Key layer density from the green record; 0.5 = historically accurate pre-1945 key. |
| grain_amp | float | 0 | 0..4 | Film grain amplitude; 0 disables grain. |
| grain_blur | float | 0 | 0..1 | Mixes fine grain toward a coarser grain field. |
| brightness | float | 1 | 0..4 | Multiplies result brightness. |
| tint | color | #ffffff | color | RGB multiplier tint (channels clamped 0..4). |
| saturation | float | 1 | -2..10 | Saturation around Rec.709 luma. |
| offset_darks | float | 0 | -8..2 | Adds gray to darker regions, weighted by (1 - luma)^2. |
| show | enum | Result | Result, Pure Colors, Complementary Masks | Final result or process mattes. |
| use_mask | bool | false | bool | Blend through the optional mask input (NinoCut integration). |
| mask_use | enum | Luma | Luma, Alpha | Monochrome matte extraction. |
| blur_mask | float | 0.05 | 0..100 | Mask blur sigma in pixels (5-tap separable approximation). |
| invert_mask | bool | false | bool | Invert the matte. |

## Clean-room formulas and approximations

- **Pure colors matte (narrow-band separation):** for straight source RGB `s`, each record is sharpened against the other two primaries: `pureR = clamp(sR + 0.15 * (sR - 0.5 * (sG + sB)), 0, 1)` and analogously `pureG`, `pureB`. This is a compact stand-in for the narrower separation filters and sharper dyes of the era; fully neutral grays pass through unchanged and saturated colors become more pure.
- **Complementary masks:** `compC = 1 - pureC` per channel, i.e. the cyan/magenta/yellow dye absorption needed for each subtractive layer. Show "Complementary Masks" outputs this RGB matte; Show "Pure Colors" outputs the pure colors RGB matte. Show views are opaque and skip Amount/grading/mask.
- **Key layer:** the pre-1945 blank print carried a black-and-white duplicate of the green record. Clean-room density `key = clamp(Key Layer Density * 0.5 * pureG, 0, 1)` is subtracted equally from all three print channels: `printC = clamp(pureC - key, 0, 1)`. This lowers overall brightness and slightly shifts hue, matching the documented note that a 0.5 key layer improves contrast/sharpness while decreasing overall brightness.
- **Colour correction order:** `mix(source, print, Amount)` -> Brightness * Tint -> Saturation around Rec.709 luma `0.2126 R + 0.7152 G + 0.0722 B` -> Offset Darks adds `Offset * (1 - clamp(luma, 0, 1))^2` equally to R, G and B -> clamp 0..1.
- **Grain:** only evaluated when Grain Amp > 0. Three decorrelated value-noise fields (one per RGB channel) at base cell `max(0.35, 1.4 * min(w,h) / 540)` px; Grain Blur mixes fine and coarse fields (`cell * (1 + 4 * Grain Blur)`). Pattern changes every frame (`frame * 29.3`). Delta = `(2n - 1) * Grain Amp * 0.06`. No Grain Seed is documented for this effect.
- **Alpha and mask:** straight RGB is processed and re-premultiplied by source alpha. Mask (optional input role `matte`) is active when Use Mask Input is on and the input is supplied; Luma = Rec.709 luminance of straight mask RGB, Alpha = mask alpha; 5-tap separable Gaussian blur with sigma = clamp(Blur Mask, 0, 100) px; Invert Mask flips the matte. An all-zero Luma mask falls back to matte 1 because connected-input presence cannot be queried directly.
- **Caps and approximations:** Amount 0..4, Key Layer Density 0..2, Grain Amp 0..4, Grain Blur 0..1, Brightness 0..4, Tint channels 0..4, Saturation -2..10, Offset Darks -8..2, Blur Mask 0..100. The actual filter transmittance/dye absorption tables of 1930s film stocks are not documented publicly; the separation and key formulas above are original approximations, not a colorimetric simulation. Host UI-only controls (preset browser, Mocha/mask tracking, OCIO, widgets) are not part of this plugin.
- **Fuel:** 3 mask passes (early-out when the mask is inactive, no bilinear taps) + one final shader. Default path has no noise evaluations (Grain Amp 0); grain adds 6 value-noise fields (24 hash2 lookups) per pixel only when Grain Amp > 0. Bounded work fits the host fuel budget (200M + 1024 per pixel, capped at 2B).

## Presets

- **documented_defaults** - Documented Sapphire defaults.
- **historical_key_1939** - 0.5 key layer with lifted shadows.
- **vibrant_dye** - Rich, slightly warm, saturated print.
- **faded_print** - Softer lifted less saturated print.
- **grainy_technicolor** - Grainy Tech-style print.
- **pure_colors_view** - Diagnostic RGB pure colors matte.
- **masked_three_strip** - Mask-blended three-strip color.

## CLI example

```pwsh
ninocut render start project.json --output out/vintage3.png --frame 0 ^
  --effect-plugin com.themikudev.mainfx.sapphire_vintagecolor3strip --effect-preset vibrant_dye ^
  --session-id <ID> --json
```

## Build

```pwsh
Build.exe --dir . --check --json
Build.exe --dir . --out ..\..\..\ninocut-fx-test\wave8\sapphire_vintagecolor3strip\plugin.wasm --no-package --json
```

SDK: NinoCut plugin SDK 1.8.0 (manifest `ninocut.plugin/v3`, ABI `ninocut.effect/v2`). License: MIT.
