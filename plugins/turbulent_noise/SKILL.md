---
name: mainfx-turbulent-noise
description: mainfx-turbulent-noise usage notes for the NinoCut MainFX suite.
---

# Turbulent Noise

Use `com.themikudev.mainfx.turbulent_noise` for modern non-looping fractal noise. Same fractal types/noise types/overflow/blending modes as fractal_noise, but no cycle controls and it adds `turbulence_factor` (0..5, default 1): layer k evolves at 2*evolution*(1 + turbulence_factor*k). Complexity is capped at 6. Presets: modern_clouds, roiling_turbulence, sharp_storm, dynamic_plasma, max_webbing, smeary_mist, rocker_bumpy, subscale_overlay, small_bumps_hue, hdr_add_detail.
