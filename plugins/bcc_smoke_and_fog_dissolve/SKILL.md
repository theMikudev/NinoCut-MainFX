---
name: mainfx-bcc-smoke-and-fog-dissolve
description: mainfx-bcc-smoke-and-fog-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Smoke and Fog Dissolve

Use `com.themikudev.mainfx.bcc_smoke_and_fog_dissolve` for a clean-room BCC+ Smoke and Fog Dissolve: evolving direct-noise fog and smoke layers over a dissolve, with optional prismatic colour waves. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, prism bypassed at both).
- Smoke: `smoke_sprite` Billows/Wispy/Dense/Turbulent; `smoke_speed` -4..4; `smoke_opacity`, `smoke_contrast`, `smoke_coherence`, `smoke_scale`, `smoke_softness` 0..100%; `smoke_color`; `smoke_density` int 1..8.
- Fog: `fog_opacity`, `fog_scale`, `fog_contrast` 0..100%; `fog_color`; `fog_level` int 1..8; `fog_speed` -4..4; `fog_blend` Normal/Add/Screen; `fog_random` bool.
- Prism: `prism_enable`; `prism_amount` 0..100%; `prism_weight` 0..100% (0 stepped horizontal split, 100 smooth radial waves); `short_color` #0000ff, `mid_color` #00ff00, `long_color` #ff0000.
- Animation Tuning: `ease_in`, `ease_mid`, `ease_out`, `dissolve_duration` 0..100%.

## Presets
`morning_mist`, `dense_whiteout`, `wispy_ghost`, `turbulent_prism`, `random_embers`.

## Notes
- Two passes (`atmo` rgba32f + final shader), nearest sampling. Active cost: 2 fog fBm calls (2-octave warp + Fog Level field) and 2 smoke fBm calls (2-octave warp + style-biased Density field), plus optional 3 prism pass taps.
- Clean-room approximations: four procedural smoke styles replace vendor sprites; Prism Weight blends horizontal RGB split with radial dispersion; Color Correct and OSC/GPU controls are not modelled. Defaults/ranges are MainFX choices. See README.md.
- Fuel: host budget `min(2,000,000,000,200,000,000 + width*height*1024)`; exact 0/100 completion returns source/`to` immediately.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_smoke_and_fog_dissolve --effect-preset dense_whiteout --effect-params '{"completion":50}' --effect-input to=shot2.png`.
