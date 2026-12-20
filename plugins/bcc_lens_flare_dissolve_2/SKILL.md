---
name: mainfx-bcc-lens-flare-dissolve-2
description: mainfx-bcc-lens-flare-dissolve-2 usage notes for the NinoCut MainFX suite.
---

# BCC+ Lens Flare Dissolve

Use `com.themikudev.mainfx.bcc_lens_flare_dissolve_2` for a clean-room BCC+ Lens Flare Dissolve transition: an automatically evolving analytic lens flare with core, halo, anamorphic streak, rays, axis ghosts, edge flare, sampled occlusion, direct fBm noise and smooth flicker over a cross-dissolve. Required input: `--effect-input to=<image>`. Output rgba8, same dimensions.

## Key parameters
- `completion` 0..100 (default 0; exact 0 = source, 100 = `to`, both early-out and bypass flare/noise/flicker).
- Flare: `blend` Add/Screen; `flare_color` #ffe9c4; `flare_brightness` 0..400%; `flare_pos` [0.3, 0.34], `flare_pivot` [0.5, 0.5]; `flare_scale` 0.1..4; `flare_aspect` 0.25..4; `flare_angle` -180..180; `flare_softness` 0..100%.
- Occlusion: `occlusion_channel` Luma/Red/Green/Blue, `occlusion_invert`, `occlusion_threshold` 0..100% (default 55), `occlusion_softness` 0..100%.
- Flicker / Edge / Noise: `flicker_amount` 0..100%, `flicker_speed` 0..20; `edge_flare_amount`, `edge_flare_size` 0..100%; `noise_amount`, `noise_scale` 1..100, `noise_x_offset`/`noise_y_offset` -100..100, `noise_detail` int 1..8, `noise_texture`, `noise_softness` 0..100%.
- Animation Tuning: `ease_in`, `ease_mid`, `ease_out`, `dissolve_duration` 0..100%.

## Presets
`warm_classic`, `cool_anamorphic`, `soft_screen`, `aggressive_ghosts`, `late_ease_mid`.

## Notes
- Single pass, nearest sampling only. Active path: 3 occlusion channel samples per clip, 2 fBm calls (1 + 1..8 octaves), 5 ghost distance evaluations, 2 sine flicker terms; independent of image size and radius.
- Clean-room approximations: flare is an analytic procedural model (no vendor sprites or 3D scene); the vendor Color Correct group and OSC/GPU selectors are not modelled. Defaults/ranges are MainFX choices. See README.md.
- Fuel: host budget `min(2,000,000,000, 200,000,000 + width*height*1024)`; exact 0/100 completion returns source/`to` immediately.
- Example: `--effect-plugin com.themikudev.mainfx.bcc_lens_flare_dissolve_2 --effect-preset warm_classic --effect-params '{"completion":50}' --effect-input to=shot2.png`.
