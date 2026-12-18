---
name: mainfx-vr-chromatic-aberrations
description: mainfx-vr-chromatic-aberrations usage notes for the NinoCut MainFX suite.
---

# VR Chromatic Aberrations

Use `com.themikudev.mainfx.vr_chromatic_aberrations` for spherically aware red/green/blue radial fringing on 360/180 or stereo VR footage.

- Controls: `frame_layout` (Monoscopic / Stereoscopic Over/Under / Stereoscopic Side-by-Side), `point_of_interest` (normalized eye-local vec2, default [0.5,0.5]), `aberration_red`/`aberration_green`/`aberration_blue` (radial channel scale 0.5..2.0, default 1.0), `falloff_distance` (0..4 eye heights, default 0.6; larger keeps fringing visible farther from the POI), `falloff_invert` (true = fringing concentrated around the POI), `horizontal_fov`/`vertical_fov` (default 360/180; use 180/180 for VR180).
- Channel scale > 1 magnifies that channel around the POI; the sample offset is divided by the effective scale. Alpha follows the green sample.
- Presets: `subtle`, `strong_fringe`, `inverted_center`, `off_center_poi`, `stereo_sbs`, `vr180_over_under`.
- Keyframe `point_of_interest` or the channel scales for animated fringing; keep red/blue symmetric (e.g. 1.05 / 0.95) for natural lens CA.
