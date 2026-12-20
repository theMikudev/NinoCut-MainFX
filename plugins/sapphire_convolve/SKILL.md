---
name: mainfx-sapphire-convolve
description: mainfx-sapphire-convolve usage notes for the NinoCut MainFX suite.
---

# Convolve

Use `com.themikudev.mainfx.sapphire_convolve` (Convolve) to convolve/stamp the source with a kernel shape for defocus, glare, glow or bloom looks.

- Kernel: optional `kernel` image input (`--effect-input kernel=<image>`; black background, bright shape). Without it a built-in 9-point Gaussian-ring stamp is used (center 1, 8 ring probes 0.6065).
- Kernel geometry: `kernel_size` (default 1; procedural radius 4 px x size; image probes span half image x size, capped 48 px), `kernel_rel_width`/`kernel_rel_height` (1), `kernel_center` (vec2 [0,0], ignored when `autocenter` on), `kernel_crop1` [-0.997,-0.747] / `kernel_crop2` [0.997,0.747] normalized, `kernel_threshold` (0.001), `clamp_below_thresh` (on), `use_color_kernel` off.
- Autoscale: `autoscale_mode` = Max Channel (default) | Luma | Indep Channels | Count Nonzero | Kernel Size.
- Source/result: `use_gamma` (1), `boost_highlights` (0) + `hilight_threshold` (0.9), `threshold` (0) + `threshold_add_color` ([0,0,0]), `chroma_distort` (0), `combine` = Convolve Only|Screen|Add|Difference, `brightness` (1), `mix_with_source` (0..1), `edge_mode` Transparent|Repeat|Reflect, `soft_borders` off, `opacity` Normal|All Opaque|As Premult.
- `show_kernel`, `show_kernel_size`, `show_kernel_crop` are stored UI-only toggles.
- Presets: default_soft_stamp, defocus_blur, starburst_glare, highlight_glow, add_bloom, gamma_highlights, reflect_edges, chromatic_stamp, color_kernel_tint, count_nonzero_bloom.
- Limits: single shader, 9-probe stencil (not full kernel-pixel integration); probes span at most 48 px, so huge kernels are sparsely sampled.
