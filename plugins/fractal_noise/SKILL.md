---
name: mainfx-fractal-noise
description: mainfx-fractal-noise usage notes for the NinoCut MainFX suite.
---

# Fractal Noise

Use `com.themikudev.mainfx.fractal_noise` for seeded grayscale fractal noise and luma mattes. Key params: `fractal_type` (Basic, Turbulent Smooth/Sharp, Dynamic, Dynamic Twist, Max, Smeary, Rocker, Rocker Bumpy, Subscale, Small Bumps), `noise_type` (Linear, Soft Linear, Spline, Anti-aliased), `contrast` (default 100), `brightness`, `overflow` (Clip, Soft Clamp, Wrap Back, Allow HDR Results), `scale` (100 = 100 px cells), `offset`, `rotation`, `complexity` (1..6 cap), `sub_influence`, `sub_scaling`, `evolution` (revolutions), `cycle_evolution` + `cycle` for seamless loops, `random_seed`, `opacity`, `blending_mode` (None/Normal/Add/Screen/Multiply/Overlay/Darken/Lighten/Soft Light/Hard Light/Difference/Hue/Saturation). Presets: clouds, wispy_turbulence, sharp_veins, dynamic_plasma, dynamic_twist, smeary_fog, rocker_bands, small_bumps, loop_cycle_clouds, hdr_screen_overlay, hue_recolor, soft_clamp_matte.
