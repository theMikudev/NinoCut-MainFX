---
name: mainfx-vr-digital-glitch
description: mainfx-vr-digital-glitch usage notes for the NinoCut MainFX suite.
---

# VR Digital Glitch

Use `com.themikudev.mainfx.vr_digital_glitch` for spherically aware RGB split, blocky geometry glitches and digital noise on VR footage.

- Layout/POI: `frame_layout` (Monoscopic / Stereoscopic Over/Under / Stereoscopic Side-by-Side), `point_of_interest` (eye-local vec2, keyframeable), `poi_scale` (0..100; 100 = whole view), `poi_aspect_ratio` (-100 wide/short .. +100 narrow/tall), `master_amplitude` (0..100 scales everything; 0 = off).
- Distortion: `color_distortion`, `geometry_distortion_x/y/z`, `distortion_complexity` (1..12; low = blocky, high = fine), `distortion_rate` (0..100 area coverage), `distortion_evolution` and `color_evolution` (time-driven speeds; set > 0 to animate automatically).
- Transform/Sub: `scale_x/y/z` (10..400%), `translate_x/y/z` (-100..100), `sub_influence` (0..100), `sub_scaling` (25..800%).
- Noise: `noise_strength`, `noise_quantity`, `noise_scale` (10..800%), `noise_evolution`, `noise_cycle_speed`, `color_noise`, `random_speed`.
- VR: `horizontal_fov`/`vertical_fov` default 360/180; use 180/180 for VR180.
- Presets: `classic`, `heavy_rgb`, `block_corruption`, `noise_storm`, `subtle_flicker`, `poi_spotlight`, `animated_evolution`, `stereo_sbs_vr180`.
- Set `master_amplitude` to 0 (or `distortion_rate` 0 and `noise_strength` 0) to bypass; use `random_speed` with `subtle_flicker` for intermittent glitches; keyframe `point_of_interest` to move the glitch spotlight.
