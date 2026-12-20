---
name: mainfx-bcc-diffusion
description: mainfx-bcc-diffusion usage notes for the NinoCut MainFX suite.
---

# BCC+ Diffusion

Use `com.themikudev.mainfx.bcc_diffusion` to add atmospheric diffusion that lowers contrast and blooms highlights or shadows, with a built-in procedural grain texture.

## Key parameters
- `view`: Output (default), Matte (glow-source luma mask), Texture (procedural texture layer).
- `amount` 0..100% (default 45), `blur` 0..100% (default 35; spacing = blur/100 x 0.06 x min(width,height) px, capped 128 px).
- `target`: Highlights (default), Shadows, Both; `position` 0..100% (default 55) threshold/pivot, `range` 0..100% (default 35) ramp width, `color` tint (default #ffffff).
- Texture: `texture_scale` 0..100% (default 40; cells 2..96 px), `texture_amount` 0..100% (default 25; 0 = even glow, 100 = 0.6..1.4 modulation).
- `contrast`, `saturation` -100..100 (default 0), `mix_with_original` 0..100%, `gpu_rendering` parity-only.

## Presets
`neutral`, `soft_atmosphere`, `highlight_bloom`, `shadow_mist`, `full_diffusion`, `grainy_film`, `coarse_texture`, `warm_portrait`, `matte_view`, `texture_view`.

## Notes
- Single pass, 5-tap nearest cross kernel, source-sized RGBA8, alpha preserved; Amount 0 or Mix 100 early-outs in Output view.
- The official Continuum texture library is replaced by procedural value noise; all non-View controls are clean-room (see README.md).
