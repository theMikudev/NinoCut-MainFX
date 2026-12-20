---
name: mainfx-sapphire-cloudscolorsmooth
description: mainfx-sapphire-cloudscolorsmooth usage notes for the NinoCut MainFX suite.
---

# CloudsColorSmooth

Use `com.themikudev.mainfx.sapphire_cloudscolorsmooth` (catalog `fx-sapphire-cloudscolorsmooth`) for full-colour procedural clouds with independent per-channel noise (Sapphire 2027 CloudsColorSmooth clean-room remake).

- Params (18, defaults / ranges): frequency=8 (0.01..100); frequency_rel_x=0.2 (0.01..100); octaves=1 (1..8); seed=0.6 (0..10000); shift_start=[0,0]; shift_speed=[0.5,0]; brightness=1 (0..8); scale_colors=[1,1,1]; saturation=1 (0..10); offset=0 (-8..2); bg_brightness=1 (0..8); combine="Clouds Only" [Clouds Only|Mult|Add|Screen|Difference|Overlay]; input_opacity="Normal" [All Opaque|Normal|As Premult]; output_opacity="Copy From Input" [All Opaque|Copy From Input]; use_mask=false; mask_use="Luma" [Luma|Alpha]; blur_mask=0.05 (0..100); invert_mask=false.
- Inputs: optional `background` (defaults to source) and optional `mask` (active only with `use_mask: true`; white = effect result, black = source (crossfade)); Mask Use Luma/Alpha, Blur Mask 5-tap Gaussian sigma, Invert Mask.
- Output: premultiplied RGBA8, same dimensions. Combine modes: Clouds Only, Mult, Add, Screen, Difference, Overlay. Output Opacity All Opaque forces alpha 1, Copy From Input copies source alpha.
- Presets: `classic_smooth`, `rainbow_mist`, `pastel_dreams`, `vivid_nebula`, `sunset_silk`, `lagoon`, `masked_color_bloom`. Mask presets need `--effect-input mask=<png>`.
- Clean-room notes: The internal noise basis (NinoCut deterministic value noise), seed offsets, 1.9 contrast expansion, channel grade order and 5-tap blur kernel are clean-room definitions; the public documentation only specifies documented controls and defaults.
- Fuel: **Fuel**: cost is 1..8 octaves x 3 `noise2` calls per pixel (default 1 octave = 3 calls). Octaves are capped at 8 (24 calls) to stay within the per-pixel fuel budget; prefer 1-4 octaves for large frames.
