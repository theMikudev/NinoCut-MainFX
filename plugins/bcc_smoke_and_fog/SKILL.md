---
name: mainfx-bcc-smoke-and-fog
description: BCC+ Smoke and Fog (bcc_smoke_and_fog) usage notes for the NinoCut MainFX suite.
---

# BCC+ Smoke and Fog

Use `com.themikudev.mainfx.bcc_smoke_and_fog` — Adds evolving fog and smoke by evaluating two domain-warped fBm noise fields in frame-relative coordinates. Fog is shaped by scale/contrast/level/speed and composited with Normal, Add or Screen; smoke is shaped by a procedural sprite style, coherence, density and contrast and composited over the fog. Optional matte and Use Source Alpha gate density; alpha is preserved.

## Quick use

- Presets: `wispy_morning`, `dense_fog_bank`, `rolling_smoke`, `turbulent_storm`, `night_haze`, `full_mix`.
- Params: `smoke_sprite`, `smoke_speed`, `smoke_opacity`, `smoke_contrast`, `smoke_color`, `smoke_coherence`, `smoke_scale`, `smoke_density`, `fog_opacity`, `fog_scale`, `fog_contrast`, `fog_color`, `fog_level`, `fog_speed`, `use_source_alpha`, `fog_blend`, `random_seed`, `mix_with_original`, `gpu_rendering`.
- Input: `matte` (matte, optional).
- Output: `rgba8`, dimensions `same`, premultiplied RGBA; alpha is preserved.

## Notes

- Two independent animated layers: fog (composited first with `fog_blend`: Normal, Add or Screen) and smoke (Normal mix over the result). Both use deterministic `random_seed` and NinoCut `time`, so identical frame/time/params reproduce identical output.
- Fog: `fog_opacity`, `fog_color`, `fog_scale` (larger = bigger banks), `fog_contrast` (0 soft veil .. 100 defined banks), `fog_level` (fBm octaves 1..8), `fog_speed` (animatable, negative allowed).
- Smoke: `smoke_sprite` = Billows | Wispy | Dense | Turbulent (procedural style, octave bias and frequency), `smoke_opacity`, `smoke_color`, `smoke_contrast`, `smoke_scale`, `smoke_density` (octaves 1..8, biased by style), `smoke_speed`, `smoke_coherence` (high = smooth cohesive evolution, low = independent billows).
- `use_source_alpha` gates fog density by source alpha; output alpha is always preserved. Optional `matte` input (--effect-input matte=<image>) gates both layers; omit for full frame.
- Presets: `wispy_morning`, `dense_fog_bank`, `rolling_smoke`, `turbulent_storm`, `night_haze`, `full_mix`.
- Early-outs: both opacities 0, mix_with_original 100, or transparent source. Animate opacity/speeds/mix; scale/contrast/colors are animatable floats, octaves are ints.
- Clean-room approximation: vendor smoke sprites are replaced by procedural fBm styles; fuel is bounded (max 20 fBm octaves per pixel; defaults 11). `gpu_rendering` is compatibility-only.
