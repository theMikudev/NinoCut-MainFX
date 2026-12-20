---
name: mainfx-sapphire-cloudsmultcolor
description: mainfx-sapphire-cloudsmultcolor usage notes for the NinoCut MainFX suite.
---

# CloudsMultColor

Use `com.themikudev.mainfx.sapphire_cloudsmultcolor` (catalog `fx-sapphire-cloudsmultcolor`) for fractal clouds tinted by an additional colour-noise texture (Sapphire 2027 CloudsMultColor clean-room remake).

- Params (26, defaults / ranges): frequency=2 (0.01..100); frequency_rel_x=0.4 (0.01..100); octaves=8 (1..8); seed=0.234 (0..10000); boiling_mode=false; boil_details=0.55 (0..1); boil_speed=1 (-8..8); color_amount=0.5 (0..8); color_freq=1 (0.01..100); color_freq_relx=0.4 (0.01..100); color_octaves=1 (1..6); color_seed=0.345 (0..10000); shift_start=[0,0]; shift_speed=[0.5,0]; brightness=1 (0..8); color=[1,1,1]; color_noise_color=[1,1,1]; offset=0 (-8..8); bg_brightness=1 (0..8); combine="Clouds Only" [Clouds Only|Mult|Add|Screen|Difference|Overlay]; input_opacity="Normal" [All Opaque|Normal|As Premult]; output_opacity="Copy From Input" [All Opaque|Copy From Input]; use_mask=false; mask_use="Luma" [Luma|Alpha]; blur_mask=0.05 (0..100); invert_mask=false.
- Inputs: optional `background` (defaults to source) and optional `mask` (active only with `use_mask: true`; white = effect result, black = source (crossfade)); Mask Use Luma/Alpha, Blur Mask 5-tap Gaussian sigma, Invert Mask.
- Output: premultiplied RGBA8, same dimensions. Combine modes: Clouds Only, Mult, Add, Screen, Difference, Overlay. Output Opacity All Opaque forces alpha 1, Copy From Input copies source alpha.
- Presets: `classic_multcolor`, `boiling_aurora`, `toxic_plasma`, `rose_quartz`, `deep_ocean`, `magma_tint`, `masked_tint`. Mask presets need `--effect-input mask=<png>`.
- Clean-room notes: The value-noise basis, seed offsets, 1.9 contrast expansion, tint formula `(0.35 + 1.3*c)` around neutral 1.0 and the 5-tap blur kernel are clean-room definitions; official documentation only gives the controls, defaults and qualitative descriptions.
- Fuel: **Fuel**: default 8 base octaves + 3 colour `noise2` calls per colour octave (default 1) = 11 noise calls per pixel; caps are 8 base octaves and 6 colour octaves (worst case 8 + 18 = 26 calls per pixel), with boiling using `noise3`. Prefer fewer octaves on large frames.
