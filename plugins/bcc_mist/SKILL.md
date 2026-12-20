---
name: mainfx-bcc-mist
description: mainfx-bcc-mist usage notes for the NinoCut MainFX suite.
---

# BCC+ Mist

Use `com.themikudev.mainfx.bcc_mist` to lower contrast, bloom highlights with a colored mist glow and gently soften skin details.

## Key parameters
- `view`: Output (default) or Matte (diagnostic highlight matte).
- Effect controls: `softness` 0..100% (default 30; 5-tap edge-aware smoothing, 0 skips the taps), `contrast_reduction` 0..100% (default 25; mid-gray compression + 0.04 shadow lift).
- Mist Group: `blend` Screen (default) or Add, `brightness` 0..200% (default 100; 0 skips the glow taps), `blur_x`/`blur_y` 0..100% (default 30; radius = value/100 x 0.07 x min(width,height) px, capped 128 px), `blur_gang` (default on; Blur Y follows Blur X), `color` (default #ffffff).
- Matte Group: `position` 0..100% (default 55), `range` 0..100% (default 40), `matte_blur` 0..100% (default 10; widens the ramp), `mix_with_original` 0..100%, `gpu_rendering` parity-only.

## Presets
`soft_mist`, `neutral`, `dreamy_glow`, `skin_softening`, `cool_haze`, `warm_halation`, `anamorphic_mist`, `low_contrast_film`, `matte_view`.

## Notes
- Single pass, source-sized RGBA8, alpha preserved; two bounded 5-tap nearest kernels; zero softness/brightness/contrast reduction or mix 100 early-outs in Output view.
- Only View is officially documented; all other controls and formulas are clean-room approximations (see README.md).
