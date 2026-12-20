---
name: mainfx-bcc-spray-paint-noise
description: mainfx-bcc-spray-paint-noise usage notes for the NinoCut MainFX suite.
---

# BCC Spray Paint Noise

Use `com.themikudev.mainfx.bcc_spray_paint_noise` to spray a flat paint color (or optional paint_layer image) over a seeded percentage of pixels with random opacity and apply-mode blending (Continuum BCC Spray Paint Noise, BCC Art Looks).

## Key parameters
- `percentage` 0..100 (default 25; 0 = identity early-out); `paint_color` (default #e6e6e6); `min_opacity` / `max_opacity` 0..100 (default 35 / 100).
- `apply_mode` Normal | Add | Screen | Multiply | Overlay | Soft Light | Lighten | Darken (default Normal).
- `noise_seed` 0..9999 (default 1); `perturbation` 0..100 (default 0, jitters noise lookup up to +/-8 px); `perturbation_seed` 0..9999; `mix_with_original` 0..100.
- Optional input `paint_layer` (role image): when supplied, nearest straight RGB replaces Paint Color and its alpha scales paint opacity (detected with `input_available`).

## Presets
`fine_speckle`, `red_splatter`, `screen_mist`, `multiply_grit`, `overlay_gold`, `soft_light_haze`, `heavy_cyan_add`.

## Notes
- Single pass, zero loops, zero taps without paint_layer; at most 5 deterministic noise/hash calls per pixel. Clean-room approximations (blotch+speckle coverage mix, smoothstep edge 0.045, hash seeds, jitter amplitude) are documented in README.md.
- Opaque sources stay opaque; in transparent areas paint adds alpha. Omitted shared controls: GPU Rendering, PixelChooser/Mocha, Compare Mode.
