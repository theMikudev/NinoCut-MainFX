---
name: mainfx-noise-hls-auto
description: mainfx-noise-hls-auto usage notes for the NinoCut MainFX suite.
---

# Noise HLS Auto

Use `com.themikudev.mainfx.noise_hls_auto` (AE Noise HLS Auto) for automatically animated HLS noise. Controls: `noise` (Uniform, Squared high-contrast, Grain film-like), `hue` / `lightness` / `saturation` (0..100% weights, default 0/10/0), `grain_size` (0.5..64 px, Grain only, default 2), `noise_animation_speed` (-60..60 rev/s, default 1, animatable). Automatic phase formula: `phase = time * noise_animation_speed` (time = frame/fps seconds), so speed 0 freezes at phase 0, positive/negative moves forward/backward. Same noise math as noise_hls (Uniform/Squared hash3, Grain 2-octave noise3). Alpha preserved. Presets: uniform_lightness, squared_contrast, film_grain, coarse_grain, fast_tv_static, slow_drift_grain, reverse_grain, frozen_grain. Frame 0 always has phase 0; render multiple frames to see the animation. Speed is stateless per frame (not an integral), so avoid abrupt speed keyframe jumps at nonzero time.
