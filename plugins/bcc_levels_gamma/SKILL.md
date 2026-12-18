---
name: mainfx-bcc-levels-gamma
description: mainfx-bcc-levels-gamma usage notes for the NinoCut MainFX suite.
---

# BCC Levels Gamma

Use `com.themikudev.mainfx.bcc_levels_gamma` to set input/output black and white points, adjust midtone gamma, or limit the curve to selected channels.

## Controls
- `input_black` / `input_white` (0..1, defaults 0 / 1): input levels mapped to black/white. Raising Input Black crushes dark noise; lowering Input White raises contrast. Defaults are neutral.
- `gamma` (0.1..10, default 1): midtone curve `t^(1/gamma)`; >1 brightens midtones, <1 darkens.
- `output_black` / `output_white` (0..1, defaults 0 / 1): output range for black/white (e.g. 0.063 and 0.92 for broadcast-legal levels).
- `channels`: `RGB`, `Red`, `Green`, `Blue`, `Red and Green`, `Red and Blue`, `Green and Blue`, `Difference`, `Alpha`.
- `mix_with_original` (0..100%, default 0): 0 = fully filtered, 100 = original source.

## Presets
`identity`, `crush_blacks`, `broadcast_legal`, `gamma_bright`, `gamma_dark`, `lifted_matte`, `red_channel_gamma`, `difference_detail`, `alpha_cleanup`, `half_mix_warm`.

## Notes
- Formula: `t = clamp((v - input_black) / (input_white - input_black), 0, 1)`; `out = output_black + t^(1/max(gamma, 0.01)) * (output_white - output_black)`; clamped 0..1. Degenerate input range acts as a hard threshold at Input Black.
- `Difference` outputs `|levels(v) - v|` for R, G, B. `Alpha` curves alpha and re-premultiplies straight RGB.
- Output is premultiplied RGBA8, same dimensions. No extra image/matte inputs are required.
- Animate `input_black`, `input_white`, `gamma`, `output_black`, `output_white` or `mix_with_original` with keyframes for fades or exposure animation; `channels` is not animatable.
