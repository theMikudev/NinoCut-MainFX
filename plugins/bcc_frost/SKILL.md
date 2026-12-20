---
name: mainfx-bcc-frost
description: mainfx-bcc-frost usage notes for the NinoCut MainFX suite.
---

# BCC+ Frost

Use `com.themikudev.mainfx.bcc_frost` to soften skin details with edge-aware smoothing, glow highlights with a colored mist and apply a full secondary color grade.

## Key parameters
- `view`: Output (default) or Matte (diagnostic highlight matte).
- `detail_smoothing` 0..100% (default 35): 5-tap edge-aware smoothing of blemishes/wrinkles; 0 skips the smoothing taps.
- Mist Group: `mist_blend` Screen (default) or Add, `mist_brightness` 0..200% (default 100; 0 skips the mist taps), `mist_blur_x`/`mist_blur_y` 0..100% (default 25; radius = value/100 x 0.07 x min(width,height) px, capped 128 px), `mist_blur_gang` (default on), `mist_color` (default #ffffff).
- Color Correct Group: `hue` -180..180, `saturation`, `brightness`, `contrast`, `gamma`, `temperature` (positive cooler/bluer), `cyan_magenta` (positive magenta), `red`, `green`, `blue` (-100..100, default 0).
- Matte Group: `matte_position` 0..100% (default 55), `matte_range` 0..100% (default 40), `matte_blur` 0..100% (default 10; widens the ramp), `mix_with_original` 0..100%, `gpu_rendering` parity-only.

## Presets
`soft_frost`, `neutral`, `dreamy_portrait`, `cool_winter_frost`, `warm_glow`, `crisp_skin`, `anamorphic_streak_mist`, `film_grade_frost`, `matte_view`.

## Notes
- Single pass, source-sized RGBA8, alpha preserved; two bounded 5-tap nearest kernels; smooth-skin + white-mist or zero-CC/zero-mist early-outs.
- All ranges, defaults and internal formulas are clean-room approximations (see README.md).
