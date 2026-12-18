---
name: mainfx-vr-de-noise
description: mainfx-vr-de-noise usage notes for the NinoCut MainFX suite.
---

# VR De-Noise

Use `com.themikudev.mainfx.vr_de_noise` to reduce noise in 360/VR equirectangular footage with a spherically aware filter.

- Parameters: `noise_type` ("Random Valued" or "Salt-and-Pepper", default "Random Valued"), `noise_level` (0..100%, default 25; 0 = identity), `frame_layout` ("Monoscopic", "Stereoscopic Over/Under", "Stereoscopic Side-by-Side"), `horizontal_fov` (1..360, default 360), `vertical_fov` (1..180, default 180).
- Presets: light_clean (10), medium_clean (25), heavy_clean (60), salt_and_pepper_light (25), salt_and_pepper_strong (60), vr180_clean (20, 180x180 FOV), stereo_sbs_clean (25, Side-by-Side).
- Random Valued: 3x3 spherical bilateral filter (9 taps), spatial weights exp(-0.5*(i^2+j^2)), range sigma 0.02+0.48*level on luma difference.
- Salt-and-Pepper: 5-tap spherical cross (center + E/W/N/S one-eye-pixel neighbors), per-channel 5-element median; replace a channel when |C - median| > tau = 1 - 0.8*level (smooth 0.05 ramp).
- At most 9 bilinear taps per channel per pixel (Random Valued 9, Salt-and-Pepper 4), single shader, no buffers; safe at 64x64 and HD.
- Example: `--effect-plugin com.themikudev.mainfx.vr_de_noise --effect-preset salt_and_pepper_strong`.
