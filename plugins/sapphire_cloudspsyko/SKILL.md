---
name: mainfx-sapphire-cloudspsyko
description: mainfx-sapphire-cloudspsyko usage notes for the NinoCut MainFX suite.
---

# CloudsPsyko

Use `com.themikudev.mainfx.sapphire_cloudspsyko` (catalog `fx-sapphire-cloudspsyko`) for psychedelic colourised procedural clouds with rotating colour waves (Sapphire 2027 CloudsPsyko clean-room remake).

- Params (27, defaults / ranges): frequency=2 (0.01..100); frequency_rel_x=0.4 (0.01..100); octaves=8 (1..8); seed=0.23 (0..10000); boiling_mode=false; boil_details=0.55 (0..1); boil_speed=1 (-8..8); color_freq=4 (0.01..100); freq_red=1 (0..100); freq_green=1.1 (0..100); freq_blue=1.2 (0..100); shift_start=[0,0]; shift_speed=[0.5,0]; phase_start=-0.5 (-1000..1000); phase_speed=0.3 (-100..100); brightness=1 (0..8); scale_color=[1,1,1]; saturation=1 (0..10); offset=0 (-8..8); bg_brightness=1 (0..8); combine="Clouds Only" [Clouds Only|Mult|Add|Screen|Difference|Overlay]; input_opacity="Normal" [All Opaque|Normal|As Premult]; output_opacity="Copy From Input" [All Opaque|Copy From Input]; use_mask=false; mask_use="Luma" [Luma|Alpha]; blur_mask=0.05 (0..100); invert_mask=false.
- Inputs: optional `background` (defaults to source) and optional `mask` (active only with `use_mask: true`; white = effect result, black = source (crossfade)); Mask Use Luma/Alpha, Blur Mask 5-tap Gaussian sigma, Invert Mask.
- Output: premultiplied RGBA8, same dimensions. Combine modes: Clouds Only, Mult, Add, Screen, Difference, Overlay. Output Opacity All Opaque forces alpha 1, Copy From Input copies source alpha.
- Presets: `classic_psyko`, `boiling_trip`, `liquid_rainbow`, `acid_solarize`, `pastel_groove`, `neon_pulse`, `masked_meltdown`. Mask presets need `--effect-input mask=<png>`.
- Clean-room notes: The documented controls do not publish the colourising formula; the 1/3-turn staggered sine waves, `0.35 + 1.3*wave` weighting, 1.9 contrast expansion and 5-tap blur kernel are clean-room definitions chosen to match the documented behaviour (Color Freq cycles, Freq Red/Green/Blue channel cycles, Phase Start/Speed rotating colours).
- Fuel: **Fuel**: 1..8 octaves (default 8) = 1 `noise2` call per octave per pixel (`noise3` when boiling) plus 3 cheap `sin` calls. Capped at 8 octaves for fuel.
