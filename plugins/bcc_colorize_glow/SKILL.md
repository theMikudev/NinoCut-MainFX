---
name: mainfx-bcc-colorize-glow
description: mainfx-bcc-colorize-glow usage notes for the NinoCut MainFX suite.
---

# BCC Colorize Glow

Use `com.themikudev.mainfx.bcc_colorize_glow` to derive a glow from one channel or edge mode, color it with a ramp and layer or view it in several output modes.

- Effect Controls: `avoid_clipping` (bool, default true; off restricts glow to source alpha), `glow_channel`: Luma (default), Red, Green, Blue, Luma Inverse, Unmultiplied Luma, Alpha, Luma Edges, Alpha Edges.
- Source Edges Group: `edge_intensity` (0..200%, default 100), `smooth_details` (0..16 px), `edge_bloom` (0..64 px), `blur_amount` (0..64 px, default 18), `spread` (0..100%, default 50), `threshold` (0..95%, default 30), `overdrive_amount` (0..200%), `overdrive_soften` (0..100%), `softness` (0..64 px), `intensity` (0..500%, default 100), `glow_offset` (-100..100%), `color_preset` (Custom default, Rainbow, Heat, Ice, Neon, Gold), `glow_gradient` (typed 2..8-stop gradient for Custom).
- Radius formula: `R = (blur_amount*0.5 + edge_bloom*0.25 + softness*0.25) * (0.5 + spread/100)`; each blur pass is a 3-tap bilinear kernel [0.25,0.5,0.25]; R < 0.5 px early-outs.
- Composite Group: `output` (Colorize default, Glow Map, Matte with Glow, Mask Outside Glow, View Source), `opaque_glow` (bool, default false), `glow_opacity` (0..100%), `apply_mode` (Normal default, Add, Multiply, Screen, Overlay, Soft Light, Hard Light, Darken, Lighten, Difference), `apply_mix` (0..100%), `mix_with_original` (0..100%).
- Presets: `classic_colorize`, `neon_edges`, `heat_halo`, `glow_map_ice`, `glow_only`, `mask_outside`, `soft_pastel`.
- Fuel: 3 passes + shader; non-edge prep uses current pixel, edge modes use 2-point horizontal differences (6 luma fetches or 2 alpha fetches); two 3-tap blur kernels; no loops. No CLI render fuel benchmark was run in this wave. See README for approximations (4-stop built-in ramps, folded Softness/Edge Bloom, omitted Cartoon/Reduce Flicker).
- Output: premultiplied RGBA8 at source dimensions. Clean-room approximation, not pixel-identical to Continuum.
