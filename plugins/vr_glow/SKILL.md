---
name: mainfx-vr-glow
description: mainfx-vr-glow usage notes for the NinoCut MainFX suite.
---

# VR Glow

Use `com.themikudev.mainfx.vr_glow` to add spherically aware glow to bright regions of 360/VR footage.

- Parameters: `luma_threshold` (0..1, default 0.5), `glow_radius` (0..45 deg sigma, default 10), `glow_brightness` (0..400%, default 100), `glow_saturation` (0..200%, default 100), `use_tint_color` (bool, default false), `tint_color` (default #ffcc99), `frame_layout` ("Monoscopic", "Stereoscopic Over/Under", "Stereoscopic Side-by-Side"), `horizontal_fov` (1..360, default 360), `vertical_fov` (1..180, default 180).
- Presets: soft_halo, neon_pulse, warm_bloom, cinematic_tint, vr180_glow, stereo_ou_glow.
- Pipeline: glow_prep (threshold ramp f = clamp((L-thr)/max(1-thr,0.001),0,1)) -> glow_blur (13-tap spherical tangent Gaussian, sigma = radians(glow_radius)) -> shader (saturation mix around luma, optional 50% tint blend, brightness, screen composite with alpha a + ga*(1-a)).
- 13 bilinear pass taps per channel per pixel in the blur pass; fixed cost within the 200M fuel budget.
- Example: `--effect-plugin com.themikudev.mainfx.vr_glow --effect-preset warm_bloom`.
