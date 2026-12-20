---
name: mainfx-sapphire-cloudsperspective
description: mainfx-sapphire-cloudsperspective usage notes for the NinoCut MainFX suite.
---

# CloudsPerspective

Use `com.themikudev.mainfx.sapphire_cloudsperspective` (catalog `fx-sapphire-cloudsperspective`) for fractal clouds projected onto a tilted 3D plane with perspective (Sapphire 2027 CloudsPerspective clean-room remake).

- Params (38, defaults / ranges): frequency=2 (0.01..64); frequency_rel_x=0.4 (0.01..100); octaves=6 (1..8); seed=0.234 (0..10000); z_dist=1 (0.001..100); latitude=-35 (-80..80); swing=0 (-1080..1080); roll=0 (-1080..1080); tele_lens_width=1 (0.2..3); boiling_mode=false; boil_details=0.55 (0..1); boil_speed=1 (-8..8); shift_start=[0,0]; shift_speed=[0.5,0]; pre_scale_lights=1 (0..8); pre_offset_darks=0 (-8..8); brightness1=1 (0..8); color1=[1,1,1]; mid_color1_enable=false; mid_color1=[0.7,0.7,0.7]; mid_color2_enable=false; mid_color2=[0.5,0.5,0.5]; mid_color3_enable=false; mid_color3=[0.2,0.2,0.2]; color0=[0,0,0]; offset0=0 (-4..4); scale_lights=1 (0..8); offset_darks=0 (-8..2); hue_shift=0 (-8..8); saturation=1 (-2..8); bg_brightness=1 (0..8); combine="Clouds Only" [Clouds Only|Mult|Add|Screen|Difference|Overlay]; input_opacity="Normal" [All Opaque|Normal|As Premult]; output_opacity="Copy From Input" [All Opaque|Copy From Input]; use_mask=false; mask_use="Luma" [Luma|Alpha]; blur_mask=0.05 (0..100); invert_mask=false.
- Inputs: optional `background` (defaults to source) and optional `mask` (active only with `use_mask: true`; gray mask values scale warp amplitude (white = full warp, black = unwarped flat clouds), it does not crossfade with source); Mask Use Luma/Alpha, Blur Mask 5-tap Gaussian sigma, Invert Mask.
- Output: premultiplied RGBA8, same dimensions. Combine modes: Clouds Only, Mult, Add, Screen, Difference, Overlay. Output Opacity All Opaque forces alpha 1, Copy From Input copies source alpha.
- Presets: `classic_perspective`, `horizon_dawn`, `aerial_sky`, `storm_deck`, `boiling_nebula`, `masked_tilt`. Mask presets need `--effect-input mask=<png>`.
- Clean-room notes: Official documentation does not publish the projection matrices, horizon handling, noise basis or ramp positions; this is a clean-room ray/plane projection of deterministic NinoCut value-noise fBm. The mask scaling is applied to the plane coordinates rather than to an image warp, because the texture is generated procedurally. The On-screen Center/Widget controls of the host are not applicable; no widget is provided.
- Fuel: **Fuel**: 1..8 octaves (default 6) = 1 `noise2` call per octave per pixel (`noise3` when boiling), one pass over the geometry. Capped at 8 octaves for fuel; latitude extremes stretch the plane and can alias more than the fuel cost.
