---
name: mainfx-bcc-optical-dissolve
description: mainfx-bcc-optical-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Optical Dissolve

Use `com.themikudev.mainfx.bcc_optical_dissolve` for a clean-room BCC+ Optical Dissolve: a power-law optical film dissolve from the source (A) to the required `to` input (B); bright B-side areas appear earlier than dark areas. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `opacity` 0..100 (0): mix level. 0 = A-side source, 100 = B-side `to` (both early-outs; missing `to` passes A through). Animate 0→100 over the transition.
- `power` 0.25..8 (2): power-law exponent. B-side straight luma `L` gives `e = power^(2L-1)` (bright B: e = power, earlier; dark B: e = 1/power, later) and B weight `w = 1 - (1 - opacity/100)^e`. `power = 1` = plain linear crossfade; `< 1` favors dark B areas arriving earlier.
- `gpu_rendering`: parity no-op.

## Presets
`start`, `quarter`, `halfway`, `three_quarter`, `complete`, `linear_half`, `highlight_bloom`, `gentle_film`.

## Notes
- One shader pass, no loops, 8 channel reads/pixel + 2 pow calls. Bounded fuel.
- Clean-room approximations: official docs list only Opacity (+ GPU Rendering). The clean-room Power control, the exact power formula and all defaults are MainFX choices. GPU Rendering and host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_optical_dissolve --effect-preset halfway --effect-input to=clipB.png`.
