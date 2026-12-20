---
name: mainfx-bcc-z-blur
description: mainfx-bcc-z-blur usage notes for the NinoCut MainFX suite.
---

# BCC Z-blur

Use `com.themikudev.mainfx.bcc_z_blur` (clean-room BCC Z-blur) to emulate rack focus from a depth map: an optional `z_map` input (role map) or the source clip drives a per-pixel blur.

- Z source: `z_layer` = "Z Map" (default; uses `z_map` input if connected, else source) or "Source"; `z_channel` = Luminance (default), Alpha, Red, Green, Blue, Lightness, Brightness.
- `smooth_z_channel` (3x3 binomial) and `z_channel_gamma` (0.1..4, default 1) and `invert_z_channel` shape the depth before the focus model.
- Focus model (0..10 Z scale = z*10): `focal_point` (default 5), `depth_of_field` (default 5; 0 = razor-thin plane, 10 = all in focus). Animate `focal_point` for rack-focus pulls.
- Blur: `max_blur` (0..80 px sigma, default 12) is scaled by the defocus weight; `blur_aspect_ratio` (-1..1) stretches horizontally (positive) or vertically (negative). `blur_type`: Faster = 5-tap cross (20 bilinear fetches), Smoother = 9-tap 3x3 binomial (36 fetches).
- `view`: Normal (default), In-Focus Zone (only w=0 pixels, rest transparent black), Z Map (grayscale z, 0-level dark blue, opaque).
- `mix_with_original` (0..100 %, default 0): 0 = filtered, 100 = source (Normal view).
- Presets: shallow_near, shallow_far, smooth_rack, horizontal_bokeh, vertical_bokeh, z_map_view, in_focus_view, invert_focus, half_mix.
- Inputs: optional `--effect-input z_map=zmap.png` (same size as source, nearest sampled). Output RGBA8, same dimensions, single pass; early-out when in focus or max_blur = 0. Approximations: bounded 5/9-tap kernels variance-matched to max_blur; premultiplied channel depths.
