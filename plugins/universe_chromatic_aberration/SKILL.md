---
name: mainfx-universe-chromatic-aberration
description: mainfx-universe-chromatic-aberration usage notes for the NinoCut MainFX suite.
---

# Chromatic Aberration

Clean-room remake of Universe — Chromatic Aberration (catalog `fx-rg-universe-chromatic-aberration`, Distortions). Use `com.themikudev.mainfx.universe_chromatic_aberration` for optical RGB color fringing, radial lens distortion, pinwheel channel rotation, edge blur and lens-dirt textures.

## Key parameters
- Main: `center` vec2 (default [0.5,0.5]), `distortion_amount` -8..8, `uniform_scale` (default on), `scale_x`/`scale_y` 0.1..4, `rotation` -720..720 deg (per-channel rates 1.03/1.00/0.97), `gaussian_blur`/`radial_blur` 0..100, `lens_radius` 0..5000 px, `edge_falloff` 0..100, `blur_filter` (None/Cubic/Bilinear, default None).
- Color: `chromatic_saturation` 0..200 (default 100), `chromatic_tint` -100..100.
- Channels: `red_distortion`/`green_distortion`/`blue_distortion` -2..2 (negative bulges center), `red_scale`/`green_scale`/`blue_scale` 0.1..4, `additional_lens_distortion` 0..100, `flatten` 0..100, `process_alpha` (default off).
- Lens Texture: `lens_texture` None|Salt|Water Drops|Dust|Smudges|Scratches, `texture_layer` Source|Masks|Effects & Masks, `texture_amount` 0..100, `texture_mask` (default off), `show_masked_area` (preview), `mask_radius` 1..2000 px (default 300), `mask_aspect` 0.1..10, `mask_falloff` 0..100, `stretch_map_to_fit` (default on). Pass any preset using texture with `--effect-input texture=tex.png`; otherwise procedural fallback is used.
- Processing: `passes` 1..30 (default 1; higher smooths separation), `linear_gamma` (default off), `reverse` (swap red/blue effective params), `legacy` (disables newer stages).

## Presets
`subtle_lens`, `classic_fringe`, `pinwheel`, `radial_smear`, `water_drops_dirty`, `salt_edges`, `flatten_clean`, `reverse_linear`, `high_quality_cubic`, `mask_preview`.

## Notes
- Source-sized premultiplied RGBA8; optional `texture` image input.
- Fuel: neutral default passed 1080×1080; 1-pass nearest non-rotated aberration passed 512×512 but exhausted fuel at 720×720; presets with Bilinear/Cubic or blur are validated at 64×64 and can exhaust fuel at HD sizes. Prefer `blur_filter=None`, `passes=1`, rotation 0, blur 0 at large frames. Clean-room approximations and all undocumented defaults are listed in README.md.
