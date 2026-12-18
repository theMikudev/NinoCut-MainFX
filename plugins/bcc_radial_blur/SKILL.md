---
name: mainfx-bcc-radial-blur
description: mainfx-bcc-radial-blur usage notes for the NinoCut MainFX suite.
---

# BCC+ Radial Blur

Use `com.themikudev.mainfx.bcc_radial_blur` (BCC+ Radial Blur, clean-room remake) to create zoom-style (radial) and rotation-style (spin) blur streaks around a point, simulating a moving camera.

- `center` (vec2, normalized 0..1, default [0.5, 0.5]): blur pivot multiplied by layer width/height.
- `radial_amount` (0..200 px, default 20): zoom streak length along the line through Center; 0 disables zoom.
- `rotation_amount` (0..180 degrees, default 10): swirl sweep around Center; 0 disables rotation.
- `blur_type` (enum): Pyramid (default), Box (fastest), Pyramid Smoother (smoothed tent), Gaussian (smoothest).
- `falloff` (0..100%, default 0): 0 = uniform blur across the frame; higher values widen the soft fade from blurred interior to unblurred outer rim.
- `smooth_mode` (Automatic default / Manual) and `smoothness` (0..100%, default 50): Automatic sizes taps from blur extent (6..24); Manual sets taps = clamp(round(4 + 0.2*smoothness), 4, 24). Hard cap 24 bilinear taps/pixel.
- `edge_mode`: Repeat (default, opaque edges), Reflect (mirror), Transparent (out-of-frame taps are zero so borders fade to transparent).
- `blend_mode` (Normal, Add, Multiply, Screen, Overlay, Soft Light, Darken, Lighten, Difference, Exclusion; default Normal) and `apply_mix` (0..100%, default 0): composite filtered result with source; no effect while Blend Mode is Normal or Apply Mix is 0.
- `mix_with_original` (0..100%, default 0): 0 = full filtered effect, 100 = original source; animate it to fade the effect in/out.
- `gpu_rendering` (Default, 16 Bit Float, 32 Bit Float, Disabled): parity no-op in NinoCut.

Presets: `zoom_pyramid`, `rotate_pyramid`, `zoom_spin_soft`, `gaussian_soft`, `box_fast`, `pyramid_smoother`, `transparent_edges`, `reflect_screen_blend`, `offcenter_twist`. No extra inputs are declared. For faster renders reduce `smoothness` in Manual mode or use `box_fast`; for stills preferring soft edges use `gaussian_soft` or a higher `falloff`.
