---
name: mainfx-vr-fractal-noise
description: mainfx-vr-fractal-noise usage notes for the NinoCut MainFX suite.
---

# VR Fractal Noise

Use `com.themikudev.mainfx.vr_fractal_noise` to generate spherically aware fractal noise over 360/VR footage (clouds, filaments, nebula, strings, overlays).

- Parameters: `fractal_type` ("Basic", "Turbulent Sharp", "Max", "Strings"), `contrast` (0..400%, default 100), `brightness` (-100..100%, default 0), `invert` (bool), `complexity` (1..5 octaves, default 4), `evolution` (revolutions, default 0; 0->1 loops exactly), `scale` (5..500%, default 100), `tilt`/`pan`/`roll` (-360..360 deg), `sub_influence` (0..100%, default 50), `sub_scaling` (1..200%, default 50), `sub_tilt`/`sub_pan`/`sub_roll`, `random_speed` (0..100%, default 0), `opacity` (0..100%, default 100), `blend_mode` ("None", "Normal", "Add", "Screen", "Multiply", "Overlay", "Darken", "Lighten", "Soft Light", "Hard Light", "Difference"), `frame_layout` ("Monoscopic", "Stereoscopic Over/Under", "Stereoscopic Side-by-Side"), `horizontal_fov` (1..360, default 360), `vertical_fov` (1..180, default 180).
- Presets: basic_clouds, sharp_turbulence, max_nebula, strings_flow, stereo_sbs_tilted, vr180_screen.
- Formula: 3D value-noise fbm (quintic fade, 8 hash3 corners/octave) evaluated at rotated sphere direction * freq (freq = 2.5/(scale/100)); octave weights 0.5^k; Evolution orbits the noise point about Z through (2.2,0,0); Random Speed drifts coordinates by T*(1+0.35k)*(0.31,0.53,0.71) with T=(random_speed/100)*time*2; sub layer 2 octaves at frequency freq/(sub_scaling/100).
- Caps: 5 main octaves + 2 sub octaves per pixel, single shader, ~56 hash3/pixel; safe at 64x64 and HD.
- Example: `--effect-plugin com.themikudev.mainfx.vr_fractal_noise --effect-preset strings_flow`.
