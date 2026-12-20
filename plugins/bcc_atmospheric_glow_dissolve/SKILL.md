---
name: mainfx-bcc-atmospheric-glow-dissolve
description: mainfx-bcc-atmospheric-glow-dissolve usage notes for the NinoCut MainFX suite.
---

# BCC+ Atmospheric Glow Dissolve

Use `com.themikudev.mainfx.bcc_atmospheric_glow_dissolve` for a clean-room BCC+ Atmospheric Glow Dissolve: a midpoint-peaked film glow with optional volumetric rays, procedural smoke/fog, prism fringing, film grain, on-lens orbs, vignette and post color correction over an underlying dissolve. Required input: `--effect-input to=<image>` (source = outgoing clip, `to` = incoming clip). Output rgba8, same dimensions.

## Key parameters (73)
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, early-outs bypass all work).
- Glow Group: `view` Output | Glow | Threshold (Output), `intensity` 0..400% (100), `glow_color` (#ffffff), `radius` 1..300 px (48; 5-tap cross), `threshold` 0..100% (55), `glow_from_alpha` Color | Alpha | Color + Alpha (Color), `glow_under_source` (false), `glow_blend` Screen | Add | Lighten | Overlay (Screen), `red_scale`/`green_scale`/`blue_scale` 0.25..4 (1; per-channel glow radius).
- Volumetric Rays Group: `rays_enable` (false), `rays_pre_post` Pre Glow | Post Glow, `rays_blend` Screen | Add, `rays_length` 0..100% (40), `rays_brightness` 0..400% (100), `rays_color` (#fff1d0), `rays_threshold` 0..100% (60), `ray_source` vec2 [0.5, 0.35], `ray_drift` -100..100% (0).
- Smoke/Fog Group: `atmosphere_enable` (false), `atmosphere_config` Pre Glow | Post Glow | Smoky Rays, `smoke_opacity` 0..100% (35), `smoke_color` (#8a94a6), `smoke_scale` 0.25..8 (1.5), `fog_opacity` 0..100% (25), `fog_color` (#dfe8f5), `fog_scale` 0.25..8 (0.8), `noise_speed` 0..10 (1), `noise_seed` 0..9999 (1).
- Prism Group: `prism_enable` (false), `prism_amount` 0..100% (20), `prism_weight` 0..100% (60), `prism_short_color` (#3366ff), `prism_mid_color` (#33cc66), `prism_long_color` (#ff4433).
- Grain Group: `grain_enable` (false), `grain_monochrome` (true), `grain_size` 1..10 px (2), `grain_amount` 0..100% (12), `grain_animate` (true), `grain_seed` 0..9999 (7).
- The Orbs Group: `orbs_enable` (false), `orbs_count` 1..8 (5), `orbs_intensity` 0..100% (40), `orbs_scale` 0.1..4 (1), `orbs_falloff` 0..100% (60), `orbs_color` (#ffe6b0), `orbs_speed` 0..10 (1), `orbs_seed` 0..9999 (3), `orbs_blend` Screen | Add.
- Vignette Group: `vignette_enable` (false), `vignette_color` (#000000), `vignette_opacity` 0..100% (50), `vignette_size` 0..100% (55), `vignette_softness` 0..100% (40), `vignette_roundness` 0..100% (100).
- Post Color Correct Group: `cc_enable` (false), `hue` -180..180 (0), `saturation` 0..400 (100), `brightness` -100..100 (0), `contrast` 0..400 (100), `gamma` 0.1..4 (1), `temperature` -100..100 (0), `cyan_magenta` -100..100 (0), `red`/`green`/`blue` 0..400 (100).
- Animation Tuning: `ease_in`, `ease_mid`, `ease_out` 0..100 (0), `dissolve_duration` 0..100 (100).

## Presets
`classic_glow`, `golden_rays`, `smoky_fog`, `lens_orbs_night`, `prismatic_grain`, `warm_vignette`, `full`.

## Notes
- Two full-frame passes (`ag_mix`, `ag_glow`) plus final shader. Bounded taps only: glow 5 taps x 3 channels, rays 4 taps x 3 channels, prism 3 pass reads; smoke/fog are direct 2/3-octave `fbm2`, grain uses `hash2`, orbs loop at most 8 times. Each optional group is skipped when disabled, keeping fuel low; defaults/typical presets fit the host budget (200M + 1024 per pixel, capped at 2B). On very large frames with every group enabled, reduce simultaneous groups or `orbs_count` if fuel exhaustion is reported.
- Clean-room approximations: simplified 73-parameter model of the 134-control/12-group filter; smoke/fog are FBM (no sprites), rays sample the glow thresholded source, prism is 3 radial channel shifts with colored tint, grain/orbs/vignette/color-correct are simplified, HUD/shared host controls omitted. Details in README.md.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_atmospheric_glow_dissolve --effect-preset golden_rays --effect-params '{"completion":45}' --effect-input to=shot2.png`.
