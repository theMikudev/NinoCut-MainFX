---
name: mainfx-bcc-smear-blur
description: mainfx-bcc-smear-blur usage notes for the NinoCut MainFX suite.
---

# BCC+ Smear Blur

Use `com.themikudev.mainfx.bcc_smear_blur` for clean-room forward/backward Z smear and spiral/zoom smudge looks.

- Path controls: `center_start`/`center_end` (vec2 normalized; default [0.5,0.5]; `lock_center_start_end` default true ignores end), `scale_start` (1.12) and `scale_end` (0.88) with `scale_*_x/y` multipliers, `angle_start` (-12) and `angle_end` (12) degrees, `offset_start`/`offset_end` (-0.9..2 Z depth, perspective scale = 1/max(1+z,0.1)).
- `global_transform` 0..200% (default 100) scales all non-identity deltas; 0% = identity. `falloff` -100..100 exponentially biases weights toward End (+) or Start (-); 0 uniform.
- `smooth_mode` Automatic (9 taps) or Manual; in Manual `smoothness` 0..100 sets tap count clamp(round(5+4*s/100),5,9).
- `edge_mode`: Repeat (default, clamp), Reflect (mirror), Transparent (outside taps zero but weight kept, borders fade). `blend_mode` 12 modes with `blend_mix` 0..100; `mix_with_original` 0..100. `allow_resizing` and `gpu_rendering` are host-only no-ops.
- Early-outs: Mix 100% and identity path (with no blend composite) cost zero taps. Fuel: 5-9 nearest taps x 4 channels, rotation/falloff recurrences avoid per-tap trig/exp; no bilinear taps.
- Approximations: 5-9 nearest taps instead of smooth multi-pass Z smear; Blend Mode subset of 12 (not 24); Offset is clean-room Z perspective; Falloff is weight-only.
- Presets: radial_spin, straight_zoom, spiral_twist, bias_to_end, bias_to_start, transparent_edges, offset_center, screen_mix, z_push.
