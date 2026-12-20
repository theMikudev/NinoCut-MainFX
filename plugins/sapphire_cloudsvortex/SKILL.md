---
name: mainfx-sapphire-cloudsvortex
description: mainfx-sapphire-cloudsvortex usage notes for the NinoCut MainFX suite.
---

# CloudsVortex

Use `com.themikudev.mainfx.sapphire_cloudsvortex` (catalog `fx-sapphire-cloudsvortex`) for procedural clouds twisted into an animated vortex (Sapphire 2027 CloudsVortex clean-room remake).

- Params (39, defaults / ranges): frequency=2 (0.01..64); frequency_rel_x=1 (0.01..100); octaves=6 (1..8); seed=0.234 (0..10000); center=[0,0]; z_dist=1 (0.001..100); latitude=30 (-80..80); boiling_mode=false; boil_details=0.55 (0..1); boil_speed=1 (-8..8); vortex_start=72 (-36000..36000); vortex_speed=30 (-36000..36000); angle_offset=0 (-36000..36000); inner_radius=0.04 (0..2); pre_scale_lights=1 (0..8); pre_offset_darks=0 (-8..8); brightness1=1 (0..8); color1=[1,1,1]; mid_color1_enable=false; mid_color1=[0.7,0.7,0.7]; mid_color2_enable=false; mid_color2=[0.5,0.5,0.5]; mid_color3_enable=false; mid_color3=[0.2,0.2,0.2]; color0=[0,0,0]; offset0=0 (-4..4); scale_lights=1 (0..8); offset_darks=0 (-8..2); hue_shift=0 (-8..8); saturation=1 (-2..8); bg_brightness=1 (0..8); combine="Clouds Only" [Clouds Only|Mult|Add|Screen|Difference|Overlay]; input_opacity="Normal" [All Opaque|Normal|As Premult]; output_opacity="Copy From Input" [All Opaque|Copy From Input]; use_mask=false; mask_use="Luma" [Luma|Alpha]; blur_mask=0.05 (0..100); invert_mask=false; show_center=true.
- Inputs: optional `background` (defaults to source) and optional `mask` (active only with `use_mask: true`; gray mask values scale warp amplitude (white = full warp, black = unwarped flat clouds), it does not crossfade with source); Mask Use Luma/Alpha, Blur Mask 5-tap Gaussian sigma, Invert Mask.
- Output: premultiplied RGBA8, same dimensions. Combine modes: Clouds Only, Mult, Add, Screen, Difference, Overlay. Output Opacity All Opaque forces alpha 1, Copy From Input copies source alpha.
- Presets: `classic_vortex`, `spiral_galaxy`, `cyclone`, `golden_whirl`, `boiling_storm`, `masked_twist`, `twin_galaxy`. Mask presets need `--effect-input mask=<png>`.
- Clean-room notes: Official documentation does not publish the vortex angle profile, plane projection or noise basis; the smoothstep-phased radial twist, counter-rotating inner region via Angle Offset, horizon guard, 1.9 contrast expansion, ramp positions and 5-tap blur kernel are clean-room definitions. Mask gray values scale the warp coordinates because the texture is generated procedurally.
- Fuel: **Fuel**: 1..8 octaves (default 6) = 1 `noise2` call per octave per pixel (`noise3` when boiling) plus polar/trig and projection math. Capped at 8 octaves for fuel.
