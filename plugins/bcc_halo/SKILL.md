---
name: mainfx-bcc-halo
description: mainfx-bcc-halo usage notes for the NinoCut MainFX suite.
---

# BCC+ Halo

Use `com.themikudev.mainfx.bcc_halo` to lower contrast, add a diffused halo and layer a highlight mist glow (Add/Screen) with an optional Color Correct grade and diagnostic matte view.

## Key parameters
- `view`: Output (default) or Matte (blurred highlight-extraction matte).
- Halo Group: `blur_x`, `blur_y` 0..100 px (default 12) with `blur_gang` (default on), `opacity` 0..100% (default 45).
- Mist Group: `mist_blend` (Add, Screen; default Screen), `mist_brightness` 0..400% (default 70; 0 disables mist), `mist_blur_x`, `mist_blur_y` 0..100 px (default 30) with `mist_blur_gang` (default on), `mist_color` (default #ffffff).
- Color Correct Group: `hue`, `saturation`, `brightness`, `contrast`, `gamma`, `temperature`, `cyan_magenta`, `red`, `green`, `blue` (all default 0).
- Matte Group: `matte_position` (default 55), `matte_range` (default 25), `matte_blur` (default 10) build the mist highlight threshold; `mix_with_original` 0..100% (default 0; 100 = original); `gpu_rendering` is a documented no-op.

## Presets
`soft_halo`, `dreamy_glow`, `warm_mist`, `cool_halo`, `subtle_skin`, `high_key_mist`, `matte_view`.

## Notes
- 5 passes total (halo_h, halo_v, mist_h, mist_v, final shader), 5 nearest taps per blur pass, alpha preserved, RGBA8 source-sized output.
- Early-outs: copy/zero in passes when a sigma <= 0.25 px, Opacity = 0 or Brightness = 0; identity when Mix = 100 or all controls are neutral.
- Defaults, threshold window, kernel spread and Color Correct formulas are clean-room approximations (see README.md).
