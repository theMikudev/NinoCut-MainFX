---
name: mainfx-bcc-net
description: mainfx-bcc-net usage notes for the NinoCut MainFX suite.
---

# BCC+ Net

Use `com.themikudev.mainfx.bcc_net` for soft optical net diffusion that minimizes facial imperfections while keeping clarity, with a full Color Correct grade and Mix with Original.

## Key parameters
- Effect controls: `blur_x`, `blur_y` 0..100 px (default 18) with `blur_gang` (default on); `opacity` 0..100% (default 50) = amount of diffusion mixed into the original.
- Color Correct Group: `hue` (-180..180), `saturation`, `brightness`, `contrast`, `gamma` (positive lightens), `temperature` (+ cooler/bluer, - warmer/redder), `cyan_magenta` (+ magenta, - cyan), `red`, `green`, `blue` (all default 0), `mix_with_original` 0..100% (default 0; 100 = original).
- `gpu_rendering`: documented no-op for NinoCut WASM.

## Presets
`soft_portrait`, `classic_net`, `dreamy_soft`, `anamorphic_net`, `crisp_glow`, `matte_fade`.

## Notes
- 3 passes total (net_h, net_v, final shader), 5 nearest taps per blur pass, alpha preserved, RGBA8 source-sized output.
- Order: diffusion mix (Opacity) -> Color Correct group -> Mix with Original.
- Early-outs: copy in blur passes when a sigma <= 0.25 px, both axes 0, or Opacity 0; identity when Mix = 100 or the effect is neutral.
- Defaults, sigma-spread kernel and Color Correct formulas are clean-room approximations (see README.md).
